# DRPCommerce Backend

Backend de uma plataforma de comércio eletrônico para múltiplas lojas. O **Store** atende à operação diária da loja virtual. O **DROP** atende a lançamentos com estoque limitado, fila e janela de compra.

O DRPCommerce foi desenvolvido como projeto de conclusão de curso (TCC), apresentado à banca e aprovado em 2026. Este README registra o recorte do backend na conclusão do projeto e as propostas para sua continuidade.

Durante o desenvolvimento, a equipe usou o GitHub Projects para organizar as tarefas e acompanhar o andamento do trabalho.

## Arquitetura

```mermaid
flowchart TB
    Client["Frontend<br/>Painel administrativo e vitrines"] -->|HTTPS| Gateway["Commerce.Gateway<br/>YARP"]
    Gateway -->|/api/store| Store["StoreCommerce.Api<br/>Loja virtual e gestão da plataforma"]
    Gateway -->|/api/drop| Drop["DropCommerce.Api<br/>Lançamentos e vendas com fila"]
    Drop -->|HTTP interno autenticado| Store
    Store --> StoreDb[("PostgreSQL do Store")]
    Drop --> DropDb[("PostgreSQL do DROP")]
    Store -->|Checkout e assinaturas| Payments["Mercado Pago"]
    Store -->|Cotação de frete| Shipping["Melhor Envio"]
```

O Gateway oferece ao navegador uma entrada comum e encaminha cada prefixo à API responsável. As rotas internas são bloqueadas no Gateway e a integração entre as APIs usa a rede privada. Cada módulo tem seu próprio `DbContext`, suas migrations e seu banco PostgreSQL. Na implantação documentada para o TCC, Gateway, Store e DROP são empacotados em imagens Docker para VMs ARM64 na Oracle Cloud. [Guia de implantação](deploy/oracle/README.md)

### Por que essa divisão

A compra na vitrine começa no carrinho. Em um lançamento DROP, a admissão na fila e o prazo da sessão também determinam quem pode reservar e comprar. A divisão dá a cada módulo controle sobre suas regras e transações de estoque e pedido. O Store centraliza identidade, gestão da loja e contrato comercial, que também são necessários ao DROP.

Bancos separados permitem evoluir o esquema de cada módulo conforme suas necessidades. O PostgreSQL oferece transações e bloqueios de linha usados nas disputas de estoque e na admissão da fila. Operações entre os bancos exigem coordenação por HTTP. Na transferência de estoque e na confirmação de pagamentos DROP, o backend usa registros persistidos, idempotência e reconciliação para recuperar etapas interrompidas. A validação de sessões protegidas no DROP depende da disponibilidade do Store. [Integração Store e DROP](Documentation/Drop/Infrastructure/StoreIntegration.md)

### Camadas e casos de uso

```mermaid
flowchart TB
    Api["API<br/>Controllers e protocolo HTTP"] --> Requests["Application<br/>Commands e Queries via MediatR"]
    Api -.->|configura| Security["Security<br/>Identidade e sessão"]
    Api -.->|compõe| Shared["Shared<br/>Bibliotecas comuns"]
    Worker["Workers<br/>Agendamento e descoberta"] --> Requests
    Requests -->|Pipeline de validação| Handler["Handlers<br/>Coordenação do caso de uso"]
    Handler --> Domain["Domain<br/>Entidades e invariantes"]
    Handler --> Ports["Contratos de persistência e de integração"]
    Infra["Infrastructure.Data<br/>Repositórios, transações e clients HTTP"] -.->|implementa| Ports
```

O controller traduz a requisição HTTP e o worker dispara operações em segundo plano. Quando há um validator, o pipeline verifica a estrutura da entrada com FluentValidation. O handler coordena as regras do caso de uso, as integrações e a transação. O domínio protege as invariantes das entidades, e a infraestrutura implementa a persistência com EF Core e Npgsql. O DROP usa Refit para consumir a API interna do Store. A separação entre Commands e Queries já existe na aplicação. As duas operações usam o banco do próprio módulo. [Arquitetura dos fluxos comerciais](Documentation/Shared/ArquiteturaComercial.md) · [Organização do código](Documentation/Shared/OrganizacaoDoProjeto.md)

## Os dois módulos

### StoreCommerce — loja virtual e gestão da plataforma

