# Estabilização e Divulgação — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Deixar o quiz estável e observável na VPS Oracle para divulgação orgânica, com mini-analytics próprio (visitas + shares, sem serviço externo), infra endurecida (logs, persistência, healthcheck), monitoramento de uptime e o bônus ESEB pré-validado com os PDFs enquanto o `.sav` não chega.

**Architecture:** O servidor Node existente (`site/server/index.mjs`) ganha um módulo `eventos.mjs` que registra visitas e cliques de compartilhar no mesmo Redis do contador — nada de analytics externo, coerente com a promessa de privacidade do site. O `compose.yml` ganha rotação de logs, AOF no Redis e healthcheck no `quiz-app`. Uptime vem de um monitor externo gratuito (ação humana). O ESEB fica pronto para rodar no dia em que o `.sav` chegar.

**Tech Stack:** Node 22 (`http` nativo + `serve-handler` + cliente `redis`), Vitest, Docker Compose, Redis 7 (AOF), Astro 7 + React 19.

**Estado atual (verificado em 2026-07-14):** produção saudável — `https://voceestranho.anmaru.com/` responde 200 em ~0,2s, `/api/contador` retorna `{"count":5}`, `core.json` servindo. Migração VPS (plano 2026-07-13) 100% concluída.

## Global Constraints

- VPS Oracle: IP `147.15.78.16`, usuário SSH `ubuntu`, chave privada em
  `C:\Users\valdir\apps\anmaru\VPS Oracle\ssh-key-2026-07-08.key`.
- Produção canônica: `https://voceestranho.anmaru.com/` (registro A, Hostinger).
- Privacidade: nenhuma resposta do quiz sai do navegador. Analytics = só
  contadores anônimos no Redis próprio (`quiz:visitas`, `quiz:shares`,
  `quiz:conclusoes`). Sem cookies, sem fingerprint, sem serviço externo.
- Redis nunca exposto fora da rede interna `quiz_internal`.
- Caddyfile central (`~/vps-gateway`) NÃO é tocado neste plano — o host
  `voceestranho.anmaru.com` já está configurado.
- Commits: Conventional Commits em pt-BR, footer
  `Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>`.
- Deploy sempre via: `ssh` → `git pull` → `docker compose --env-file .env -f compose.yml up -d --build` em `~/voceestranho/infra/vps`.

## Notas de escopo (decisões, não tasks)

1. **"Atualizar dados via API" (ideia do usuário):** inviável para o núcleo.
   O quiz precisa da **distribuição conjunta** de 8 variáveis, que só existe
   nos microdados da PNADC (zip de ~180 MB). A API SIDRA do IBGE fornece
   apenas agregados (tabelas prontas, no máximo 2–3 cruzamentos) — não dá
   para reconstruir as combinações. O pipeline atual continua sendo o
   caminho; a atualização é **anual** (quando sair a PNADC 2026 visita 1,
   editar `pipeline/src/quizbr/config.py` e rodar `baixar` + `agregar`,
   como documentado em `pipeline/README.md`). Dados de 2025 estão frescos —
   nada a fazer agora.
2. **ESEB `.sav`:** continua bloqueado no CESOP/UNICAMP (acesso re-solicitado
   por e-mail em 2026-07-14). Os PDFs (questionário/codebook) permitem
   pré-validar os mapeamentos (Task 6), deixando o run a um comando de
   distância quando o arquivo chegar.
3. **Contadores públicos podem ser inflados** (qualquer um pode dar POST).
   Aceito para esta fase (divulgação a amigos/orgânico) — mesmo modelo já
   usado pelo `/api/contador` desde o lançamento. Rate-limiting fica para
   quando/se houver tráfego que o justifique (YAGNI).

---

### Task 1: Módulo de eventos (visitas + shares) — TDD

**Files:**
- Create: `site/server/eventos.mjs`
- Test: `site/server/eventos.test.mjs`

**Interfaces:**
- Consumes: mesmo contrato de cliente Redis já usado por
  `site/server/contador.mjs` — `null` ou objeto com métodos assíncronos
  `incr(chave)` e `mGet([chaves])` (forma do cliente oficial `redis`).
