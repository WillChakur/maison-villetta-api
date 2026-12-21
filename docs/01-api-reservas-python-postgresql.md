# Projeto 1. API de reservas e disponibilidade em Python e PostgreSQL

## Visão geral

Este projeto substitui o script `public/disponibilidade.php` do site publicado da Maison & Villetta, em `https://maisonvilleta.com.br`, por uma API REST em Python com FastAPI e PostgreSQL executada em contêineres Docker e publicada na nuvem. A página `/reservar/` hoje consulta apenas os períodos ocupados via PHP na Hostinger, calcula o valor no navegador a partir de `src/conteudo.ts` e monta a mensagem para o WhatsApp sem registrar nada no servidor. Com a nova API, o servidor passa a sincronizar as agendas iCal do Airbnb e do Google, exportar um calendário iCal próprio de reservas diretas confirmadas para o Airbnb importar, calcular cotações com paridade exata em relação ao TypeScript do site, registrar pré-reservas temporárias sem dados pessoais de hóspedes e impedir reservas sobrepostas diretamente no banco por meio de uma restrição `EXCLUDE USING GIST` no PostgreSQL.

### Por que este projeto entra no currículo de 2027

Os projetos atuais do currículo já comprovam C, sistemas de tempo real, verificação exaustiva, VHDL e front-end estático com Astro e TypeScript. Este projeto preenche a principal lacuna identificada na pesquisa para vagas de desenvolvimento de software no Brasil, unindo Python orientado a objetos no back-end, SQL relacional com PostgreSQL, API REST, Docker, testes automatizados no GitHub Actions, publicação em nuvem e uso real por um cliente da Nuvi.

- **Demanda medida no Brasil.** Nos dados da Gupy divulgados pelo IT Forum em setembro de 2026, SQL aparece em mais de 14% das vagas de entrada em TI, Python em quase 8% e computação em nuvem perto de 7% [D76].
- **Requisitos de edital real.** O edital do programa de estágio Tech.AI da Ada com a Blip, de novembro de 2026, exige programação orientada a objetos com preferência por Python, noções de SQL, Git, GitHub e APIs REST, além de listar projetos de automação e infraestrutura como diferencial [D77, D78].
- **Ferramentas mais usadas no início de carreira.** Na pesquisa global do Stack Overflow de 2026, cuja amostra é autosselecionada pelos canais da plataforma [D03], entre profissionais com 1 a 5 anos de experiência, Python teve 66,6% de uso [D08], PostgreSQL liderou os bancos de dados com 60,4% [D15], Docker alcançou 60,0% e a AWS liderou as nuvens com 34,9% [D18].
- **Experiência profissional na Nuvi.** Como a API atende os três chalés reais da Maison & Villetta, a entrega entra no currículo dentro da experiência da Nuvi, além da seção de projetos. A própria Gupy orienta candidatos a registrar trabalhos autônomos e iniciativas próprias como experiência [B99].
- **Calendário de candidaturas.** Os grandes programas corporativos com início em janeiro e fevereiro de 2027 já encerraram inscrições entre agosto e novembro de 2026, mas o CIEE aponta volume alto de vagas avulsas entre novembro e fevereiro [A46]. Não espere este projeto terminar para enviar currículos. Construa a API ao longo de janeiro de 2027 mantendo `public/disponibilidade.php` ativo em produção até todos os testes passarem, e substitua o gerador de ondas em FPGA no currículo assim que a API entrar no ar.

### Ordem dos PRs e grafo de dependências

Cada PR entrega uma unidade verificável de ponta a ponta e mantém o site publicado funcionando sem interrupção. Os PRs 1 a 5 vivem no repositório da API e não alteram o tráfego de produção de `maisonvilleta.com.br`. Apenas o PR 6 altera o site publicado e aguarda revisão humana antes da virada.

```mermaid
flowchart TD
	T[" Base do repositório "] --> PR1[" PR1. Esqueleto Docker, PostgreSQL, esquema GiST e CI "]
	T --> PR2[" PR2. Motor puro de datas e preços com paridade Node e Python "]
	PR1 --> PR3[" PR3. Sincronizador iCal idempotente e feed .ics de saída "]
	PR1 --> PR4[" PR4. API REST de disponibilidade, cotação, pré-reserva e confirmação "]
	PR2 --> PR4
	PR3 --> PR4
	PR4 --> PR5[" PR5. Publicação em nuvem com HTTPS e comparação em sombra "]
	PR5 --> PR6[" PR6. Virada da página /reservar/, ajuste LGPD e remoção do PHP [revisão humana] "]
```