- **Gestão da loja.** Cadastro de lojas, equipes, permissões, domínios e personalização da vitrine. A loja pode ser identificada pelo slug na URL.
- **Venda na vitrine.** Categorias, produtos, variantes por SKU, estoque, cupons, carrinho, endereços, checkout e ciclo do pedido.
- **Pagamentos e frete.** Pagamento manual ou Checkout Pro do Mercado Pago, conforme a configuração da loja. O fluxo integra webhooks assinados e reconciliação. O Melhor Envio oferece conexão por OAuth e cotação de frete no checkout de produtos físicos da vitrine.
- **Planos do DRPCommerce.** Contratos por loja, cotas, direitos de uso, assinatura mensal, faturas, carência e mudanças de plano. A cobrança da assinatura da plataforma tem fluxo e conta recebedora próprios, distintos das vendas do lojista.

[Endpoints do Store](Documentation/Store/Api/Endpoints.md) · [Planos e contratos](Documentation/Shared/PlanosEContratos.md) · [Mercado Pago](Documentation/Shared/MercadoPago.md) · [Melhor Envio](Documentation/Shared/MelhorEnvio.md)

### DropCommerce — lançamentos com fila de compra

- A loja organiza eventos e escolhe quais produtos do catálogo DROP serão vendidos. O módulo registra estoque por variante e pode receber unidades transferidas do Store.
- O comprador entra na fila. A admissão ocorre por ordem de chegada, dentro do limite simultâneo do evento, e abre uma sessão de compra de **15 minutos**. A reserva respeita a disponibilidade de estoque e o limite de compra por CPF no evento.
- O checkout cria um pedido no DROP e usa o Store como ponte para cobrar na conta Mercado Pago do lojista. O DROP confirma o pedido e baixa o estoque após receber a confirmação financeira.
- Workers processam admissão, expiração e reconciliação. Aprovações depois da expiração ou divergências financeiras ficam registradas para revisão.

[Fluxo comercial do DROP](Documentation/Drop/Application/FluxoComercial.md)

### Shared

As bibliotecas `SharedCommerce.*` são usadas pelos dois módulos e organizadas por camada. Cada API carrega essas bibliotecas no próprio processo e persiste seus dados no banco do módulo.

| Projeto | O que os módulos reutilizam |
| --- | --- |
| `SharedCommerce.Domain` | Entidades e falhas comuns, contratos de tenant e exclusão lógica. |
| `SharedCommerce.Application` | `Result<T>`, contratos de integração entre Store e DROP, casos de uso de aparência e interfaces de segurança. |
| `SharedCommerce.Infrastructure.Data` | Configurações, repositórios e manutenção de aparência, além da classificação de falhas de persistência. |
| `SharedCommerce.Api` | Controllers-base e configuração HTTP comum de autenticação, autorização, CSRF, CORS e limites de requisições. |

[Estrutura do Shared](Documentation/Shared/README.md) · [Aparência e temas](Documentation/Shared/Appearance.md)

### Security

O `StoreCommerce.Security` implementa o hash de senhas, a emissão de JWT, a validação das sessões e a resolução do contexto da loja. O `DropCommerce.Security` valida o JWT, consulta o Store para verificar o estado da sessão e autentica as chamadas internas. Essas bibliotecas são registradas pelas respectivas APIs. A autorização combina sessão, permissões e loja ativa. Filtros de consulta e verificações na gravação reforçam o isolamento entre lojas e, nas operações privadas da vitrine, entre compradores. [Organização do Security](Documentation/Shared/Security.md) · [Autenticação e permissões](Documentation/Store/Api/Authentication.md)

## Validação no TCC

O roteiro de validação cobre três percursos. O primeiro vai da contratação do plano à compra em um evento DROP, passando pelas duas APIs e verificando que o estoque é baixado uma única vez. O segundo verifica o bloqueio após downgrade e a reativação explícita. O terceiro verifica o fim da carência durante uma indisponibilidade do provedor e a recuperação após a regularização.

