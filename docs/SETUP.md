# Setup: Player Eventos

## Pré-requisitos

| Ferramenta | Versão | Como verificar |
|---|---|---|
| Node.js | 24+ (conforme `engines` no `package.json`) | `node --version` |
| npm | o que vem com o Node | `npm --version` |
| json-server | para a API local com escrita | `json-server --version` |

## Variáveis de ambiente

Copie `.env.example` para `.env.local`.

| Variável | Obrigatória | Descrição | Exemplo |
|---|---|---|---|
| `NEXT_PUBLIC_EXTERNAL_API_URL` | sim | Base da API consumida pelo BFF (`/api/events/*`): JSON estático (somente leitura) ou json-server local | `http://localhost:3001` |
| `NEXT_PUBLIC_EXTERNAL_API_KEY` | não | Enviada como `Authorization: Bearer` se preenchida | `minha-chave` |
| `NEXT_PUBLIC_APP_NAME` | não | Nome exibido na aplicação | `Player Eventos` |
| `NEXT_PUBLIC_APP_URL` | não | URL pública da aplicação | `http://localhost:3000` |

Sem `NEXT_PUBLIC_EXTERNAL_API_URL`, as rotas do BFF retornam erro de configuração (503).

## API local com json-server (recomendado)

A massa pública (ex.: GitHub Pages) é somente leitura. Para persistir check-ins durante o desenvolvimento, suba o json-server com o repositório de dados de teste:

```bash
git clone https://github.com/ThiagoLifters/api_test.git
cd api_test
npm install -g json-server
json-server --watch db.json --port 3001
```

E no `.env.local`:

```env
NEXT_PUBLIC_EXTERNAL_API_URL=http://localhost:3001
```

O BFF detecta o formato "coleções separadas" (`/events`, `/participants`, `/checkins`), monta o detalhe do evento e, no `POST /api/events/[id]/checkin`, orquestra `POST /checkins`, `PATCH /participants/:id` e `PATCH /events/:id`. Com payload aninhado (JSON estático com `participants` no mesmo arquivo), as regras rodam no servidor, mas não há escrita na origem.

## Rodando localmente

```bash
git clone https://github.com/Sena32/player-eventos-app.git
cd player-eventos-app
npm install
cp .env.example .env.local
npm run dev
```

Abra http://localhost:3000. A raiz `/` redireciona para `/events`.

## Comandos

| Comando | Uso |
|---|---|
| `npm run dev` | Servidor de desenvolvimento (Turbopack) |
| `npm run build` | Build de produção |
| `npm run start` | Servidor após o build |
| `npm run lint` | ESLint |
| `npm run type-check` | TypeScript sem emitir arquivos |
| `npm test` / `npm run test:run` | Vitest (modo watch / execução única) |
| `npm run test:coverage` | Vitest com cobertura |
| `npm run test:e2e` | Playwright |

## Problemas comuns

| Sintoma | Solução |
|---|---|
| As rotas `/api/events` respondem 503 | Defina `NEXT_PUBLIC_EXTERNAL_API_URL` no `.env.local` e reinicie o `npm run dev`. |
| O check-in funciona, mas some ao recarregar | A API configurada é JSON estático (somente leitura). Use o json-server. |
| `npm ci` falha | O `package-lock.json` está dessincronizado; use `npm install`. |
| `npm run build` falha com erros de tipo | Há 4 erros de tipo conhecidos; rode `npm run type-check` para vê-los. |