| ID | Depende de | Parte da base | Pode tocar em | Revisão humana antes do merge |
| --- | --- | --- | --- | --- |
| `PR1` | nenhum | sim | `docker-compose.yml`, `Dockerfile`, `pyproject.toml`, `sql/001_esquema.sql`, `src/reservas/db.py`, `src/reservas/main.py`, `tests/test_esquema_concorrencia.py`, `.github/workflows/ci.yml` | não |
| `PR2` | nenhum | sim | `dados/precos.json`, `scripts/exportar_precos.mjs`, `src/reservas/dominio/datas.py`, `src/reservas/dominio/precos.py`, `tests/test_paridade_precos.py` | não |
| `PR3` | `PR1` | não | `src/reservas/dominio/ical.py`, `src/reservas/sincronizacao.py`, `tests/fixtures/*.ics`, `tests/test_ical.py`, `tests/test_sincronizacao.py` | não |
| `PR4` | `PR1`, `PR2`, `PR3` | não | `src/reservas/api/rotas.py`, `src/reservas/api/esquemas.py`, `src/reservas/repositorio.py`, `tests/test_api.py`, `tests/test_carga_simultanea.py` | não |
| `PR5` | `PR4` | não | `infra/Caddyfile`, `infra/compose.prod.yml`, `scripts/comparar_sombra.py`, `README.md` | não |
| `PR6` | `PR5` | não | no repositório `maison-villetta`: `src/scripts/reserva.ts`, `src/pages/privacidade.astro`, `public/.htaccess`, remoção de `public/disponibilidade.php`, `README.md` | sim |

### Métricas para registrar no currículo e no README

Gergely Orosz recomenda que projetos citados no currículo tenham um README claro sobre o problema resolvido e tragam números medidos de carga e operação [C62, C63]. Quincy Larson recomenda gravar um vídeo curto de 2 minutos mostrando o sistema em funcionamento [C64]. Ao concluir o `PR5` e o `PR6`, registre no README quatro números reais medidos por script:

1. **Concorrência sob disputa real.** Resultado do teste com 50 requisições `POST /api/v1/pedidos` simultâneas disputando a mesma noite do mesmo chalé, exigindo exatamente 1 resposta `201 Created`, 49 respostas `409 Conflict` pela restrição GiST `SQLSTATE 23P01` e 1 linha ativa gravada no PostgreSQL.
2. **Latência p50 e p95 das rotas de leitura.** Tempo de resposta medido de `GET /api/v1/disponibilidade` e `GET /api/v1/cotacao` em contêiner local e no endereço HTTPS em nuvem, comparado à linha de base medida em 16/12/2026 no `disponibilidade.php` da Hostinger, que variou entre 46,6 ms e 53,8 ms com cache aquecido e entre 391,1 ms e 411,4 ms em conexão fria.
3. **Tempo de sincronização iCal.** Duração da leitura, filtragem e gravação transacional dos três calendários dos chalés e tempo de geração do feed `.ics` exportado para o Airbnb.
4. **Cobertura comportamental no CI.** Total de testes automatizados executados contra uma instância real do PostgreSQL no GitHub Actions, incluindo os casos de paridade cruzada Node.js contra Python.

## Especificação

### Fronteiras de domínio, privacidade e regras do negócio

A especificação preserva integralmente as decisões jurídicas e operacionais já validadas no projeto `maison-villetta`:

- **Três chalés fixos e capacidade máxima.** Os identificadores válidos são `maison`, `villetta` e `piemont`, cada um com limite de 2 hóspedes conforme `Chale.hospedes` em `src/conteudo.ts`.
- **Semântica de noites e intervalo semiaberto.** Cada data ISO `AAAA-MM-DD` representa a noite que começa nela, com entrada a partir das 14h e saída até as 10h. Uma estadia com entrada em `2026-12-16` e saída em `2026-12-19` ocupa as noites de 16, 17 e 18 e deixa o dia 19 livre para a entrada do próximo hóspede. No PostgreSQL, o tipo discreto `daterange('2026-12-16', '2026-12-19', '[)')` usa exatamente essa forma canônica semiaberta, de modo que `[2026-12-16, 2026-12-19)` e `[2026-12-19, 2026-12-21)` não se sobrepõem no operador `&&`.
- **Regra dos bloqueios do Airbnb de 27/11/2026.** Assim como faz `public/disponibilidade.php` nas linhas 159 a 169, quando o arquivo `.ics` vem do Airbnb, identificado por `PRODID` contendo `airbnb` sem distinção de maiúsculas, eventos com `STATUS:CANCELLED` são ignorados e bloqueios manuais cujo `SUMMARY` contenha `not available`, `indisponível`, `indisponivel` ou `bloquead` ficam livres para reserva direta. Qualquer outro `SUMMARY` no calendário do Airbnb conta como reserva ocupada, falhando para o lado seguro caso o Airbnb mude o texto. Nas agendas de reservas diretas do Google, todo evento não cancelado conta como reserva.
- **Proteção de dados pessoais e LGPD.** Os calendários exportados pelo Airbnb trazem no campo `DESCRIPTION` o link da reserva e os últimos dígitos do telefone do hóspede, e agendas do Google podem conter nomes no `SUMMARY`. O analisador iCal descarta `SUMMARY`, `DESCRIPTION`, `ATTENDEE` e `ORGANIZER` na fronteira de entrada antes de tocar no banco. Da mesma forma, `POST /api/v1/pedidos` não recebe nome, telefone, CPF nem e-mail do visitante. O campo opcional `#nome` da página `/reservar/` continua exclusivo do navegador para montar o texto do link `wa.me`. Ainda assim, como a página `src/pages/privacidade.astro` hoje afirma que nada da escolha de datas sai do navegador, o `PR6` atualiza essa seção antes da virada para informar que chalé, datas, quantidade de pessoas e valor cotado são enviados à API apenas para segurar temporariamente o período enquanto o hóspede abre o WhatsApp.
- **Regras comerciais e Código de Defesa do Consumidor.** Conforme `src/conteudo.ts`, o preço publicado vale como oferta vinculante pelo artigo 30 do CDC e deve exibir diárias agrupadas, taxa de limpeza separada, total e sinal de 50% conforme o Decreto 7.962/2013. A API nunca compara preços com o Airbnb nem oferece desconto por fora da plataforma, respeitando o artigo 2799 das políticas do Airbnb.

