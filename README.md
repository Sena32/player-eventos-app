<div align="center">

# Player Eventos

**Painel web para gestão de eventos: listagem com filtros, detalhe com métricas e gráficos e fluxo de check-in e check-out.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/player-eventos-app)
![Status](https://img.shields.io/badge/status-estudo-yellow)

[Documentação](docs/) · [Reportar problema](https://github.com/Sena32/player-eventos-app/issues)

</div>

## Sobre

Painel para acompanhar eventos e registrar a entrada e a saída de participantes, com regras diferentes para participantes VIP, normais e eventos encerrados. Foi feito como desafio técnico, para praticar Next.js com App Router, um BFF em Route Handlers e regras de negócio isoladas e testadas.

## Funcionalidades

- Listagem de eventos com busca, filtros e ordenação
- Detalhe do evento com métricas e gráficos
- Check-in e check-out com regras por tipo de participante (VIP entra e sai várias vezes; normal entra uma vez)
- Bloqueio de check-in em eventos encerrados ou cancelados
- Tema claro e escuro

## Stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · shadcn/ui · TanStack Query · Zustand · Zod · Recharts · Vitest · Playwright

## Como rodar

Pré-requisitos: Node.js 24+ e uma API de dados (json-server local, veja o setup).

```bash
npm install
cp .env.example .env.local   # preencha NEXT_PUBLIC_EXTERNAL_API_URL
npm run dev
```

Abra http://localhost:3000. Sem `NEXT_PUBLIC_EXTERNAL_API_URL`, as rotas do BFF respondem 503. Como subir a API com json-server em [docs/SETUP.md](docs/SETUP.md).

## Testes

```bash
npm run test:run
```

Testes unitários das regras de check-in, métricas, filtros e cliente HTTP. Os testes E2E (`npm run test:e2e`) ainda cobrem só a página inicial.

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md): BFF, módulos, fluxo de check-in, decisões técnicas e uso de IA no desenvolvimento
- [Setup](docs/SETUP.md): variáveis de ambiente, API com json-server e comandos

## O que estudei aqui

- Next.js App Router com Route Handlers como BFF
- Estado de servidor com TanStack Query e estado de UI com Zustand
- Validação na borda com Zod
- Regras de negócio em funções puras, testadas com Vitest
- Desenvolvimento assistido por IA com rules especializadas no Cursor

## Roadmap

- [x] Listagem, detalhe com métricas e fluxo de check-in
- [ ] Corrigir os 4 erros de tipo do `tsc`, sincronizar o `package-lock` e adicionar CI
- [ ] Deploy na Vercel com uma API de dados acessível
- [ ] Testes E2E do fluxo real (listagem, detalhe e check-in)
- [ ] Quebrar `events-list.tsx` e `event-detail-view.tsx` em componentes menores
- [ ] Check-in atômico e idempotente

---
<div align="center">Feito por <a href="https://github.com/Sena32">Ailton Sena</a></div>
