# AAC Pro

Plataforma web de Comunicação Aumentativa e Alternativa (CAA) para apoiar a criação de recursos de comunicação e o acompanhamento de atividades. O projeto reúne quadros de comunicação, rotinas visuais e recursos relacionados aos níveis PECS.

## Funcionalidades

- Perfis e quadros de comunicação
- Rotinas visuais e níveis PECS
- Relatórios clínicos e suporte a imagens
- Estrutura preparada para instalação como PWA e evolução de recursos offline

## Tecnologias

- Next.js 15, React 19 e TypeScript
- Prisma com SQLite
- Tailwind CSS
- PWA

## Requisitos

- Node.js e npm

## Executar localmente

```bash
cp .env.example .env
npm install
npx prisma generate
npx prisma db push
npm run seed
npm run dev
```

A aplicação estará disponível no endereço local exibido pelo Next.js. O arquivo `.env` é apenas local: mantenha-o fora do Git e use `.env.example` como referência.

## Documentação

- `docs/DOCUMENTATION.md` — visão geral e uso
- `docs/ARCHITECTURE.md` — arquitetura
- `docs/API.md` — endpoints e contratos