### Modelo de dados no PostgreSQL

Use PostgreSQL 18 ou 19, versões suportadas na documentação oficial atual, com a extensão nativa `btree_gist`. Essa extensão habilita classes de operadores GiST com igualdade para tipos escalares e `enum`, permitindo combinar `chale WITH =` e `estadia WITH &&` na mesma restrição de exclusão.

Uma armadilha importante do PostgreSQL precisa ficar resolvida na estrutura da tabela. Predicados `WHERE (...)` em índices e restrições `EXCLUDE` exigem funções `IMMUTABLE`, portanto o PostgreSQL rejeita `WHERE (expira_em > now())` porque `now()` é `STABLE`. Em vez disso, modele o ciclo de vida na coluna `estado` e execute uma reconciliação idempotente que muda `aguardando_sinal` vencido para `expirada` antes de novas escritas, nas leituras de disponibilidade e em varredura periódica a cada minuto.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TYPE chale_id AS ENUM ('maison', 'villetta', 'piemont');

CREATE TYPE origem_ocupacao AS ENUM ('airbnb', 'google', 'direta');

CREATE TYPE estado_ocupacao AS ENUM (
	'aguardando_sinal',
	'confirmada',
	'cancelada',
	'expirada'
);

CREATE TABLE ocupacoes (
	id bigserial PRIMARY KEY,
	chale chale_id NOT NULL,
	origem origem_ocupacao NOT NULL,
	estado estado_ocupacao NOT NULL,
	estadia daterange NOT NULL,
	uid_externo text,
	codigo_pedido text UNIQUE,
	pessoas smallint,
	total_centavos integer,
	sinal_centavos integer,
	criado_em timestamptz NOT NULL DEFAULT now(),
	atualizado_em timestamptz NOT NULL DEFAULT now(),
	expira_em timestamptz,
	CONSTRAINT estadia_valida CHECK (
		NOT isempty(estadia)
		AND lower_inc(estadia)
		AND NOT upper_inc(estadia)
		AND lower_inf(estadia) IS FALSE
		AND upper_inf(estadia) IS FALSE
	),
	CONSTRAINT origem_consistente CHECK (
		(origem IN ('airbnb', 'google') AND uid_externo IS NOT NULL AND codigo_pedido IS NULL AND estado IN ('confirmada', 'cancelada'))
		OR (origem = 'direta' AND uid_externo IS NULL AND codigo_pedido IS NOT NULL AND pessoas BETWEEN 1 AND 2 AND total_centavos > 0)
	),
	CONSTRAINT expiracao_consistente CHECK (
		(estado = 'aguardando_sinal' AND expira_em IS NOT NULL)
		OR (estado <> 'aguardando_sinal' AND expira_em IS NULL)
	),
	CONSTRAINT externo_unico UNIQUE (chale, origem, uid_externo),
	CONSTRAINT sem_sobreposicao_ativa EXCLUDE USING GIST (
		chale WITH =,
		estadia WITH &&
	) WHERE (estado IN ('aguardando_sinal', 'confirmada'))
);

