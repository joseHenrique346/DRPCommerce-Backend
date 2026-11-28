# Deploy Docker ARM64 na Oracle

Cada VM executa somente seu servico. Os Dockerfiles ficam nos projetos executaveis; cada pasta abaixo contem um `compose.yaml` independente e um `.env.example`. PostgreSQL e Redis nao sao criados por esses Composes.

| Pasta | VM | Porta publicada |
| --- | --- | --- |
| `store/` | Vitrine: `10.0.2.96` | `10.0.2.96:8080` -> container `8080` |
| `drop/` | Drop: `10.0.2.85` | `10.0.2.85:8080` -> container `8080` |
| `gateway/` | YARP: `10.0.0.7`, publico `147.15.67.122` | `10.0.0.7:443` -> container `8443` |

As VMs Ampere A1 usam ARM64 (`uname -m`: `aarch64`). Instalar Docker Engine e Docker Compose, com o daemon habilitado na inicializacao. O runtime .NET acompanha as imagens; o host nao precisa de SDK para executa-las.

## Build das imagens

Na raiz do repositorio, executar os comandos abaixo com Docker em Linux containers. Funcionam tambem no PowerShell com Docker Desktop e emulacao ARM64 habilitada:

```bash
docker buildx build --platform linux/arm64 --load -f DROP-Ecommerce/src/Store/StoreCommerce.Api/Dockerfile -t drpcommerce/store:oracle-arm64 .
docker buildx build --platform linux/arm64 --load -f DROP-Ecommerce/src/Drop/DropCommerce.Api/Dockerfile -t drpcommerce/drop:oracle-arm64 .
docker buildx build --platform linux/arm64 --load -f DROP-Ecommerce/src/Gateway/Commerce.Gateway/Dockerfile -t drpcommerce/gateway:oracle-arm64 .
```

O contexto deve ser a raiz do repositorio: as APIs dependem dos projetos irmaos e de Shared. O SDK compila na arquitetura nativa do builder e publica para ARM64 usando `TARGETARCH`. A `.dockerignore` exclui configuracoes locais, certificados e artefatos.

Conferir a arquitetura de cada imagem:

```bash
docker image inspect drpcommerce/store:oracle-arm64 --format '{{.Os}}/{{.Architecture}}'
docker image inspect drpcommerce/drop:oracle-arm64 --format '{{.Os}}/{{.Architecture}}'
docker image inspect drpcommerce/gateway:oracle-arm64 --format '{{.Os}}/{{.Architecture}}'
```

O resultado deve ser `linux/arm64`. Os modelos abaixo usam a tag da release do TCC, `2026.11.24-aa82ff6-arm64`. Se você usar o build local acima ou uma nova release, informe a tag efetivamente carregada na VM em `STORE_IMAGE`, `DROP_IMAGE` e `GATEWAY_IMAGE`.

## Entregar as imagens