- Produces:
  - `export async function registrarEvento(clienteRedis, tipo)` — `tipo` é
    `"visita"` ou `"share"`; incrementa `quiz:visitas`/`quiz:shares`;
    retorna `{ ok: boolean }`; nunca lança.
  - `export async function lerEstatisticas(clienteRedis)` — retorna
    `{ visitas, shares, conclusoes }` (números; `0` para chave ausente;
    todos `null` se Redis indisponível); nunca lança.
  - Task 2 consome ambas em `site/server/index.mjs`.

- [ ] **Step 1: Escrever os testes (falhando)**

```js
// site/server/eventos.test.mjs
import { describe, it, expect, vi } from "vitest";
import { registrarEvento, lerEstatisticas } from "./eventos.mjs";

describe("registrarEvento", () => {
  it("sem cliente redis, retorna ok:false", async () => {
    expect(await registrarEvento(null, "visita")).toEqual({ ok: false });
  });

  it("tipo desconhecido retorna ok:false sem tocar no redis", async () => {
    const cliente = { incr: vi.fn() };
    expect(await registrarEvento(cliente, "qualquercoisa")).toEqual({ ok: false });
    expect(cliente.incr).not.toHaveBeenCalled();
  });

  it("visita incrementa quiz:visitas", async () => {
    const cliente = { incr: vi.fn().mockResolvedValue(1) };
    expect(await registrarEvento(cliente, "visita")).toEqual({ ok: true });
    expect(cliente.incr).toHaveBeenCalledWith("quiz:visitas");
  });

  it("share incrementa quiz:shares", async () => {
    const cliente = { incr: vi.fn().mockResolvedValue(3) };
    expect(await registrarEvento(cliente, "share")).toEqual({ ok: true });
    expect(cliente.incr).toHaveBeenCalledWith("quiz:shares");
  });

  it("erro no redis retorna ok:false (gracioso, nunca quebra)", async () => {
    const cliente = { incr: vi.fn().mockRejectedValue(new Error("timeout")) };
    expect(await registrarEvento(cliente, "visita")).toEqual({ ok: false });
  });
});

describe("lerEstatisticas", () => {
  it("sem cliente redis, retorna tudo null", async () => {
    expect(await lerEstatisticas(null)).toEqual({
      visitas: null, shares: null, conclusoes: null,
    });
  });

  it("chaves ausentes viram 0", async () => {
    const cliente = { mGet: vi.fn().mockResolvedValue([null, null, null]) };
    expect(await lerEstatisticas(cliente)).toEqual({
      visitas: 0, shares: 0, conclusoes: 0,
    });
    expect(cliente.mGet).toHaveBeenCalledWith([
      "quiz:visitas", "quiz:shares", "quiz:conclusoes",
    ]);
  });

  it("valores string do redis viram números", async () => {
    const cliente = { mGet: vi.fn().mockResolvedValue(["10", "2", "5"]) };
    expect(await lerEstatisticas(cliente)).toEqual({
      visitas: 10, shares: 2, conclusoes: 5,
    });
  });

  it("erro no redis retorna tudo null", async () => {
    const cliente = { mGet: vi.fn().mockRejectedValue(new Error("timeout")) };
    expect(await lerEstatisticas(cliente)).toEqual({
      visitas: null, shares: null, conclusoes: null,
    });
  });
});
```

- [ ] **Step 2: Rodar, verificar falha**

```bash
cd site
npx vitest run server/eventos.test.mjs
```
Expected: FAIL — `Cannot find module './eventos.mjs'` (ou similar).

- [ ] **Step 3: Implementar**

```js
// site/server/eventos.mjs
const CHAVES_EVENTO = { visita: "quiz:visitas", share: "quiz:shares" };
const CHAVES_ESTATISTICAS = ["quiz:visitas", "quiz:shares", "quiz:conclusoes"];

export async function registrarEvento(clienteRedis, tipo) {
  const chave = CHAVES_EVENTO[tipo];
  if (!clienteRedis || !chave) return { ok: false };
  try {
    await clienteRedis.incr(chave);
    return { ok: true };
  } catch {
    return { ok: false };
  }
}

export async function lerEstatisticas(clienteRedis) {
  if (!clienteRedis) return { visitas: null, shares: null, conclusoes: null };
  try {
    const [visitas, shares, conclusoes] =
      await clienteRedis.mGet(CHAVES_ESTATISTICAS);
    const numero = (v) => (v === null ? 0 : Number(v));
    return {
      visitas: numero(visitas),
      shares: numero(shares),
      conclusoes: numero(conclusoes),
    };
  } catch {
    return { visitas: null, shares: null, conclusoes: null };
  }
}
```