CREATE TABLE fontes_calendario (
	chale chale_id NOT NULL,
	origem origem_ocupacao NOT NULL,
	ultima_sincronizacao_ok timestamptz,
	ultima_tentativa timestamptz,
	ultimo_erro text,
	PRIMARY KEY (chale, origem)
);
```

Regras de transição de `ocupacoes`:

1. **Importação externa.** Eventos lidos do Airbnb ou do Google entram com `estado = 'confirmada'` e `expira_em = NULL` via `INSERT ... ON CONFLICT (chale, origem, uid_externo) DO UPDATE`. Eventos futuros daquela dupla `(chale, origem)` que sumiram do `.ics` baixado passam a `estado = 'cancelada'` na mesma transação. Se o download ou a validação `BEGIN:VCALENDAR` falhar, a transação daquela fonte não apaga as reservas já salvas e grava apenas `ultima_tentativa` e `ultimo_erro` em `fontes_calendario`.
2. **Pré-reserva direta.** `POST /api/v1/pedidos` executa na mesma transação a expiração de pré-reservas vencidas daquele chalé com `UPDATE ocupacoes SET estado = 'expirada', expira_em = NULL, atualizado_em = now() WHERE chale = $1 AND estado = 'aguardando_sinal' AND expira_em <= now()` e em seguida tenta o `INSERT` com `estado = 'aguardando_sinal'` e `expira_em = now() + interval '30 minutes'`. Se outra transação concorrente já ocupou qualquer noite do intervalo, o PostgreSQL aborta com `SQLSTATE 23P01`, capturado na camada de repositório e convertido em `409 Conflict`.
3. **Confirmação ou cancelamento pela anfitriã.** Quando o hóspede envia o comprovante do sinal de 50% pelo WhatsApp, a rota autenticada `POST /api/v1/admin/pedidos/{codigo}/confirmar` muda `estado` para `'confirmada'` e limpa `expira_em`. Se o pedido já estava confirmado, devolve `200 OK` sem efeito colateral. Apenas linhas com `origem = 'direta'` e `estado = 'confirmada'` entram no arquivo `.ics` exportado para o Airbnb, evitando que cliques não pagos no site sujem o calendário do anúncio no Airbnb.

### Paridade matemática do motor de preços

O arquivo `src/scripts/precos.ts` do site usa `Math.round(valor * 100) / 100` em JavaScript e verifica fins de semana com `[5, 6].includes(deIso(noite).getUTCDay())`. Duas diferenças entre Python e JavaScript foram medidas em protótipo e devem ser tratadas explicitamente em `src/reservas/dominio/precos.py`:

- **Arredondamento de centavos.** O `round()` padrão do Python usa arredondamento para o par mais próximo, onde `round(0.125, 2)` produz `0.12`, enquanto `Math.round(0.125 * 100) / 100` em JavaScript arredonda metade para cima e produz `0.13`. Como `validarTabela` garante valores positivos para diárias, limpeza e sinal, use `decimal.Decimal` com `ROUND_HALF_UP` em duas casas decimais para reproduzir o valor exato do navegador.
- **Dia da semana.** Em Python, `date.weekday()` numera sexta e sábado como `4` e `5`, enquanto `date.isoweekday()` numera sexta e sábado como `5` e `6`, coincidindo com `getUTCDay()` para sexta e sábado. Use `noite.isoweekday() in (5, 6)`.
- **Fonte única da tabela.** Exporte o objeto `precos` de `src/conteudo.ts` para um arquivo `dados/precos.json` validado pelas mesmas regras de `validarTabela`, evitando manter duas tabelas editadas à mão.

### Contratos HTTP da API

Todas as respostas JSON usam `Content-Type: application/json; charset=utf-8` e cabeçalhos `X-Content-Type-Options: nosniff` e `X-Robots-Tag: noindex`.

1. `GET /api/v1/disponibilidade?chale={id}`
	- Mantém compatibilidade direta com `lerAgenda` em `src/scripts/reserva.ts`.
	- Junta todas as noites com `estado IN ('aguardando_sinal', 'confirmada')` no horizonte `[hoje, hoje + 366 dias)` no fuso `America/Sao_Paulo` e mescla noites adjacentes em pares `[primeira_noite, dia_saida]`.
	- Resposta `200 OK` quando há fontes configuradas e sincronizadas:
		```json
		{
			"chale": "maison",
			"agenda": true,
			"atualizadoEm": "2027-01-10T14:20:00-03:00",
			"ocupado": [["2027-01-15", "2027-01-18"]]
		}
		```
	- Resposta `200 OK` com `{"chale": "maison", "agenda": false}` quando o chalé não possui fonte externa configurada nem reservas diretas, ou `503 Service Unavailable` se nenhuma sincronização inicial bem-sucedida ocorreu ainda e a fonte externa está inacessível.
	- Resposta `400 Bad Request` com `{"erro": true, "mensagem": "Chalé desconhecido."}` para chalé fora dos três valores válidos.

2. `GET /api/v1/cotacao?chale={id}&entrada={AAAA-MM-DD}&saida={AAAA-MM-DD}`
	- Valida formato ISO, janela `[hoje, hoje + 366 dias]` para saída, `saida > entrada` e estadia mínima da data de entrada conforme `minimoDeNoites`.
	- Consulta se alguma noite do intervalo `[entrada, saida)` está ocupada.
	- Resposta `200 OK`:
		```json
		{
			"chale": "maison",
			"entrada": "2027-01-15",
			"saida": "2027-01-18",
			"noites": 3,
			"minimoNoites": 1,
			"disponivel": true,
			"primeiraNoiteOcupada": null,
			"linhas": [
				{"rotulo": "sexta e sábado", "noites": 2, "diaria": 430, "subtotal": 860},
				{"rotulo": "domingo a quinta", "noites": 1, "diaria": 340, "subtotal": 340}
			],
			"limpeza": 0,
			"total": 1200,
			"sinal": 600
		}
		```
	- Resposta `422 Unprocessable Entity` para datas invertidas, fora da janela ou abaixo da estadia mínima, devolvendo o código do erro e a mensagem em português equivalente a `situacaoAtual()` de `src/scripts/reserva.ts`.

3. `POST /api/v1/pedidos`
	- Limitado por IP na borda, por exemplo 10 tentativas por 15 minutos, para impedir bloqueio malicioso de datas.
	- Corpo de entrada sem dados pessoais:
		```json
		{
			"chale": "maison",
			"entrada": "2027-01-15",
			"saida": "2027-01-18",
			"pessoas": 2
		}
		```
	- Resposta `201 Created` devolvendo `codigo` no formato `MV-XXXX`, `expiraEm` em ISO 8601, `cotacao` completa e `whatsappBaseUrl` apontando para `https://wa.me/5511998304541` com o resumo do pedido e o código incluídos.
	- Resposta `409 Conflict` quando `sem_sobreposicao_ativa` dispara `SQLSTATE 23P01`, informando que uma ou mais noites acabaram de ficar indisponíveis.