Usar um registry ou exportar os arquivos para enviar a CloudOps. Para exportar no Windows, criar as pastas de entrega no PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path artifacts/oracle-docker/store,artifacts/oracle-docker/drop,artifacts/oracle-docker/gateway
```

Exportar cada imagem com Docker:

```bash
docker image save -o artifacts/oracle-docker/store/image.tar drpcommerce/store:oracle-arm64
docker image save -o artifacts/oracle-docker/drop/image.tar drpcommerce/drop:oracle-arm64
docker image save -o artifacts/oracle-docker/gateway/image.tar drpcommerce/gateway:oracle-arm64
```

Copiar para cada pasta de entrega seu `compose.yaml` e `.env.example` de `deploy/oracle/`. Juntar este guia e, nas APIs, o SQL de migration gerado abaixo. As tres pastas podem ser enviadas em um unico ZIP; CloudOps deve copiar apenas a pasta do respectivo modulo para cada VM. Nao incluir `.env` reais nem certificados privados no ZIP ou no git. Imagens e pacotes gerados ficam em `artifacts/`, ignorado pelo git.

Na pasta do servico recebida pela VM:

```bash
docker load -i image.tar
cp .env.example .env
chmod 600 .env
nano .env
```

Executar `cp` somente na primeira instalacao. Nas atualizacoes, preservar o `.env` existente e conferir novas variaveis e a tag da imagem.

Com registry, publicar as imagens no registro escolhido e configurar a referencia completa no `.env`. Exemplo para Store:

```bash
docker tag drpcommerce/store:oracle-arm64 REGISTRO/PROJETO/store:VERSAO
docker push REGISTRO/PROJETO/store:VERSAO
```

Na VM, executar `docker compose pull` antes de iniciar. Publicar uma imagem nao atualiza um container em execucao; a etapa de deploy continua necessaria.

## Ambiente do TCC

Use cada modelo como referência para editar o `.env` da VM correspondente. Preserve os valores já configurados e substitua os campos `SUBSTITUA_...` pelas credenciais daquele ambiente.

| VM | Arquivo em uso | O que precisa ser preenchido |
| --- | --- | --- |
| Vitrine | `~/drp-vitrine-release/.env` | Senha de `store_api` no banco `storecommercedb` (porta `5433`), chaves compartilhadas com o Drop e credenciais dos fluxos de pagamento demonstrados. [Modelo da Vitrine](store/.env.example) |
| Drop | `~/drp-drop-release/.env` | Senha de `drop_api` no banco `dropcommercedb` (porta `5432`), as mesmas chaves JWT e interna da Vitrine e a chave própria da fila. [Modelo do Drop](drop/.env.example) |
| YARP | `~/gateway/.env` | Caminho e senha do PFX na VM. O modelo inclui as duas APIs privadas e a rota do frontend para `10.0.0.7:8081`. [Modelo do YARP](gateway/.env.example) |

Use `openssl rand -hex 32` uma vez para cada chave que ainda precisar criar. As duas APIs compartilham `Security__SigningKey` e `Security__InternalServiceKey`, com valores diferentes entre si. `DropQueue__PurchaseIdentityKey` é uma terceira chave, exclusiva e estável, exigida na entrada da fila. Preserve o volume de Data Protection da Vitrine, pois ele guarda as chaves usadas para ler as credenciais de integrações persistidas no banco.

As APIs são publicadas nos IPs privados na porta `8080`. O Drop usa a raiz privada da Vitrine para chamadas internas. As duas APIs confiam no IP de saída do YARP configurado em `Security__TrustedProxies__0`, esperado como `10.0.0.7`.

O domínio público é `www.drpcommerce.com.br`. O painel abre em `/admin` e as lojas usam o slug no caminho. `Security__AllowedOrigins__0` recebe a origem HTTPS e `AllowedHosts` recebe os hosts aceitos, sem protocolo ou caminho. Ao mesclar, retire `Security__StorefrontBaseDomain` e as entradas do antigo esquema de subdomínios.

Mantenha segredos entre aspas simples para preservar `$`. Em um valor entre aspas simples do Compose, escreva uma aspa simples interna como `\'`. Aplique também o escaping da connection string Npgsql quando necessário.

### Mensalidades dos planos