- [ ] **Step 4: Rodar, verificar sucesso**

```bash
npx vitest run server/eventos.test.mjs
```
Expected: 9 testes passando.

- [ ] **Step 5: Rodar a suíte inteira do site**

```bash
npx vitest run
```
Expected: todos passando — os 12 já existentes (7 de `src/lib` + 5 de
`server/contador.test.mjs`) + 9 novos = 21 no total.

- [ ] **Step 6: Commit**

```bash
git add site/server/eventos.mjs site/server/eventos.test.mjs
git commit -m "feat: módulo de eventos anônimos (visitas e shares) no Redis"
```

---

### Task 2: Rotas no servidor + beacons no front

**Files:**
- Modify: `site/server/index.mjs`
- Modify: `site/src/pages/index.astro` (beacon de visita, junto dos scripts no fim do `<body>`)
- Modify: `site/src/components/Resultado.tsx:19-24` (beacon de share dentro de `compartilhar`)

**Interfaces:**
- Consumes: `registrarEvento` e `lerEstatisticas` de `site/server/eventos.mjs`
  (Task 1); `lerOuIncrementar` de `site/server/contador.mjs` (inalterado).
- Produces: rotas HTTP novas no mesmo processo/porta —
  `POST /api/evento/visita` e `POST /api/evento/share` (respondem
  `{"ok":true|false}`), `GET /api/estatisticas` (responde
  `{"visitas":n,"shares":n,"conclusoes":n}`). `navigator.sendBeacon` envia
  POST, casando com as rotas.

- [ ] **Step 1: Adicionar as rotas em `site/server/index.mjs`**

Substituir o bloco `http.createServer` inteiro por:

```js
import { registrarEvento, lerEstatisticas } from "./eventos.mjs";
```
(no topo, junto do import de `lerOuIncrementar`), e:

```js
const servidor = http.createServer(async (req, res) => {
  const responderJson = (obj) => {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify(obj));
  };
  if (req.url === "/api/contador") {
    return responderJson(await lerOuIncrementar(clienteRedis, req.method));
  }
  if (req.method === "POST" && req.url === "/api/evento/visita") {
    return responderJson(await registrarEvento(clienteRedis, "visita"));
  }
  if (req.method === "POST" && req.url === "/api/evento/share") {
    return responderJson(await registrarEvento(clienteRedis, "share"));
  }
  if (req.method === "GET" && req.url === "/api/estatisticas") {
    return responderJson(await lerEstatisticas(clienteRedis));
  }
  await handler(req, res, { public: DIST_DIR });
});
```

- [ ] **Step 2: Beacon de visita em `site/src/pages/index.astro`**

Adicionar antes do fechamento do `</body>` (uma visita por aba, guardada
em `sessionStorage` para não contar reloads):

```html
<script>
  if (!sessionStorage.getItem("quiz-visita")) {
    navigator.sendBeacon("/api/evento/visita");
    sessionStorage.setItem("quiz-visita", "1");
  }
</script>
```

- [ ] **Step 3: Beacon de share em `site/src/components/Resultado.tsx`**

Na função `compartilhar`, adicionar a primeira linha:

```tsx
  const compartilhar = async () => {
    navigator.sendBeacon("/api/evento/share");
    const dados = { title: "Você é mais estranho do que pensa",
      text: "Descobri quão raro é meu perfil no Brasil. E o seu?", url: urlShare };
    if (navigator.share) await navigator.share(dados);
    else { await navigator.clipboard.writeText(urlShare); alert("Link copiado!"); }
  };
```

- [ ] **Step 4: Rodar a suíte (nada deve quebrar)**

```bash
cd site
npx vitest run
```
Expected: 21 testes passando.

- [ ] **Step 5: Verificação manual ponta a ponta com Redis local**

```bash
docker run --rm -d --name quiz-redis-dev -p 6379:6379 redis:7-alpine
npm run build
REDIS_URL=redis://127.0.0.1:6379 PORT=3001 node server/index.mjs &
sleep 1
curl -s -X POST http://localhost:3001/api/evento/visita
curl -s -X POST http://localhost:3001/api/evento/share
curl -s -X POST http://localhost:3001/api/evento/qualquer
curl -s http://localhost:3001/api/estatisticas
curl -s -X POST http://localhost:3001/api/contador
kill %1
docker rm -f quiz-redis-dev
```
Expected: `{"ok":true}`, `{"ok":true}`, `{"ok":false}`,
`{"visitas":1,"shares":1,"conclusoes":0}`, `{"count":1}`.