4. `POST /api/v1/admin/pedidos/{codigo}/confirmar` e `POST /api/v1/admin/pedidos/{codigo}/cancelar`
	- Exigem cabeçalho `Authorization: Bearer <ADMIN_TOKEN>` validado em tempo constante com `hmac.compare_digest`.
	- As operações são idempotentes. Confirmar um pedido já confirmado devolve `200 OK` com o estado atual. Confirmar um pedido expirado tenta reativá-lo como `'confirmada'` dentro da mesma restrição GiST e devolve `409 Conflict` caso outra reserva tenha ocupado a janela nesse intervalo.

5. `GET /calendarios/{chale}/{token}.ics`
	- Valida o token secreto daquele chalé com `hmac.compare_digest` e responde `404 Not Found` se inválido.
	- Devolve `text/calendar; charset=utf-8` em conformidade com a RFC 5545, com linhas terminadas em `\r\n`, `PRODID:-//Nuvi//Maison Villetta Reservas Diretas//PT`, e um `VEVENT` por ocupação com `origem = 'direta'` e `estado = 'confirmada'`, trazendo `UID:{codigo_pedido}@maisonvilleta.com.br`, `DTSTART;VALUE=DATE:AAAAMMDD`, `DTEND;VALUE=DATE:AAAAMMDD` e `SUMMARY:Reserva direta`, sem dados pessoais.

6. `GET /healthz`
	- Executa `SELECT 1` no PostgreSQL e informa a idade da última sincronização bem-sucedida de cada chalé. Devolve `200 OK` quando o banco responde e as fontes ativas sincronizaram dentro do limite esperado, ou `503 Service Unavailable` caso contrário.

### Infraestrutura local, CI e nuvem

Neste Mac, a verificação de ambiente de 16/12/2026 mostrou `python3` na versão `3.9.6`, `node` na versão `v24.21.0` e ausência de `docker`, `psql` e `uv`. Instale o Docker Desktop ou OrbStack e o `uv` antes de iniciar o `PR1`, mantendo toda a execução da API e do PostgreSQL isolada em contêineres `python:3.13-slim` e `postgres:18-alpine` ou `postgres:19-alpine`.

Para a publicação em nuvem no `PR5`, a AWS oferece até US$ 200 em créditos por 6 meses para contas novas no plano gratuito atual, sendo US$ 100 imediatos e até US$ 100 adicionais ao explorar serviços, com encerramento automático sem cobrança surpresa no plano Free, conforme verificado em `https://aws.amazon.com/free/` em 16/12/2026. Além disso, a AWS aparece em 34,9% de uso entre desenvolvedores com 1 a 5 anos de experiência [D18]. Uma instância pequena na região de São Paulo `sa-east-1` rodando Docker Compose com Caddy para TLS automático em `api.maisonvilleta.com.br` mantém a latência baixa para visitantes no Brasil e exercita rede, DNS, HTTPS e variáveis de ambiente reais.

## Tarefas

Execute um PR por vez. Não avance para o próximo enquanto as caixas de teste unitário, verificação ao vivo e desempenho do PR atual não estiverem todas marcadas.

### PR1. Esqueleto Docker, esquema PostgreSQL com GiST e pipeline no GitHub Actions

- [ ] **Dependências.** Nenhuma, pois parte da base do novo repositório `maison-villetta-api`.
- [ ] **Arquivos.** `pyproject.toml`, `Dockerfile`, `docker-compose.yml`, `sql/001_esquema.sql`, `src/reservas/config.py`, `src/reservas/db.py`, `src/reservas/main.py`, `tests/test_esquema_concorrencia.py`, `.github/workflows/ci.yml`.
- [ ] **Mudança única.** Subir a aplicação FastAPI mínima conectada ao PostgreSQL real com `btree_gist`, aplicar `sql/001_esquema.sql` de forma idempotente na inicialização, expor `GET /healthz` e provar que a restrição `sem_sobreposicao_ativa` impede intervalos sobrepostos sob concorrência real.
- [ ] **Resultado observável.** `docker compose up -d --build` levanta os serviços `db` e `api` saudáveis, `GET /healthz` responde `200`, e o workflow do GitHub Actions roda os testes contra um serviço PostgreSQL real a cada push.
- [ ] **Verificação unitária e de integração.** `docker compose run --rm api pytest tests/test_esquema_concorrencia.py` comprova que duas estadias adjacentes `[2027-01-15, 2027-01-17)` e `[2027-01-17, 2027-01-19)` no mesmo chalé entram sem conflito, que estadias iguais em chalés distintos entram sem conflito, que estadias canceladas ou expiradas não bloqueiam novas inserções e que 50 conexões simultâneas tentando inserir `[2027-01-15, 2027-01-18)` em `maison` resultam em 1 sucesso e 49 erros `SQLSTATE 23P01`. Inclui controle negativo provando que o teste falha se o chalé da metade das conexões for trocado para `villetta`.
- [ ] **Verificação ao vivo.** Com `docker compose up -d`, executar `curl -fsS http://127.0.0.1:8000/healthz` e confirmar status HTTP `200` e `"banco": "ok"`, depois parar o contêiner `db` e confirmar que `GET /healthz` passa a devolver HTTP `503`.
- [ ] **Verificação de desempenho.** Medir 200 chamadas locais sequenciais e 50 concorrentes a `GET /healthz`. Registrar a linha de base inicial no repositório e aprovar apenas com p95 abaixo de `15 ms` localmente e zero erros de esgotamento do pool de conexões.