Preencha o bloco `PlatformBilling__*` da Vitrine com o ID numérico, o token e o segredo do webhook da aplicação do vendedor de teste da plataforma. Use `Sandbox` e `AllowProduction=false`. Para a assinatura com pagamento pendente, o Mercado Pago orienta usar a credencial da seção **Credenciais de produção** da aplicação criada sob a própria conta vendedora de teste. [Procedimento do Mercado Pago](https://www.mercadopago.com.br/ajuda/35888)

O e-mail do dono da loja demo no DRP é enviado ao Mercado Pago na criação da assinatura. Cadastre o dono com o e-mail do comprador de teste e use esse comprador na tela hospedada. O retorno da assinatura é `/admin/financeiro`. A concessão do plano depende da confirmação da primeira fatura.

Na aplicação do vendedor de teste, configure o webhook em `https://www.drpcommerce.com.br/api/store/api/platform-billing/mercado-pago/webhook`, com os tópicos `payment`, `subscription_preapproval` e `subscription_authorized_payment` quando disponíveis para a aplicação. Ensaie a chegada da notificação e a atualização do plano no painel. [Fluxo de assinatura](../../Documentation/Shared/PlanosEContratos.md#parte-5--assinatura-mensal-automática-da-plataforma)

### Compras na vitrine e nos drops

Para demonstrar o Checkout Pro dos pedidos, preencha o token e o segredo de webhook do vendedor de teste da loja no bloco `MercadoPago__*` da Vitrine. No painel, conecte a conta Sandbox por token e selecione Mercado Pago Sandbox para a loja. A conexão por token tem validade local de uma hora. Faça a conexão perto do ensaio ou da apresentação. Se o roteiro só demonstra a mensalidade do plano, defina `MercadoPago__Enabled=false`.

Se a apresentação incluir a autorização OAuth, preencha também `MercadoPago__ClientId` e `MercadoPago__ClientSecret` e registre o callback `https://www.drpcommerce.com.br/api/store/api/integrations/mercado-pago/oauth/callback`. O painel retorna a `/admin/integracoes` após a autorização. Use o endereço de webhook exibido para a conexão da loja, com o tópico `payment`. O retorno do pagamento usa `/{storeSlug}/pagamento` para que o frontend abra o pedido correspondente. [Fluxo de pagamentos da loja](../../Documentation/Shared/MercadoPago.md)

### Cotação de frete

Se a demonstração incluir cotação de frete no Melhor Envio, preencha as variáveis do bloco `MelhorEnvio__*` da Vitrine, habilite `MelhorEnvio__Sandbox__Enabled` e conecte a conta de teste no painel. Registre o callback `https://www.drpcommerce.com.br/api/store/api/integrations/melhor-envio/oauth/sandbox/callback`. Para a cotação, a loja precisa de CEP de origem e os produtos físicos precisam de peso e dimensões. Para demonstrar retirada, habilite essa opção nas configurações da loja. [Cotação no checkout](../../Documentation/Shared/MelhorEnvio.md#cotação-no-checkout)

## HTTPS no Gateway

O Gateway termina TLS diretamente no Kestrel, em `8443` no container e `443` na VM. Provisionar um PFX valido com chave privada e cadeia no caminho `TLS_CERTIFICATE_PATH`; preencher `Kestrel__Certificates__Default__Password` e apontar o DNS publico para `147.15.67.122`.

O usuario `app` do container tem UID 1654 e precisa ler o arquivo. Exemplo de permissoes:

```bash
sudo chown root:1654 /opt/drpcommerce/certs/gateway.pfx
sudo chmod 640 /opt/drpcommerce/certs/gateway.pfx
```

O certificado e montado somente para leitura; o Compose falha se o arquivo nao existir. O health check usa HTTP em `127.0.0.1:8080` dentro do container, sem publicar essa porta. A porta 80 nao e publicada e nao ha redirecionamento HTTP implicito.

Nao configurar `ASPNETCORE_HTTPS_PORT=443` nas APIs privadas: a chamada direta Drop -> Store usa HTTP na rede privada protegida. Se houver outro proxy HTTP antes do YARP, revisar o forwarding no Gateway; este modelo pressupoe HTTPS chegando diretamente ao YARP.

## Migrations

As APIs nao aplicam migrations automaticamente. Na maquina de backend, com .NET SDK, CLI `dotnet-ef` 9 e configuracao de design-time disponiveis, gerar SQL idempotente do mesmo commit das imagens:

```bash
dotnet ef migrations script --idempotent --project DROP-Ecommerce/StoreCommerce.Infrastructure.Data --startup-project DROP-Ecommerce/src/Store/StoreCommerce.Api --output artifacts/oracle-docker/store/migrations.sql
dotnet ef migrations script --idempotent --project DROP-Ecommerce/DropCommerce.Infrastructure.Data --startup-project DROP-Ecommerce/src/Drop/DropCommerce.Api --output artifacts/oracle-docker/drop/migrations.sql
```

Gerar SQL nao aplica alteracoes. Fazer backup e revisar os scripts antes de executa-los. Com `psql` instalado na VM de cada API, aplicar o arquivo recebido na pasta do servico:

```bash
# Na Vitrine
psql -h 10.0.2.169 -p 5433 -U USUARIO_MIGRATION_STORE -d storecommercedb -W --set ON_ERROR_STOP=on --file migrations.sql

# No Drop
psql -h 10.0.2.169 -p 5432 -U USUARIO_MIGRATION_DROP -d dropcommercedb -W --set ON_ERROR_STOP=on --file migrations.sql
```

Bases legadas com historico divergente exigem reconciliacao antes do script idempotente. Voltar uma imagem nao desfaz migrations.

## Iniciar e atualizar

Na pasta de cada servico, depois de configurar o ambiente e preparar o banco:

```bash
docker compose config --quiet
docker compose up -d --pull never
docker compose ps
docker compose logs --tail 100
```

Iniciar Vitrine, depois Drop e depois Gateway. Para atualizar, carregar ou baixar a nova imagem, ajustar sua referencia no `.env`, aplicar migrations quando necessario e executar `docker compose up -d --pull never`.

Os containers usam usuario sem privilegios, ambiente `Production`, logs com rotacao, health check e `restart: unless-stopped`. Cada Compose tem um volume persistente de Data Protection; preservar os volumes nas atualizacoes. Nao usar `docker compose down -v` como rotina de deploy.

O `/health` retorna `200 Healthy` sem autenticacao e verifica somente o processo HTTP. Pelo Gateway:

```text
https://DOMINIO_API/health
https://DOMINIO_API/api/store/health
https://DOMINIO_API/api/drop/health
```

Testar tambem login/CSRF e uma operacao do Drop que consulte o Store. O Gateway bloqueia `/api/store/api/internal` e `/api/drop/api/internal` e seus descendentes; a integracao direta privada permanece disponivel. Swagger/OpenAPI das APIs so sao expostos em `Development`.

Um estado `unhealthy` sinaliza falha; o Docker nao reinicia o processo somente por esse estado. A politica de reinicio atua quando o processo termina e nas demais condicoes dessa politica.

## Rede para CloudOps

| Origem | Destino | TCP |
| --- | --- | --- |
| Internet | YARP (`147.15.67.122`) | 443 |
| YARP (`10.0.0.7`) | Vitrine (`10.0.2.96`) | 8080 |
| YARP (`10.0.0.7`) | Drop (`10.0.2.85`) | 8080 |
| Drop | Vitrine (`10.0.2.96`) | 8080 |
| Vitrine | PostgreSQL (`10.0.2.169`) | 5433 |
| Drop | PostgreSQL (`10.0.2.169`) | 5432 |
| IPs administrativos -> jump host | YARP -> VMs privadas | 22 |

Confirmar as origens com `ip route get`, considerando as duas VNICs e o NAT do Docker. Ajustar regras OCI, firewall Linux e `pg_hba.conf`. Portas publicadas pelo Docker passam por regras de encaminhamento/NAT; nao pressupor que regras `INPUT`/UFW existentes filtrem esse trafego. Conferir o backend de firewall e as regras apropriadas, como `DOCKER-USER` com iptables.

Redis nao e usado pelo codigo atual. As portas locais 5000/5001/5002 e a porta 5434 do antigo Zabbix nao participam deste deploy.

## Runtime

Os Dockerfiles acompanham o target atual `net9.0`. O .NET 9 encerrou suporte em 10/11/2026; planejar a migracao do projeto e das imagens para .NET 10 LTS para manter suporte em producao. A containerizacao nao atualiza automaticamente o target.

Referencias: [builds multiplataforma](https://docs.docker.com/build/building/multi-platform/), [compilacao cruzada .NET](https://devblogs.microsoft.com/dotnet/improving-multiplatform-container-support/), [firewall Docker](https://docs.docker.com/engine/network/packet-filtering-firewalls/) e [suporte .NET](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).
