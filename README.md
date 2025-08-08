# Invensa Pro — Render + PostgreSQL + Stripe

## Deploy (Render)
1. Suba os arquivos num repo do GitHub.
2. Render → New → Blueprint → conecte o repo.
3. Apply e aguarde.

### Seed (admin)
No painel do serviço web → Shell:
```
npm run seed
```
Login: `admin@invensa.local` / `admin123`

### Stripe (teste)
- `STRIPE_SECRET_KEY`, `STRIPE_PRICE_BASIC` no Render.
- Webhook `https://SEU_DOMINIO/api/stripe/webhook` com `STRIPE_WEBHOOK_SECRET`.
