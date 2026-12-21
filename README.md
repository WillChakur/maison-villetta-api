# maison-villetta-api

API REST em Python (FastAPI) e PostgreSQL que substitui o `disponibilidade.php` do site
da Maison & Villetta. Em desenvolvimento.

## Estrutura

```
.github/workflows/   CI (GitHub Actions)
dados/               precos.json exportado do site
docs/                especificação do projeto
infra/               Caddyfile e compose de produção
scripts/             exportar_precos.mjs, comparar_sombra.py
sql/                 esquema do PostgreSQL
src/reservas/        pacote da API (config, db, main, repositorio, sincronizacao, limites)
  api/               rotas e esquemas HTTP
  dominio/           regras puras: datas, preços, iCal
tests/               testes pytest
  fixtures/          calendários .ics de exemplo
TASKS.md             lista de tarefas
```

O código deste repositório é escrito à mão. Onde houver uso de IA, ele será registrado aqui.