### PR2. Motor puro de datas e preços com paridade automática contra o TypeScript do site

- [ ] **Dependências.** Nenhuma, podendo ser desenvolvido a partir da base em paralelo ao `PR1`.
- [ ] **Arquivos.** `dados/precos.json`, `scripts/exportar_precos.mjs`, `src/reservas/dominio/datas.py`, `src/reservas/dominio/precos.py`, `tests/test_paridade_precos.py`.
- [ ] **Mudança única.** Implementar em funções puras Python, sem nenhuma importação de FastAPI ou banco de dados, a validação da tabela de preços, o cálculo de `minimo_de_noites` e o cálculo noite a noite de `calcular_estadia` usando `Decimal` com `ROUND_HALF_UP` e `isoweekday() in (5, 6)`, lendo o JSON exportado de `src/conteudo.ts`.
- [ ] **Resultado observável.** Qualquer combinação de chalé, entrada e saída válida produz exatamente o mesmo JSON de linhas, limpeza, total, sinal e estadia mínima que `src/scripts/precos.ts` produz no Node.js.
- [ ] **Verificação unitária e de integração.** `pytest tests/test_paridade_precos.py` executa um sub-processo `node` rodando o `src/scripts/precos.ts` original sobre pelo menos 500 combinações de datas cobrindo dias úteis, sextas e sábados, Natal, Réveillon cruzando para janeiro, Carnaval, Temporada de inverno, datas após a última temporada cadastrada e casos sintéticos com centavos fracionários como `0.125`. Passa apenas com `0` divergências, e um controle negativo com `round()` nativo do Python confirma que o verificador detecta a diferença de 1 centavo.
- [ ] **Verificação ao vivo.** Rodar `node scripts/exportar_precos.mjs "/Volumes/SSD Externo/Nuvi/Nuvi-Lab/clientes/maison-villetta/src/conteudo.ts" dados/precos.json` e em seguida `python3 -m reservas.dominio.precos maison 2026-12-29 2027-01-03`, confirmando saída idêntica ao cálculo do site para o Réveillon com mínimo de 3 noites.
- [ ] **Verificação de desempenho.** Calcular 10.000 cotações de estadias de 1 a 30 noites em memória. Registrar a linha de base no teste e reprovar se o tempo total passar de `250 ms` ou `0,025 ms` por cotação, garantindo que o cálculo puro jamais seja o gargalo da rota HTTP.

### PR3. Analisador iCal, sincronização transacional idempotente e feed `.ics` de saída

- [ ] **Dependências.** `PR1`.
- [ ] **Arquivos.** `src/reservas/dominio/ical.py`, `src/reservas/sincronizacao.py`, `tests/fixtures/airbnb_reservas_e_bloqueios.ics`, `tests/fixtures/google_diretas.ics`, `tests/fixtures/linhas_dobradas_fuso.ics`, `tests/test_ical.py`, `tests/test_sincronizacao.py`.
- [ ] **Mudança única.** Ler arquivos `.ics` com continuação de linhas RFC 5545 e fusos horários convertidos para `America/Sao_Paulo`, aplicar a regra de 27/11/2026 que ignora bloqueios manuais do Airbnb sem expor dados pessoais, reconciliar reservas externas no PostgreSQL de forma idempotente e gerar o texto `.ics` das reservas diretas confirmadas.
- [ ] **Resultado observável.** Rodar a sincronização duas vezes seguidas sobre os mesmos calendários deixa o banco exatamente no mesmo estado, cancelamentos no `.ics` liberam as noites correspondentes, falhas HTTP preservam o último estado válido e o `.ics` gerado contém apenas reservas diretas confirmadas sem nome nem telefone.
- [ ] **Verificação unitária e de integração.** `pytest tests/test_ical.py tests/test_sincronizacao.py` testa desdobramento de linhas iniciadas por espaço ou tabulação, `DTSTART` com `TZID` e sufixo `Z`, eventos `STATUS:CANCELLED`, bloqueios `Airbnb (Not available)` versus reservas reais do Airbnb, remoção total de `DESCRIPTION` com final de telefone, cancelamento de `UID` ausente na segunda rodada, preservação das reservas existentes quando o servidor remoto devolve HTTP `500` ou corpo truncado, e reimportação do `.ics` gerado pelo próprio analisador.
- [ ] **Verificação ao vivo.** Subir um servidor HTTP local servindo as fixtures `.ics`, disparar uma rodada real do sincronizador contra o PostgreSQL do Docker Compose e inspecionar `SELECT chale, origem, estado, estadia, codigo_pedido FROM ocupacoes` junto com a saída bruta do gerador `.ics`, confirmando CRLF `\r\n` e zero campos pessoais.
- [ ] **Verificação de desempenho.** Sincronizar três calendários com 200 eventos cada um contra o PostgreSQL em contêiner. Comparar com a linha de base medida no `public/disponibilidade.php` local e reprovar acima de `300 ms` para a fase de análise e gravação no banco, descontada a latência de rede simulada.

### PR4. Rotas REST de disponibilidade, cotação, pré-reserva concorrente e confirmação administrativa

