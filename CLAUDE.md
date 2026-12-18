# Frota Leve

SaaS multi-tenant de gestão de frotas para empresas brasileiras. Visão do produto em `IDEIA.MD`; plano em
`ROADMAP.MD` (leia a seção da tarefa antes de começar, ali estão as subtarefas e os critérios de aceite).

## Deploy

Um push na `main` faz deploy de produção: `.github/workflows/deploy.yml` (`on: push: branches: [main]`) gera as
imagens e sobe a stack no servidor via SSH. Por isso todo trabalho vai em branch e entra por PR; nunca dê push
direto na `main`. O `.claude/settings.json` bloqueia esse push e o reset do banco.

## Comandos

```bash
npm run dev:backend                # API + serviços (PostgreSQL e Redis)
npm run services:up                # sobe só os containers (services:down para parar)
npm run db:migrate -- --name <n>   # cria e aplica migration
npm run build | test | lint | type-check   # monorepo inteiro (Turborepo)
cd apps/api && npx jest caminho/arquivo.spec.ts   # um teste (e2e: --config jest.e2e.config.cjs)
```

O lint da API roda com `--max-warnings=0`: aviso também quebra o CI. `db:reset` apaga o banco; só em base local.

## Armadilhas e decisões

- Importe o Prisma de `@frota-leve/database`, nunca de `@prisma/client`: o pacote reexporta o singleton e os tipos
  gerados, e é o único ponto que controla a instância.
- Todo dado de tenant é filtrado por `tenantId`, porque uma falha aqui vaza dados entre clientes. O controller
  obtém o contexto por `getActorContext(req)` (privado em cada controller) e o service sempre usa
  `where: { tenantId }`. Tabela com tenant tem `@@index([tenantId])`.
- Limites do plano (`PLAN_LIMITS` em `@frota-leve/shared`) são checados no service antes de criar o recurso, com
  `PlanLimitError`.
- Cadeia de auth nas rotas: `authenticate` → `tenantMiddleware` → `authorize(...roles)`. Papéis, do maior ao menor:
  `OWNER > ADMIN > MANAGER > OPERATOR > DRIVER > FINANCIAL > VIEWER`.
- Os schemas Zod ficam em `packages/shared/src/dtos/` e valem para api e web; a API os aplica com
  `validate(schema, 'body' | 'query' | 'params')`.
- Erros usam as classes de `apps/api/src/shared/errors/`; a resposta é `{ success, data?, error?: { code, message, details } }`.
  Listas paginadas: `{ data, meta: { page, limit, total, totalPages } }`.
- Variáveis de ambiente são validadas no boot em `apps/api/src/config/env.ts`; ao criar uma, declare lá.
- Os schedulers de alerta (`<feature>-alert.scheduler.ts`) são iniciados em `server.ts`; um novo precisa ser
  registrado ali.
- Upload usa o middleware `upload` (multer) de `src/middlewares/upload.ts`. Importação CSV/XLSX segue o padrão
  `POST /import?preview=true|false`.
- Rotas ficam sob `/api/v1/`.

### Angular 21 (`apps/web`)

- Sem NgModules e sem `standalone: true` (é o padrão; nunca `standalone: false`). Rotas lazy por `loadChildren`.
- Use `input()`, `output()`, `viewChild()` e `inject()`, não os decorators nem o construtor. Guards e interceptors
  são funcionais; rota por papel usa `roleGuard` com `data: { roles: [...] }`.
- Chamadas HTTP passam pelo `ApiService` (`core/services/api.ts`). `HttpClient` direto só para upload (FormData) e
  download de blob.

## Convenções

- Arquivos e URLs em kebab-case; tabelas e colunas em snake_case.
- Comentários em português (regra de negócio) ou inglês (infraestrutura); mensagens ao usuário em português.
- Commits convencionais (`feat:`, `fix:`, `docs:`...). Branches `feature/TASK-ID-descricao` e `fix/TASK-ID-descricao`.
- Testes `.spec.ts` ao lado do código e `.e2e-spec.ts` para e2e.
