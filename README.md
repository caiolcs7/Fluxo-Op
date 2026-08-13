# Fluxo OP — Controle operacional do estoque

MVP web para acompanhar a separação dos materiais de Ordens de Produção. O Protheus permanece como ERP principal; nesta versão, a entrada de OPs é **simulada e armazenada localmente**, sem chamadas reais ao ERP.

## O que está implementado

- Login com três perfis: operador, supervisor e administrador.
- Fila de OPs com isolamento por operador.
- Ações separadas para assumir, iniciar e concluir uma OP.
- Cronômetro baseado exclusivamente em timestamps do backend.
- Alerta visual nos 20% finais e identificação de atraso.
- Busca por código ou descrição de material.
- Sugestões de OPs com materiais em comum.
- Várias OPs simultâneas por operador, mas apenas um responsável por OP.
- Reatribuição pelo supervisor ou administrador.
- Reabertura de OP concluída somente pelo administrador.
- Simulação administrativa de recebimento, atualização e cancelamento.
- Histórico imutável de eventos e logs técnicos da simulação.
- Dashboard com volume recebido, concluído, aberto, atrasado, prazo e produtividade.
- Regra de prazo configurável no banco e na interface administrativa.
- Migration PostgreSQL e carga opcional de dados fictícios.

Os requisitos confirmados e as pendências estão em [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).

## Arquitetura

```text
apps/web   React + TypeScript + Vite
    │
    │ REST/JSON
    ▼
apps/api   NestJS + TypeScript
    │
    ├── autenticação e RBAC
    ├── regras de OP e prazo
    ├── auditoria e dashboard
    ├── simulação do Protheus
    └── porta ProtheusClient sem contrato inventado
    │
    ▼
PostgreSQL
```

Foi adotado um monólito modular. Redis, filas e microserviços não foram introduzidos porque ainda não existe necessidade operacional comprovada. Consulte [arquitetura](docs/ARCHITECTURE.md), [modelo de dados](docs/DATA_MODEL.md) e [contratos internos](docs/API_CONTRACTS.md).

## Requisitos locais

- Node.js 22.12 ou superior.
- pnpm 11 ou superior.
- PostgreSQL 16 ou superior, ou Docker com Compose.

O `docker-compose.yml` disponibiliza PostgreSQL 17 para desenvolvimento. O Docker não é uma dependência da aplicação em produção.

## Instalação

Na raiz do projeto:

```powershell
Copy-Item .env.example .env
Copy-Item apps/web/.env.example apps/web/.env
pnpm install
docker compose up -d
pnpm db:migrate
pnpm dev
```

Acesse:

- Interface: `http://localhost:5173`
- API: `http://localhost:3001/api`
- Swagger: `http://localhost:3001/docs`
- Health check: `http://localhost:3001/api/health`

As contas demonstrativas são criadas na primeira inicialização quando `SEED_DEMO_DATA=true`. Os e-mails e as senhas são exatamente os valores configurados no `.env`; não existem credenciais gravadas no código.

## Variáveis de ambiente

| Variável | Finalidade |
|---|---|
| `NODE_ENV` | Ambiente: development, test, staging ou production |
| `API_PORT` | Porta HTTP do backend |
| `DATABASE_URL` | Conexão PostgreSQL |
| `CORS_ORIGIN` | Origens web permitidas, separadas por vírgula |
| `JWT_SECRET` | Segredo de assinatura, mínimo de 32 caracteres |
| `JWT_EXPIRES_IN` | Duração do token de acesso |
| `SEED_DEMO_DATA` | Habilita contas e OPs fictícias |
| `DEMO_*_EMAIL` | E-mails das três contas demonstrativas |
| `DEMO_*_PASSWORD` | Senhas das três contas demonstrativas |
| `VITE_API_URL` | URL pública da API usada pelo frontend |

Não use os valores de exemplo em homologação ou produção. Em produção, mantenha `SEED_DEMO_DATA=false` e forneça segredos pelo mecanismo seguro da plataforma.

## Regra provisória de prazo

Não há histórico suficiente para calcular uma média real. O MVP usa a aproximação aprovada:

```text
30 minutos
+ 5 minutos por material distinto acima de 5
+ 2 minutos por unidade acima de 2 em cada material
```

O total é arredondado para cima a cada cinco minutos. A regra fica em `time_rules` e pode ser ajustada pelo administrador. A estimativa é exibida antes do início da separação e fica congelada quando o trabalho começa. O backend continua registrando início, prazo e entrega para os indicadores, mas a interface operacional não mostra uma contagem regressiva.

Uma explicação pronta para apresentação está em [`docs/TIME_ESTIMATION.md`](docs/TIME_ESTIMATION.md).

## Execução e banco

```powershell
# Executar tudo em modo de desenvolvimento
pnpm dev

# Aplicar migrations
pnpm db:migrate

# Reverter a última migration
pnpm db:revert

# Build de produção
pnpm build
```

O TypeORM está com `synchronize: false`. Mudanças de esquema devem sempre usar migrations revisáveis.

## Testes e validações

```powershell
pnpm lint
pnpm test
pnpm build
```

Os testes atuais cobrem:

- prazo base de 30 minutos;
- acréscimos por materiais e unidades;
- arredondamento;
- alerta nos 20% finais;
- identificação de atraso;
- transições operacionais permitidas e bloqueadas;
- apresentação do tempo estimado sem contagem regressiva;
- mensagens para validação, autenticação, permissão, registro ausente, conflito, limite de tentativas, indisponibilidade e falha interna.

A proteção contra duplicação utiliza `external_id` único no PostgreSQL e retorno idempotente quando a simulação recebe novamente o mesmo identificador.

## Estrutura de pastas

```text
apps/
  api/src/
    auth/              autenticação
    common/            guards e decorators
    database/          entidades e migrations
    dashboard/         indicadores
    integration-logs/  observabilidade técnica
    orders/            serviços, repositório e fluxo das OPs
    protheus/           porta isolada da integração futura
    seed/               massa fictícia opcional
    simulation/         entrada administrativa simulada
    time-rules/         prazo e classificação temporal
    users/              usuários e papéis
  web/src/
    components/        componentes operacionais
    context/           sessão do usuário
    lib/               API e formatação
    pages/             telas por responsabilidade
docs/                  requisitos, arquitetura, banco e contratos
```

## Integração futura com Protheus

Nenhum endpoint, tabela, campo, autenticação ou JSON do Protheus foi inventado. `ProtheusClient` informa explicitamente que está sem configuração. Antes da implementação real, a equipe de TI precisa fornecer:

- URL base, endpoints e métodos HTTP;
- autenticação, headers e timeouts aceitos;
- requests e responses reais;
- identificador e status reais da OP;
- operação que representa a baixa/pagamento;
- paginação ou consulta incremental disponível;
- decisão sobre quais ações do novo sistema voltam ao ERP.

Quando esses contratos forem conhecidos, a simulação poderá continuar como ferramenta de homologação e um cliente real será registrado atrás da mesma fronteira de integração.

## Ambientes e implantação

- **development:** banco local e dados fictícios.
- **staging/homologação:** banco separado e API Protheus de homologação, quando fornecida.
- **production:** sem seed, segredos externos, HTTPS, observabilidade centralizada e backup PostgreSQL.

Não execute testes automatizados contra o Protheus de produção. A estratégia de polling, webhook ou eventos permanece pendente até a API real confirmar o que oferece.