Os cenários automatizados usam PostgreSQL descartável, as composições das duas APIs e provedores financeiros simulados. O guia do TCC descreve os resultados registrados e como reproduzir o roteiro. A validação com contas de teste do Mercado Pago confirmou checkout e pagamento de pedido na vitrine em um ensaio separado. A homologação do estorno financeiro permaneceu pendente. [Validação comercial do TCC](Documentation/Shared/ValidacaoComercialTcc.md) · [Validação com o Mercado Pago](Documentation/Shared/MercadoPago.md#validação-e-próximos-passos)

## Como executar localmente

1. Prepare o SDK .NET 9, o `dotnet-ef` 9 e dois bancos PostgreSQL locais, um por módulo.
2. Use os templates do Store e do DROP para configurar as conexões e aplique as migrations de cada módulo. Configure `Security__SigningKey` e `Security__InternalServiceKey` com valores distintos entre si e iguais nas duas APIs. Para testar a entrada na fila, configure também `DropQueue__PurchaseIdentityKey` no DROP. [Configuração e migrations](Documentation/Shared/StartupProject.md)
3. Na raiz do repositório, confie no certificado HTTPS de desenvolvimento e inicie Store, DROP e Gateway em terminais separados.

```powershell
dotnet dev-certs https --trust
dotnet run --project DROP-Ecommerce/src/Store/StoreCommerce.Api --launch-profile https
dotnet run --project DROP-Ecommerce/src/Drop/DropCommerce.Api --launch-profile https
dotnet run --project DROP-Ecommerce/src/Gateway/Commerce.Gateway --launch-profile https
```

| Serviço | URL local | Verificação via Gateway |
| --- | --- | --- |
| Gateway | `https://localhost:5000` | `/health` |
| Store | `https://localhost:5001` | `/api/store/health` |
| DROP | `https://localhost:5002` | `/api/drop/health` |

Em `Development`, o Swagger está disponível no Gateway em `/api/store/swagger/index.html` e `/api/drop/swagger/index.html`. No Visual Studio, o perfil `HttpsDRP-Commerce` inicia os três projetos. Há também um [pacote local para Windows](scripts/README.md#backend-local-para-o-front).

Para rodar a suíte de contratos e integração, configure `DRP_CONTRACTS_TEST_POSTGRES` com a conexão a um PostgreSQL local cuja conta de teste possa criar e remover os bancos descartáveis. Os testes que dependem dessa conexão podem ser ignorados quando a variável está ausente.

```powershell
dotnet test DROP-Ecommerce/tests/StoreCommerce.Contracts.Tests/StoreCommerce.Contracts.Tests.csproj
```

## Próximos passos

| Evolução proposta | Aplicação no DRPCommerce |
| --- | --- |
| **Criação assistida por IA via MCP** | Expor ferramentas em um servidor Model Context Protocol para que o lojista possa criar a loja, preparar a vitrine e cadastrar os primeiros produtos pelo assistente. Reutilizar os casos de uso do backend, com permissões da loja, prévia e confirmação antes da publicação. |
| **Cadastro de produtos por planilha** | Oferecer um modelo CSV ou XLSX para preenchimento. No envio, validar categorias, SKUs, variantes e preços, mostrar erros por linha e permitir que o lojista confirme o lote. Registrar o resultado para permitir reenvio sem duplicar produtos. |
| **Integração com ERPs** | Começar com um ERP e definir quem é responsável por cada dado. Usar IDs externos para sincronizar catálogo, estoque e pedidos, com reprocessamento e reconciliação de divergências por loja. |
| **Lojas de infoprodutos e novos formatos de venda** | Reaproveitar identidade, catálogo, checkout e pagamentos. Acrescentar liberação de acesso após a compra, entrega protegida de arquivos ou licenças e gestão de acesso após cancelamento ou estorno. |
| **Operação comercial** | Concluir a homologação de estornos, oferecer tratamento administrativo de pendências financeiras no DROP, evoluir frete para compra de etiquetas e rastreamento, e integrar emissão fiscal. |
| **Atualização do runtime** | Migrar os projetos e as imagens Docker para .NET 10 LTS. O recorte acadêmico usa .NET 9, cujo suporte terminou em novembro de 2026. [Política de suporte do .NET](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) |

### Evolução para alta concorrência

1. **Medir a disputa por estoque e vagas.** Simular picos de entrada na fila, reservas simultâneas e concorrência pela última unidade. Medir latência, vazão e tempo de espera por locks para identificar onde a contenção de fato ocorre.
2. **Estender o CQRS à persistência.** Manter o banco de escrita como fonte de verdade para estoque, fila, reservas e pedidos. Alimentar um banco de leitura separado com projeções para vitrines e consultas do painel. Leituras de projeções podem chegar com atraso. A admissão e a confirmação de estoque consultam o estado transacional da escrita.
3. **Experimentar um motor de armazenamento próprio.** Como linha de pesquisa, prototipar o controle de concorrência para fila e reservas. Comparar o protótipo com PostgreSQL nos mesmos cenários, incluindo recuperação após falhas e preservação das garantias de consistência e durabilidade, antes de decidir se vale evoluir para um motor de banco de dados próprio.

## Documentação

- [Índice da documentação técnica](Documentation/README.md)
- [Solução .NET](DROP-Ecommerce/DROP-Ecommerce.sln)
- [Configuração local e Swagger](Documentation/Shared/StartupProject.md)
- [Implantação em Docker ARM64 na Oracle Cloud](deploy/oracle/README.md)
- [Repositório do frontend do DRPCommerce](https://github.com/GabssMar/DRPCommerce-Frontend)