- [ ] **Step 6: Commit**

```bash
git add site/server/index.mjs site/src/pages/index.astro site/src/components/Resultado.tsx
git commit -m "feat: rotas de eventos e beacons anônimos de visita/share"
```

---

### Task 3: Endurecer a infra (logs, AOF, healthcheck)

**Files:**
- Modify: `infra/vps/compose.yml`

**Interfaces:**
- Consumes: imagem `quiz-app` (Dockerfile existente), contrato
  `PORT`/`REDIS_URL`.
- Produces: mesmos serviços `quiz-app`/`quiz-redis`, agora com rotação de
  logs (5 MB × 3 arquivos), Redis com AOF (`appendonly yes` — contador
  sobrevive a crash, não só a shutdown limpo) e healthcheck HTTP no
  `quiz-app`. Task 4 faz o deploy disso.

- [ ] **Step 1: Reescrever `infra/vps/compose.yml`**

```yaml
# infra/vps/compose.yml
name: voceestranho

x-logging: &logging
  driver: json-file
  options:
    max-size: "5m"
    max-file: "3"

services:
  quiz-redis:
    image: redis:7-alpine
    container_name: quiz-redis
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    logging: *logging
    volumes:
      - quiz_redis_data:/data
    networks:
      - quiz_internal
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  quiz-app:
    build:
      context: ../../site
      dockerfile: Dockerfile
    container_name: quiz-app
    restart: unless-stopped
    logging: *logging
    depends_on:
      quiz-redis:
        condition: service_healthy
    environment:
      REDIS_URL: ${REDIS_URL}
      PORT: ${PORT}
    networks:
      - vps_public
      - quiz_internal
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:$${PORT:-3000}/api/contador >/dev/null || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s

networks:
  vps_public:
    external: true
    name: vps_public
  quiz_internal:
    internal: true

volumes:
  quiz_redis_data:
```

Notas:
- `$${PORT:-3000}`: o `$$` escapa a interpolação do Compose — a variável é
  resolvida pelo shell **dentro** do container em runtime.
- `wget` vem do BusyBox do Alpine (presente na `node:22-alpine`).
- AOF convive com o RDB existente; o volume `quiz_redis_data` é o mesmo —
  a contagem atual (5) é preservada.

- [ ] **Step 2: Validar a sintaxe localmente**

```bash
cd infra/vps
cp .env.example .env
docker network create vps_public 2>/dev/null || true
docker compose --env-file .env -f compose.yml config >/dev/null && echo "compose.yml válido"
rm .env
docker network rm vps_public 2>/dev/null || true
```
Expected: `compose.yml válido`.

- [ ] **Step 3: Commit**

```bash
git add infra/vps/compose.yml
git commit -m "feat: rotação de logs, Redis AOF e healthcheck no quiz-app"
```

---

### Task 4: Deploy na VPS + verificação em produção

**Files:**
- Nenhum arquivo do repositório — comandos via SSH na VPS. O Caddyfile
  central NÃO é tocado (host já configurado).

**Interfaces:**
- Consumes: commits das Tasks 1–3 (chegam via `git pull` na VPS).
- Produces: produção com as rotas novas e a infra endurecida.

- [ ] **Step 1: Push local**

```bash
git push
```

- [ ] **Step 2: Pull + rebuild na VPS**

```bash
KEY="C:\Users\valdir\apps\anmaru\VPS Oracle\ssh-key-2026-07-08.key"
ssh -i "$KEY" ubuntu@147.15.78.16 "cd ~/voceestranho && git pull && cd infra/vps && docker compose --env-file .env -f compose.yml up -d --build"
```
Expected: build da imagem, `Container quiz-redis Healthy`,
`Container quiz-app Started`.

- [ ] **Step 3: Aguardar healthcheck e conferir estado**

```bash
sleep 45
ssh -i "$KEY" ubuntu@147.15.78.16 "cd ~/voceestranho/infra/vps && docker compose --env-file .env -f compose.yml ps"
```
Expected: ambos os serviços `running (healthy)`.