- [ ] **Dependências.** `PR1`, `PR2`, `PR3`.
- [ ] **Arquivos.** `src/reservas/api/esquemas.py`, `src/reservas/api/rotas.py`, `src/reservas/repositorio.py`, `src/reservas/limites.py`, `tests/test_api.py`, `tests/test_carga_simultanea.py`.
- [ ] **Mudança única.** Expor `GET /api/v1/disponibilidade`, `GET /api/v1/cotacao`, `POST /api/v1/pedidos`, `POST /api/v1/admin/pedidos/{codigo}/confirmar`, `POST /api/v1/admin/pedidos/{codigo}/cancelar` e `GET /calendarios/{chale}/{token}.ics`, incluindo varredura idempotente de expiração de 30 minutos e limitação de taxa por IP.
- [ ] **Resultado observável.** O contrato completo de reserva direta funciona via HTTP, com formato compatível com a página `/reservar/`, geração de código `MV-XXXX`, bloqueio imediato contra corrida de requisições simultâneas e publicação automática no feed `.ics` após confirmação administrativa.
- [ ] **Verificação unitária e de integração.** `pytest tests/test_api.py tests/test_carga_simultanea.py` valida todos os códigos HTTP previstos, sendo `200`, `201`, `400`, `401`, `404`, `409`, `422`, `429` e `503`, confirma que um pedido expirado após 30 minutos libera a data para outro pedido, confirma que um pedido `aguardando_sinal` bloqueia novas pré-reservas no site mas ainda não aparece no `.ics` exportado ao Airbnb até virar `confirmada`, e executa o teste de 50 requisições `POST /api/v1/pedidos` simultâneas via `httpx.AsyncClient` e `asyncio.gather` para a mesma noite, exigindo 1 resposta `201` e 49 respostas `409`.
- [ ] **Verificação ao vivo.** Com `docker compose up -d`, executar um roteiro completo via `curl` que consulta disponibilidade livre, pede cotação, cria um pedido `POST /api/v1/pedidos`, verifica que a noite passou a constar em `ocupado` em `GET /api/v1/disponibilidade`, confirma o pedido com `Bearer` token e confere o `VEVENT` correspondente em `GET /calendarios/maison/{token}.ics`.
- [ ] **Verificação de desempenho.** Comparar contra a linha de base do `disponibilidade.php` medida em 16/12/2026, de `46,6 ms` a `53,8 ms` em cache quente e de `391,1 ms` a `411,4 ms` a frio. Em contêiner local sob 30 requisições concorrentes durante 10 segundos, `GET /api/v1/disponibilidade` deve manter p95 abaixo de `25 ms` e `GET /api/v1/cotacao` abaixo de `40 ms`, com zero respostas `5xx`.

### PR5. Publicação em nuvem com HTTPS, comparação em sombra contra produção e README com métricas

- [ ] **Dependências.** `PR4`.
- [ ] **Arquivos.** `infra/Caddyfile`, `infra/compose.prod.yml`, `scripts/comparar_sombra.py`, `README.md`.
- [ ] **Mudança única.** Publicar a API com PostgreSQL e TLS automático via Caddy em `sa-east-1` na AWS Free Tier, configurar os três links `.ics` privados reais dos chalés em variáveis de ambiente fora do Git, rodar `scripts/comparar_sombra.py` comparando as respostas da API nova com `https://maisonvilleta.com.br/disponibilidade.php` para os três chalés e documentar no `README.md` a arquitetura, os números medidos e onde houve ou não uso de IA.
- [ ] **Resultado observável.** `https://api.maisonvilleta.com.br/api/v1/disponibilidade?chale=maison` devolve exatamente os mesmos períodos ocupados do endpoint PHP em produção, sem afetar nenhum visitante atual do site.
- [ ] **Verificação unitária e de integração.** Testar `scripts/comparar_sombra.py` localmente com dois JSONs idênticos, que devem passar com código `0`, e com um JSON adulterado em uma única noite, que deve falhar com código `1` apontando a diferença exata.
- [ ] **Verificação ao vivo.** Executar `python3 scripts/comparar_sombra.py` contra `https://maisonvilleta.com.br/disponibilidade.php` e `https://api.maisonvilleta.com.br/api/v1/disponibilidade` nos chalés `maison`, `villetta` e `piemont`, exigindo igualdade exata da lista `ocupado` nos três chalés e certificado TLS válido em `GET /healthz`.
- [ ] **Verificação de desempenho.** Medir 30 requisições HTTPS a partir da máquina local no Brasil para `https://api.maisonvilleta.com.br/api/v1/disponibilidade?chale=maison`. Partindo da linha de base de produção medida em 16/12/2026 na Hostinger de `46,6 ms` a `411,4 ms`, aprovar apenas com p95 abaixo de `150 ms` em conexão reutilizada e abaixo de `450 ms` em conexão TLS fria, registrando também o limitador observado entre RTT de rede e consulta ao PostgreSQL.

### PR6. Virada da página `/reservar/`, atualização da política de privacidade e remoção do PHP legado

