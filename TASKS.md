# Tasks — maison-villetta-api

Detalhes de cada item em [docs/01-api-reservas-python-postgresql.md](docs/01-api-reservas-python-postgresql.md). Um PR por vez; só avance quando todas as verificações do PR atual estiverem marcadas.

## PR0. Ambiente (Windows)

- [x] Instalar `uv` (0.14.0)
- [x] Instalar Python 3.13 via `uv python install 3.13` (fixado em `.python-version`)
- [x] Instalar Node.js LTS (v26.15.1)
- [x] Criar `.env.exemplo`
- [X] Instalar WSL2 em PowerShell como administrador: `wsl --install --no-distribution` e reiniciar o PC
- [X] Instalar Docker Desktop: `winget install -e --id Docker.DockerDesktop`, abrir e aceitar os termos
- [X] Confirmar `docker --version` e `docker compose version`
- [X] Testar `docker run --rm postgres:18-alpine postgres --version`
- [X] Copiar `.env.exemplo` para `.env` e preencher senha e `ADMIN_TOKEN`
- [X] Clonar o repositório do site `maison-villetta` ao lado deste (necessário a partir do PR2)
- [X] Criar o repositório remoto no GitHub e fazer push da `main`

## PR1. Esqueleto Docker, esquema PostgreSQL com GiST e CI

- [X] Criar branch `pr1-esqueleto`
- [X] `pyproject.toml` com FastAPI, uvicorn, psycopg (pool), pytest (`uv init` / `uv add`)
- [X] `Dockerfile` baseado em `python:3.13-slim`
- [X] `docker-compose.yml` com serviços `db` (`postgres:18-alpine`, healthcheck) e `api`
- [ ] `sql/001_esquema.sql` idempotente (extensão `btree_gist`, enums, `ocupacoes`, `fontes_calendario`)
- [ ] `src/reservas/config.py` lendo variáveis de ambiente
- [ ] `src/reservas/db.py` com pool de conexões e aplicação do esquema na inicialização
- [ ] `src/reservas/main.py` com `GET /healthz` (`SELECT 1`, `"banco": "ok"`, 503 se o banco cair)
- [ ] Teste: estadias adjacentes no mesmo chalé entram sem conflito
- [ ] Teste: mesma estadia em chalés distintos entra sem conflito
- [ ] Teste: canceladas e expiradas não bloqueiam novas inserções
- [ ] Teste: 50 conexões simultâneas em `maison` → 1 sucesso e 49 `SQLSTATE 23P01`
- [ ] Teste: controle negativo trocando metade das conexões para `villetta`
- [ ] `.github/workflows/ci.yml` rodando pytest contra serviço PostgreSQL real
- [ ] Ao vivo: `docker compose up -d --build`, `curl -fsS http://127.0.0.1:8000/healthz` → 200
- [ ] Ao vivo: parar `db` e confirmar `/healthz` → 503
- [ ] Desempenho: 200 chamadas sequenciais + 50 concorrentes em `/healthz`, p95 < 15 ms, zero esgotamento do pool
- [ ] Registrar linha de base no repositório
- [ ] Abrir PR, CI verde, merge

## PR2. Motor puro de datas e preços com paridade Node × Python

- [ ] Criar branch `pr2-precos`
- [ ] `scripts/exportar_precos.mjs` exportando `precos` de `src/conteudo.ts`
- [ ] Gerar `dados/precos.json`
- [ ] `src/reservas/dominio/datas.py` (sem FastAPI nem banco)
- [ ] `src/reservas/dominio/precos.py`: validação da tabela (regras de `validarTabela`)
- [ ] `precos.py`: `minimo_de_noites`
- [ ] `precos.py`: `calcular_estadia` com `Decimal` + `ROUND_HALF_UP` e `isoweekday() in (5, 6)`
- [ ] `precos.py`: execução via `python -m reservas.dominio.precos <chale> <entrada> <saida>`
- [ ] Teste de paridade: subprocesso `node` com `src/scripts/precos.ts` original, ≥ 500 combinações
- [ ] Cobrir dias úteis, sexta/sábado, Natal, Réveillon, Carnaval, inverno, após última temporada, centavos `0.125`
- [ ] Controle negativo com `round()` nativo detectando 1 centavo de diferença
- [ ] Ao vivo: `maison 2026-12-29 2027-01-03` igual ao site, mínimo de 3 noites
- [ ] Desempenho: 10.000 cotações em < 250 ms
- [ ] Abrir PR, CI verde, merge

## PR3. Analisador iCal, sincronização idempotente e feed `.ics`