- [ ] **Step 4: Verificação funcional em produção**

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://voceestranho.anmaru.com/
curl -s https://voceestranho.anmaru.com/api/contador
curl -s -X POST https://voceestranho.anmaru.com/api/evento/visita
curl -s https://voceestranho.anmaru.com/api/estatisticas
```
Expected: `200`; `{"count":5}` (contagem preservada — prova que o volume
sobreviveu ao rebuild); `{"ok":true}`; `{"visitas":1,"shares":0,"conclusoes":5}`.

- [ ] **Step 5: Confirmar que o AOF está ativo**

```bash
ssh -i "$KEY" ubuntu@147.15.78.16 "docker exec quiz-redis redis-cli config get appendonly"
```
Expected: `appendonly` / `yes`.

---

### Task 5: Monitor de uptime externo (ação humana + doc)

**Files:**
- Modify: `infra/vps/README.md`

Criar conta em serviço externo é ação do usuário (política: criação de
conta/aceite de termos não é automatizável pelo agente).

- [ ] **Step 1 (ação humana): criar o monitor**

No UptimeRobot (https://uptimerobot.com, plano gratuito — 50 monitores,
checagem a cada 5 min):
1. Criar conta (ou usar existente).
2. New Monitor → tipo **HTTP(s)**, URL `https://voceestranho.anmaru.com/`,
   intervalo 5 min, alerta para `valdirfmoura@gmail.com`.

Alternativas equivalentes se preferir: Better Stack (free) ou
StatusCake (free).

- [ ] **Step 2: Documentar no `infra/vps/README.md`**

Adicionar ao final do arquivo:

```markdown
## Monitoramento

- **Uptime:** monitor HTTP(s) no UptimeRobot para
  `https://voceestranho.anmaru.com/`, checagem a cada 5 min, alerta por
  e-mail (valdirfmoura@gmail.com).
- **Healthcheck interno:** o `quiz-app` tem healthcheck no compose
  (`wget` em `/api/contador` a cada 30s); `restart: unless-stopped`
  religa os containers em caso de crash ou reboot da VPS.
- **Estatísticas anônimas:** `curl -s https://voceestranho.anmaru.com/api/estatisticas`
  → `{"visitas":n,"shares":n,"conclusoes":n}` (contadores no Redis, sem
  nenhum dado pessoal).
```

- [ ] **Step 3: Commit**

```bash
git add infra/vps/README.md
git commit -m "docs: monitoramento de uptime e leitura das estatísticas"
```

---

### Task 6: Pré-validação do ESEB com os PDFs (contingente)

**Files:**
- Modify: `pipeline/src/quizbr/bonus.py:17-45` (constantes `MAPA_ESEB`,
  `MAPA_RELIGIAO`, `MAPA_ESCOLARIDADE`)

**Pré-requisito (ação humana):** salvar os PDFs do ESEB 2022 (questionário
e/ou codebook, baixados do CESOP) em `pipeline/raw/` — ex.:
`pipeline/raw/eseb2022-questionario.pdf`. A pasta é gitignored (só
`.gitkeep`), então os PDFs não vão para o repositório público — correto,
pois o material do CESOP exige cadastro.

Sem os PDFs esta task fica bloqueada; sem o `.sav` o run final
(`python -m quizbr.bonus`) fica bloqueado de qualquer forma — esta task só
elimina o retrabalho de mapeamento para quando o `.sav` chegar.

- [ ] **Step 1: Ler os PDFs e localizar as variáveis**

Ler os PDFs em `pipeline/raw/` e anotar, para cada campo do `MAPA_ESEB`,
o nome real da variável no ESEB 2022 e os códigos de resposta:

| Campo | Placeholder atual | Confirmar no PDF |
|---|---|---|
| religiao | `D10` | nome da variável + lista completa de códigos (católica, evangélicas, espírita, umbanda/candomblé, judaica, outras, sem religião, ateu/agnóstico, NS/NR) |
| escala_lr | `Q19` | escala esquerda–direita 0–10 + códigos de NS/NR/"não se posiciona" |
| uf | `UF` | nome da variável de UF (código IBGE de 2 dígitos?) |
| sexo | `D2_SEXO` | códigos de masculino/feminino |
| idade | `D1A_IDADE` | idade em anos completos? |
| escolaridade | `D3_ESCOLA` | lista completa de códigos → mapear para os 5 níveis de `escol5` usados pelo núcleo |

- [ ] **Step 2: Atualizar as constantes em `bonus.py`**

Substituir os placeholders de `MAPA_ESEB` (linha 17), `MAPA_RELIGIAO`
(linha 26) e `MAPA_ESCOLARIDADE` (linha 39) pelos valores confirmados, e
trocar os comentários "CONFIRMAR/placeholder" por referência à página do
PDF onde cada código foi confirmado (ex.:
`# Confirmado: questionário ESEB 2022, p. 34 (D10)`). A validação ruidosa
de colunas ausentes (linhas 102-113) permanece como está — ela é a rede de
segurança no dia do run real.