- [ ] **Portão de revisão humana obrigatório.** Este PR altera o site em produção `maisonvilleta.com.br` e o texto jurídico de `src/pages/privacidade.astro`. Aguardar aprovação explícita sua e da proprietária antes de publicar na Hostinger.
- [ ] **Dependências.** `PR5` com comparação em sombra aprovada por pelo menos 48 horas sem divergências.
- [ ] **Arquivos.** No repositório `maison-villetta`, editar `src/scripts/reserva.ts`, `src/pages/privacidade.astro`, `public/.htaccess` e `README.md`, além de remover `public/disponibilidade.php` e `calendarios.exemplo.php`.
- [ ] **Mudança única.** Apontar `src/scripts/reserva.ts` para `https://api.maisonvilleta.com.br/api/v1/disponibilidade` e opcionalmente registrar o código de pré-reserva antes de abrir o link `wa.me`, mantendo a degradação limpa para confirmação manual no WhatsApp caso a API falhe, atualizar `src/pages/privacidade.astro` para descrever os dados técnicos não pessoais enviados à API, importar o feed `.ics` de reservas diretas no painel do Airbnb dos três chalés e remover `public/disponibilidade.php`.
- [ ] **Resultado observável.** `https://maisonvilleta.com.br/reservar/` carrega a agenda pela nova API, monta a mensagem do WhatsApp sem perda de funcionalidade quando a rede falha, exibe a política de privacidade atualizada e deixa de depender de PHP na Hostinger.
- [ ] **Verificação unitária e de integração.** Rodar `npx astro check` e `npm run build` em `/Volumes/SSD Externo/Nuvi/Nuvi-Lab/clientes/maison-villetta` com zero erros de tipos ou de validação da tabela de preços, e confirmar que `dist/disponibilidade.php` não existe mais.
- [ ] **Verificação ao vivo.** Abrir a build com `npx astro preview` e depois o site publicado em celular e computador, testar a escolha de datas nos três chalés, simular falha da API bloqueando o domínio nas ferramentas do navegador para confirmar que o aviso `"A agenda não carregou agora. A anfitriã confirma a disponibilidade pelo WhatsApp."` e o botão do WhatsApp continuam funcionando, e verificar `404` em `/disponibilidade.php`.
- [ ] **Verificação de desempenho.** Rodar o Lighthouse sobre `https://maisonvilleta.com.br/` e `https://maisonvilleta.com.br/reservar/`. A linha de base atual do currículo é nota `100` nas quatro categorias do Lighthouse, e qualquer nota abaixo de `100` em Desempenho, Acessibilidade, Práticas recomendadas ou SEO reprova a publicação.

## Fontes verificadas

### Pesquisa de mercado no Brasil e editais nacionais

- `[A46]` CIEE, 11/12/2026, fonte primária brasileira: <https://portal.ciee.org.br/universo-ciee/vagas-estagio-ciee-abertura-42-mil-oportunidades-2027/>
- `[B99]` Gupy Blog do Emprego, 29/10/2026, documento da própria empresa: <https://www.gupy.io/blog-do-emprego/informacoes-no-curriculo>
- `[D76]` IT Forum com dados da Gupy sobre vagas de entrada no Brasil, 13/09/2026: <https://itforum.com.br/noticias/ia-programadores-juniores-mercado/>
- `[D77]` e `[D78]` Edital oficial do programa de estágio Tech.AI da Ada com a Blip, 04/11/2026: <https://estagio.blip.ai/__l5e/assets-v1/e5f41a42-ce68-4ea2-97dd-23c5970bc1de/edital-programa-estagio-tech-ai-2026.pdf>

### Pesquisas globais e referências internacionais

- `[C35]` Transcrição da entrevista de Sundar Pichai ao Lex Fridman Podcast #471, 05/06/2025, contexto dos EUA: <https://lexfridman.com/sundar-pichai-transcript/>
- `[C44]` NACE, artigo de Mary Gatta sobre o Job Outlook 2027, 18/11/2026, empregadores dos EUA: <https://naceweb.org/job-market/trends-and-predictions/employers-want-ai-skills-but-draw-lines-around-ai-use>
- `[C62]` e `[C63]` Gergely Orosz no Stack Overflow Blog, 25/11/2020: <https://stackoverflow.blog/2020/11/25/how-to-write-an-effective-developer-resume-advice-from-a-hiring-manager/>
- `[C64]` Quincy Larson no freeCodeCamp, 11/07/2024: <https://www.freecodecamp.org/news/learn-to-code-book/>
- `[D03]`, `[D08]`, `[D15]` e `[D18]` Stack Overflow Developer Survey 2026, amostra global autosselecionada, 06/10/2026: <https://survey.stackoverflow.co/2026/methodology.md>, <https://survey.stackoverflow.co/2026/technology/data/languages.md>, <https://survey.stackoverflow.co/2026/technology/data/databases.md> e <https://survey.stackoverflow.co/2026/technology/data/cloud-plat.md>

### Documentação técnica oficial consultada em 16/12/2026

- PostgreSQL Range Types e restrições de exclusão: <https://www.postgresql.org/docs/current/rangetypes.html#RANGETYPES-CONSTRAINT>
- PostgreSQL `CREATE TABLE` e predicado `WHERE` em `EXCLUDE`: <https://www.postgresql.org/docs/current/sql-createtable.html>
- PostgreSQL módulo `btree_gist` com suporte a tipos escalares e `enum`: <https://www.postgresql.org/docs/current/btree-gist.html>
- PostgreSQL política de versões suportadas, séries 18 e 19: <https://www.postgresql.org/support/versioning/>
- AWS Free Tier, créditos de até US$ 200 por 6 meses no plano Free: <https://aws.amazon.com/free/>
