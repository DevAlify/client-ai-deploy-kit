# client-ai-deploy-kit — Kit de deploy de IA na infra do cliente

Template rodável de deploy, rollback e restore para ambiente bagunçado de cliente —
não só demo. Complementa os cases Genoma e syphrax, hoje só texto no `engineering-cases`.

## Problema
Deploy de IA no cliente precisa sobreviver a dado bagunçado, rollback e restore de backup.
Sem template, cada deploy é artesanal.

## O que inclui
- Docker Compose: app + Postgres 17 com RLS multi-loja + pg-boss para jobs
- Migrations versionadas
- `scripts/rollback.sh` — rollback automático
- `scripts/restore-test.sh` — teste de restauração de backup
- Testes de restore + RLS por loja

## Stack
Next.js, Postgres 17, Docker.

## Como rodar
```bash
docker compose up
./scripts/rollback.sh
./scripts/restore-test.sh
```

## Milestone 1
- [ ] `docker compose up` sobe tudo
- [ ] Migration aplica e rollback desfaz
- [ ] Teste de restore de backup passa