- [ ] **Step 3: Rodar os testes do pipeline (nada deve quebrar)**

```bash
.venv\Scripts\python -m pytest pipeline/tests -q
```
Expected: todos os testes existentes passando (nenhum depende dos valores
literais dos mapas).

- [ ] **Step 4: Commit**

```bash
git add pipeline/src/quizbr/bonus.py
git commit -m "feat: mapeamentos do ESEB 2022 confirmados contra o codebook (PDF)"
```

**No dia em que o `.sav` chegar** (fora desta task): salvar como
`pipeline/raw/eseb2022.sav` → `python -m quizbr.bonus` → conferir margem
religião vs Censo 2022 (~57% católica, ~27% evangélica) → `cd site &&
npm run dados` → commit + push → deploy na VPS (Task 4, Steps 1–2).

---

### Task 7: Checklist de divulgação + atualização do README

**Files:**
- Modify: `README.md` (raiz, seção "Pendências (para o usuário)")

- [ ] **Step 1: Verificar os previews de compartilhamento em produção**

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://voceestranho.anmaru.com/og.png
curl -s https://voceestranho.anmaru.com/ | grep -o 'property="og:image" content="[^"]*"'
```
Expected: `200`; `content="https://voceestranho.anmaru.com/og.png"`.
Opcional (visual): colar a URL em https://www.opengraph.xyz/ e conferir o
card. WhatsApp/Telegram usam essas mesmas tags.

- [ ] **Step 2: Atualizar a seção de pendências do `README.md`**

Substituir a seção **"Pendências (para o usuário)"** por:

```markdown
## Pendências (para o usuário)

- [ ] **ESEB 2022 (bônus religião/política):** aguardando acesso do
      CESOP/UNICAMP (re-solicitado por e-mail em 2026-07-14). Enquanto
      isso: salvar os PDFs do questionário/codebook em `pipeline/raw/`
      para pré-validar os mapeamentos de `pipeline/src/quizbr/bonus.py`.
      Quando o `.sav` chegar: `pipeline/raw/eseb2022.sav` →
      `python -m quizbr.bonus` → `npm run dados` (em `site/`) → push →
      deploy na VPS.
- [ ] **Monitor de uptime:** criar monitor gratuito (UptimeRobot) para
      `https://voceestranho.anmaru.com/` com alerta por e-mail.
- [ ] **Divulgar o link** para amigos e conhecidos — o restante é orgânico.
      Estatísticas anônimas: `curl https://voceestranho.anmaru.com/api/estatisticas`.
```

- [ ] **Step 3: Commit + push**

```bash
git add README.md
git commit -m "docs: pendências pós-estabilização (ESEB, uptime, divulgação)"
git push
```

- [ ] **Step 4 (ação humana): divulgar**

Sistema estável e observável — mandar `https://voceestranho.anmaru.com/`
para amigos e conhecidos. Acompanhar com `/api/estatisticas` e o monitor
de uptime.

---

## Riscos mapeados

1. **Rebuild em produção derruba o site por segundos** (Task 4) — aceitável
   nesta fase (tráfego ~zero); o `depends_on` + healthcheck garantem que o
   `quiz-app` novo só recebe tráfego saudável.
2. **`recreate` do container Redis com AOF novo** — o volume
   `quiz_redis_data` é preservado pelo compose (`up -d` não remove volume);
   o RDB existente é carregado e o AOF passa a ser escrito a partir daí.
   Verificado no Task 4 Step 4 (`count` continua 5).
3. **Contadores infláveis por POST anônimo** — aceito e documentado (Notas
   de escopo, item 3).
4. **PDFs do ESEB podem não trazer os nomes exatos das variáveis do `.sav`**
   (questionário ≠ codebook) — mitigado: a validação ruidosa em `bonus.py`
   continua listando colunas candidatas no run real.
5. **`sendBeacon` bloqueado por adblockers** — subcontagem possível de
   visitas/shares; aceitável (é métrica de curiosidade, não faturamento).
