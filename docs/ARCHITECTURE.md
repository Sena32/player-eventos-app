# Arquitetura: Player Eventos

## Visão geral

Aplicação **Next.js 16 com App Router**, organizada por funcionalidade. O navegador só conversa com o próprio domínio: as rotas `/api/events/*` (Route Handlers) funcionam como **BFF** e repassam as chamadas para a API de dados externa, configurada em `NEXT_PUBLIC_EXTERNAL_API_URL`.

```mermaid
flowchart LR
    Browser[Navegador] --> Pages["Páginas (dashboard)/events"]
    Pages --> Hooks[Hooks TanStack Query<br/>features/events/queries]
    Hooks --> Service[services/events]
    Service --> BFF["Route Handlers<br/>/api/events, /api/events/[id], /api/events/[id]/checkin"]
    BFF --> Rules[Regras puras<br/>features/events/lib]
    BFF --> Client[lib/api/client]
    Client --> Ext[(API externa<br/>JSON estático ou json-server)]
```

## Módulos

| Módulo | Responsabilidade | Pasta |
|---|---|---|
| Páginas | Listagem e detalhe de eventos; `/` redireciona para `/events` | `src/app/(dashboard)` |
| BFF | Rotas de leitura e de check-in que falam com a API externa | `src/app/api/events` |
| Domínio de eventos | Componentes, queries, schemas Zod e regras de check-in, métricas e filtros | `src/features/events` |
| Cliente HTTP | Chamadas à API externa, tratamento de erro, montagem do detalhe e persistência no json-server | `src/lib/api` |
| Services | Chamadas do cliente ao BFF | `src/services/events` |
| Estado de UI | Filtros e estado da interface (Zustand) | `src/store` |
| UI compartilhada | Componentes shadcn, layout e gráficos | `src/components` |

## Estrutura

```
src/
├── app/            # Rotas App Router e Route Handlers (api/events/...)
├── features/events # Domínio eventos (componentes, queries, schemas, lógica de check-in)
├── components/     # UI compartilhada (shadcn, layout, charts)
├── lib/            # Utilitários e cliente HTTP
├── services/       # Chamadas ao BFF a partir do cliente
├── store/          # Stores Zustand
└── types/          # Tipos compartilhados
e2e/                # Testes Playwright
```

Contratos e enums da API: `.cursor/rules/03-api-reference.mdc`.

## Fluxo principal: check-in

1. Na tela de detalhe, o operador registra a entrada ou a saída de um participante.
2. O hook de mutação chama `POST /api/events/[id]/checkin` pelo service.
3. O Route Handler busca o detalhe do evento (`fetchEventDetailSnapshot`) e aplica `registerCheckin`, uma função pura que valida o tipo de participante e o status do evento.
4. Com json-server, o BFF grava em sequência `POST /checkins`, `PATCH /participants/:id` e `PATCH /events/:id`. Com JSON estático, as regras rodam, mas nada é gravado na origem.
5. A resposta atualiza o cache do TanStack Query (`setQueryData`) e a tela de detalhe.

## Decisões técnicas

1. **Next.js App Router + Route Handlers como BFF.** O browser chama apenas o próprio domínio (`/api/events/...`). Isso evita expor CORS e chaves em cenários futuros e permite adaptar uma API de leitura estática e outra local com CRUD sem mudar o front.
2. **TanStack Query para dados remotos.** Cache, refetch e chaves estáveis (`eventsKeys`) centralizam o estado de servidor. O detalhe do evento é atualizado após check-in via `setQueryData` ou resposta do BFF.
3. **Regras de check-in em funções puras (`registerCheckin`).** VIP (múltiplas entradas e saídas), normal (uma entrada; nova tentativa com feedback e registro de erro), evento fechado ou cancelado bloqueados. Tudo testável com Vitest, independente de HTTP.
4. **Dois "modos" de API no mesmo contrato.** `fetchEventDetailSnapshot` distingue JSON aninhado (arquivo único) de json-server (agrega `events` + `participants` + `checkins`). Assim um único `EventDetail` Zod vale para produção estática e para dev com escrita.
5. **Client Components só onde necessário.** Listagem e detalhe com formulários, gráficos e diálogos usam `'use client'`; o restante segue RSC quando possível.
6. **Zod na borda.** Respostas da API e payloads de formulário são validados antes de chegar à UI, reduzindo `undefined` silencioso.
7. **Redirecionar `/` → `/events`.** A experiência principal é a listagem; evita uma "home" vazia.

## Uso de IA no desenvolvimento

O projeto foi desenvolvido com o Cursor, usando rules especializadas, MCPs, testes e code review:

- **Análise do case:** as regras de negócio foram fragmentadas em rules para o Cursor, junto com um boilerplate inicial na stack escolhida.
- **Boilerplate:** gerado por um prompt preparado com o Claude.
- **Configuração:** as rules com as regras do projeto foram adicionadas ao Cursor.
- **Implementação:** os requisitos foram implementados com o agent do Cursor, que gerava os testes seguindo as rules.
- **Revisão final** do projeto.

## Pontos de atenção

- O `tsc` acusa 4 erros de tipo, que tendem a quebrar o `next build`.
- O `package-lock.json` está dessincronizado com o `package.json`.
- Não há CI nem deploy; a aplicação depende de uma API externa (json-server).
- `events-list.tsx` e `event-detail-view.tsx` concentram muita lógica.
- O check-in grava em três chamadas separadas, sem atomicidade nem idempotência.
- `playwright-report/` e `test-results/` estão versionados e deveriam ir para o `.gitignore`.

## Melhorias com mais tempo

- Persistência opcional no browser (ex.: `localStorage` por `eventId`) quando a API for só leitura, para não perder simulações ao dar refresh.
- Autenticação e perfis (operador vs leitura), com proteção das rotas de mutação.
- Testes E2E cobrindo listagem, filtro, detalhe e fluxo de check-in.
- Logger estruturado, correlacionando erros entre BFF e cliente.
- Revisão de acessibilidade (`aria-*`, foco em modais) e textos externalizados se o produto for multilíngue.
