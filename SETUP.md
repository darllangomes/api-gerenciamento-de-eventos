# Setup do Projeto

## Pré-requisitos

- Node.js 18+
- PostgreSQL 14+

## Instalação

1. Clone o repositório
2. Instale dependências `npm install`
3. Configure variáveis de ambiente (copie `.env.example` para `.env`)
4. rode migrations: `npm run typeorm migrations:run`
5. Inicie servidor: `npm run start:dev`

## variáveis de ambiente

Ver `.env.example`

## Estrutura do Projeto

src/
|__ modules/ (Auth, Users, Events, Rooms, Reservations, Notifications)
|__ common/ (Guards, Decorators, Filters)
|__ database/ (Migrations, Seeds)
|__ main.ts