- [ ] Criar branch `pr3-ical`
- [ ] Fixtures: `airbnb_reservas_e_bloqueios.ics`, `google_diretas.ics`, `linhas_dobradas_fuso.ics`
- [ ] `src/reservas/dominio/ical.py`: desdobramento de linhas (espaço/tab)
- [ ] `ical.py`: `DTSTART`/`DTEND` com `VALUE=DATE`, `TZID` e sufixo `Z` → `America/Sao_Paulo`
- [ ] `ical.py`: ignorar `STATUS:CANCELLED`
- [ ] `ical.py`: regra Airbnb de 27/11/2026 (bloqueios manuais livres, resto ocupado)
- [ ] `ical.py`: descartar `SUMMARY`, `DESCRIPTION`, `ATTENDEE`, `ORGANIZER` na entrada
- [ ] `ical.py`: gerador `.ics` de saída (CRLF, `PRODID`, `UID`, `SUMMARY:Reserva direta`)
- [ ] `src/reservas/sincronizacao.py`: download + validação `BEGIN:VCALENDAR`
- [ ] `sincronizacao.py`: upsert `ON CONFLICT` e cancelamento de UIDs futuros ausentes, numa transação
- [ ] `sincronizacao.py`: em falha, gravar só `ultima_tentativa` e `ultimo_erro`
- [ ] Testes em `tests/test_ical.py`
- [ ] Testes em `tests/test_sincronizacao.py` (idempotência, HTTP 500, corpo truncado, reimportação)
- [ ] Ao vivo: servidor HTTP local com as fixtures, sincronizar e inspecionar `ocupacoes` e o `.ics` gerado
- [ ] Desempenho: 3 calendários × 200 eventos, análise + gravação < 300 ms
- [ ] Abrir PR, CI verde, merge

## PR4. Rotas REST

- [ ] Criar branch `pr4-api`
- [ ] `src/reservas/api/esquemas.py` (modelos de entrada e saída)
- [ ] `src/reservas/repositorio.py` (consultas, expiração idempotente, 23P01 → conflito)
- [ ] Cabeçalhos `nosniff`, `noindex` e `charset=utf-8` em todas as respostas
- [ ] `GET /api/v1/disponibilidade` (mescla de noites, horizonte 366 dias, 400/503)
- [ ] `GET /api/v1/cotacao` (validações 422 com mensagens de `situacaoAtual()`)
- [ ] `POST /api/v1/pedidos` (código `MV-XXXX`, expira em 30 min, `whatsappBaseUrl`, 409)
- [ ] `src/reservas/limites.py`: limite por IP (10 / 15 min → 429)
- [ ] `POST /api/v1/admin/pedidos/{codigo}/confirmar` com `hmac.compare_digest`, idempotente
- [ ] `POST /api/v1/admin/pedidos/{codigo}/cancelar`
- [ ] `GET /calendarios/{chale}/{token}.ics` (404 se token inválido)
- [ ] Varredura periódica de expiração a cada minuto
- [ ] `/healthz` com idade da última sincronização por chalé
- [ ] `tests/test_api.py` cobrindo 200, 201, 400, 401, 404, 409, 422, 429, 503
- [ ] Teste: pedido expirado libera a data
- [ ] Teste: `aguardando_sinal` bloqueia o site mas não aparece no `.ics`
- [ ] `tests/test_carga_simultanea.py`: 50 POST simultâneos → 1 × 201 e 49 × 409
- [ ] Ao vivo: roteiro `curl` completo (disponibilidade → cotação → pedido → confirmação → `.ics`)
- [ ] Desempenho: 30 concorrentes por 10 s, p95 disponibilidade < 25 ms e cotação < 40 ms, zero 5xx
- [ ] Abrir PR, CI verde, merge

## PR5. Nuvem com HTTPS e comparação em sombra

- [ ] Criar branch `pr5-nuvem`
- [ ] Criar conta AWS Free Tier e instância em `sa-east-1`
- [ ] `infra/compose.prod.yml`
- [ ] `infra/Caddyfile` com TLS automático para `api.maisonvilleta.com.br`
- [ ] Registro DNS de `api.maisonvilleta.com.br` apontando para a instância
- [ ] Configurar links `.ics` reais e tokens em variáveis de ambiente no servidor
- [ ] `scripts/comparar_sombra.py`
- [ ] Teste local do comparador: JSONs iguais → código 0, adulterado → código 1 com a diferença
- [ ] Ao vivo: comparar com `disponibilidade.php` nos três chalés, igualdade exata
- [ ] Ao vivo: TLS válido em `/healthz`
- [ ] Desempenho: 30 requisições HTTPS, p95 < 150 ms reutilizada e < 450 ms fria
- [ ] README: arquitetura, métricas medidas, uso de IA
- [ ] Rodar a sombra por 48 h sem divergências
- [ ] Abrir PR, merge

## PR6. Virada da `/reservar/` (repositório `maison-villetta`, revisão humana)

- [ ] Obter aprovação explícita sua e da proprietária
- [ ] `src/scripts/reserva.ts` apontando para a nova API, com degradação para WhatsApp
- [ ] Registrar código de pré-reserva antes de abrir o `wa.me` (opcional)
- [ ] Atualizar `src/pages/privacidade.astro`
- [ ] Ajustar `public/.htaccess`
- [ ] Remover `public/disponibilidade.php` e `calendarios.exemplo.php`
- [ ] Atualizar `README.md` do site
- [ ] `npx astro check` e `npm run build` sem erros, sem `dist/disponibilidade.php`
- [ ] Ao vivo: `npx astro preview`, três chalés, simular falha da API, `404` em `/disponibilidade.php`
- [ ] Importar o feed `.ics` de reservas diretas no Airbnb dos três chalés
- [ ] Lighthouse 100 nas quatro categorias em `/` e `/reservar/`
- [ ] Publicar na Hostinger
- [ ] Registrar as quatro métricas no README e no currículo; gravar vídeo de 2 min
