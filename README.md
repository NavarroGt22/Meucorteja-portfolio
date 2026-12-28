# MeuCorteJá

SaaS multi-tenant de gestão para barbearias: agendamento online, fila em tempo real, automação de WhatsApp, financeiro e pagamentos por PIX.

🔗 [www.meucorteja.com](https://www.meucorteja.com)

Este repositório é o **frontend** do produto (antigo `styleflow-frontend`): painel admin, app do cliente e site.

## Contexto e contribuição

Projeto independente iniciado em janeiro de 2026, em operação comercial com um cliente. Minha atuação envolve definição da arquitetura e das tecnologias, direcionamento do desenvolvimento assistido por IA, diagnóstico de erros e manutenção da aplicação.

O código público representa o frontend; o backend comercial permanece privado. As informações de arquitetura e testes abaixo descrevem o produto completo.

## Sobre o projeto

O MeuCorteJá reúne a operação de uma barbearia em uma única plataforma. Cada barbearia recebe um painel administrativo e um link próprio, onde os clientes agendam horários ou entram na fila pelo celular, sem instalar aplicativo.

## Funcionalidades

- Agendamento online com disponibilidade por profissional e prevenção de conflitos de horário
- Fila de espera em tempo real com WebSocket
- Confirmações, lembretes e avisos automáticos pelo WhatsApp
- Financeiro, comissões, estoque e controle de ponto
- Assinaturas mensais de clientes, cupons e programa de fidelidade
- Pagamentos por PIX com Mercado Pago
- Teste grátis e cobrança recorrente da plataforma
- Domínios personalizados (white-label) para cada barbearia
- Painel Master com CRM, financeiro da plataforma e acesso de suporte auditado

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, shadcn/ui, Base UI, PWA |
| Backend | Node.js 20, Fastify 5, TypeScript, Zod, WebSocket |
| Banco de dados | PostgreSQL 17, Prisma ORM, Redis (opcional) |
| Autenticação | JWT, refresh token com rotação, bcrypt, RBAC |
| Infraestrutura | Docker, Docker Compose, Nginx, VPS Contabo, Vercel, Cloudflare |
| CI/CD | GitHub Actions, deploy automatizado por webhook |
| Testes | Vitest, Supertest |
| Integrações | Mercado Pago, Evolution API (WhatsApp), n8n, Resend, Google Gemini |

## Arquitetura

```text
Site / Painel admin / App do cliente (Next.js na Vercel)
                    │  HTTPS + WebSocket
                    ▼
        Nginx → API Fastify (Docker na VPS)
                    │
     ┌──────────────┼───────────────┐
 PostgreSQL    Evolution API    Mercado Pago
```

## Segurança

- Isolamento entre clientes com multi-tenancy e Row Level Security no PostgreSQL
- Controle de acesso por papéis e verificação de propriedade dos recursos
- Criptografia AES-256-GCM para dados de pagamento
- Validação de assinatura HMAC-SHA256 nos webhooks
- Idempotência no processamento de pagamentos
- Rate limiting, Helmet, CORS restrito e validação de entrada com Zod
- Sessão administrativa em cookie HttpOnly e acesso de suporte com escopo restrito e auditoria
- Varredura de segredos no repositório com Gitleaks

## Qualidade e deploy

Cada push na branch principal do backend passa por checagem de tipos e mais de 400 testes automatizados no GitHub Actions e dispara a atualização na VPS, que reconstrói a imagem Docker e aplica as migrações do banco. O frontend é publicado automaticamente na Vercel.

## Outros projetos e contato

- [Perfil GitHub](https://github.com/NavarroGt22)
- [Agenda e prontuário para psicólogos](https://github.com/NavarroGt22/psicologia-portfolio)
- [CEBE-Portal — projeto acadêmico em equipe, contribuição no chat em tempo real](https://github.com/gustavojgalvao/CEBE-Portal)
- [LinkedIn](https://www.linkedin.com/in/rafael-oliveira-navarro-de-andrade-822b23367)
