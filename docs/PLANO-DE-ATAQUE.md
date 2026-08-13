# Plano de Ataque — Desafio Elite Dev (Verzel)

> **Plataforma de Eventos e Ingressos** — organizador publica eventos (catálogo de API externa), cliente reserva e paga (simulado), recebe ingresso com QR, compartilha por link, e a portaria valida na entrada.
>
> Prazo: **7 dias corridos**. Entrega: repositório **público** no GitHub + formulário `elitedev.verzel.com.br`.

Este documento é um **artefato de processo**: faz parte da entrega (o enunciado pede pra versionar specs/PRD junto). Ele registra as decisões e o *porquê* — que é exatamente o que a Verzel disse que quer ver.

---

## 1. Leitura estratégica (o que realmente está sendo avaliado)

Três frases do enunciado definem tudo:

1. **"O escopo aqui é pequeno de propósito. O que nos interessa é como você pensa."**
   → Não é volume. É decisão justificada. Cada escolha (stack, UI, modelagem) vai no README com o *porquê*.

2. **"Fuja do AI slop... o problema não é a IA ter feito, é ninguém ter escolhido nada."**
   → **Identidade visual própria é requisito, não enfeite.** A UI padrão de ferramenta de IA (gradiente roxo, card genérico, shadcn cru sem tema) vai contar contra. Precisamos de um design com personalidade (tema de "ingressos/eventos": ticket stub, cores próprias, tipografia escolhida).

3. **"Faça o básico rodar de ponta a ponta e só depois agregue valor."**
   → Fluxo completo simples **>** feature sofisticada pela metade. Primeiro o caminho feliz inteiro funcionando; diferenciais só depois.

### Alinhamento com a vaga (Elite Dev Júnior Python/Node/React)
A vaga pede: **Node.js (Express ou similar) + Python** no back, **React (hooks/componentização)** no front, **Git flow + CI/CD**, e diferenciais **TypeScript, PostgreSQL, testes automatizados**. O projeto deve espelhar isso — é a chance de provar na prática o que o currículo afirma.

---

## 2. Stack escolhida (e o porquê de cada peça)

| Camada | Escolha | Justificativa (vai no README) |
|---|---|---|
| **Front** | React + **Vite** + **TypeScript** | Vagas pedem "React com hooks e componentização"; Vite = build rápido e simples (sem o peso do Next, que não agrega aqui). TS é diferencial da vaga. |
| **Back** | **Node.js + Express + TypeScript** | A vaga diz literalmente "APIs REST — Express ou similar". Express (não NestJS) porque com ele **a arquitetura é decisão minha, não do framework** — mostra "minha mão no resultado". TS diferencial. |
| **Banco** | **PostgreSQL + Prisma** | Banco relacional é diferencial da vaga. Prisma dá migrations versionadas, schema legível e seed fácil. |
| **Auth** | **JWT + roles** (Organizador / Cliente / Portaria) | Simples, stateless, 3 papéis via middleware de autorização. |
| **QR** | Código assinado (**HMAC/JWT**) + `qrcode` (gera) / `html5-qrcode` (lê câmera) | "Código que não possa ser forjado" = assinatura no payload, validada no back. |
| **Testes** | **Vitest** (back) | Diferencial da vaga. Foco nos 3 invariantes críticos (ver §5). |
| **Deploy** | Front **Vercel** · Back **Render/Railway** · DB **Neon** | +1 ponto na nota. Todos com free tier. |
| **API externa** | **TMDb** (filmes em cartaz) | Chave gratuita e imediata, endpoint `now_playing` estável. Ticketmaster fica como extensão opcional. |

**Diferencial opcional (poliglota):** micro-serviço em **Python (FastAPI)** com uma responsabilidade isolada — assinar/gerar o QR **ou** o worker de sync do catálogo TMDb. Cumpre o "Node **e** Python no back" da vaga. Só entra se o núcleo já estiver 100%.

### Estrutura do repositório (monorepo)
```
elite-dev-tickets/
├─ apps/
│  ├─ web/                # React + Vite + TS
│  └─ api/                # Express + TS + Prisma
├─ packages/
│  └─ shared/             # tipos/DTOs compartilhados (opcional)
├─ docs/
│  ├─ PLANO-DE-ATAQUE.md  # este arquivo
│  ├─ DECISOES.md         # ADRs curtos (por que X e não Y)
│  └─ USO-DE-IA.md        # ferramentas usadas, onde, o que foi manual
├─ docker-compose.yml     # postgres (+ app, opcional)
└─ README.md
```

---

## 3. Modelagem de dados (núcleo)

```
User        id, nome, email, senhaHash, role(ORGANIZER|CLIENT|GATE)
Event       id, organizerId, titulo, descricao, fonte(TMDB), externalId,
            imagemUrl, local, dataHora, capacidade, precoCents,
            tipo(PISTA|ASSENTO), status(DRAFT|PUBLISHED), createdAt
Reservation id, eventId, clientId, quantidade, totalCents,
            status(PENDING|PAID|CANCELLED|EXPIRED), expiresAt, createdAt
Payment     id, reservationId, status(APPROVED|DECLINED),
            provider('SIMULATED'), createdAt
Ticket      id, reservationId, eventId, ownerId, codigo(uuid),
            assinatura(HMAC), status(VALID|USED|CANCELLED),
            usedAt, gateUserId, shareToken, createdAt

# (Se fizer mapa de assentos)
Seat        id, eventId, secao, fila, numero, status(FREE|HELD|SOLD)
```

**Invariantes que o back TEM que garantir** (a Verzel testa isso):
- **Não vender 2x o mesmo lugar/estoque** → transação + update condicional (`capacidade_disponivel >= qtd`) ou unique constraint em `Seat`.
- **QR não forjável** → payload assinado com HMAC (segredo do server); portaria valida assinatura *antes* de tocar no banco.
- **Não validar o mesmo ingresso 2x** → update condicional `status: VALID → USED` numa transação; se já era USED, retorna "já utilizado".

---

## 4. Fluxo ponta a ponta (o caminho feliz que precisa rodar)

```
ORGANIZADOR                CLIENTE                        PORTARIA
-----------                -------                        --------
login                      navega/busca eventos           login
busca catálogo (TMDb)      abre evento                    abre scanner
cria evento (data,         escolhe qtd (pista)            lê QR (câmera)
 local, capac., preço)      → reserva (HOLD)               ou digita código
publica evento             paga (simulado: OK/recusa)     resultado:
gerencia seus eventos      recebe ingresso + QR            ✅ válido
                           "Meus ingressos"                ❌ inválido
                           compartilha por link            ⚠️ já utilizado
                                                           ⛔ evento errado
```

**Estados da reserva:** `PENDING` (segura estoque, com `expiresAt`) → `PAID` (gera Ticket) ou `DECLINED`/`EXPIRED` (devolve estoque).

---

## 5. Cronograma — 7 dias (núcleo pronto no Dia 5, folga proposital)

> Modo de trabalho: **passo a passo, você aplica o código**, com checkpoint ao fim de cada dia (o fluxo tem que rodar até onde chegamos). Commits pequenos e descritivos ao longo do dia (o histórico é avaliado).

### 📅 Dia 1 — Fundação
- Decisões travadas + este plano no repo (`docs/`).
- Monorepo criado (`apps/web`, `apps/api`), Git init, primeiro push, README esqueleto.
- Docker Compose com Postgres subindo local.
- Prisma: schema inicial (`User`, `Event`, `Reservation`, `Payment`, `Ticket`) + primeira migration.
- Auth: registro/login com JWT + middleware de role. **Seed** (1 organizador, 2 clientes, 1 portaria).
- **Checkpoint:** consigo logar como cada papel e bater num endpoint protegido.

### 📅 Dia 2 — Catálogo + Eventos + Vitrine
- Integração TMDb (serviço no back que busca `now_playing`, esconde a API key).
- CRUD de eventos do organizador (criar a partir de um item do catálogo; publicar).
- Front público: **lista + busca** de eventos publicados (data, local, preço) e **página de detalhe**.
- **Checkpoint:** organizador cria e publica evento; ele aparece na vitrine pública.

### 📅 Dia 3 — Reserva + Concorrência + Pagamento
- Fluxo de reserva por **quantidade (pista)**: cria `Reservation` PENDING segurando estoque.
- **Controle de concorrência** (update condicional em transação) + expiração de HOLD.
- Pagamento **simulado** com os dois caminhos: **confirmação** e **recusa** (devolve estoque).
- **Checkpoint:** dois clientes disputando o último ingresso — só um leva.

### 📅 Dia 4 — Ingresso + QR + Compartilhar
- Ao pagar: gera `Ticket` com código + **assinatura HMAC**.
- Tela **"Meus ingressos"** com o QR renderizado.
- **Compartilhar por link** (rota pública read-only via `shareToken`).
- **Checkpoint:** pago → ingresso com QR aparece → link compartilhável abre o ingresso.

### 📅 Dia 5 — Portaria (fecha o fluxo)
- Tela de portaria: **leitura por câmera** (`html5-qrcode`) + **digitação manual** (fallback).
- Validação: verifica assinatura → transação `VALID→USED` → retorno claro (**válido / inválido / já utilizado / evento errado**).
- **Checkpoint:** 🎉 **fluxo inteiro roda ponta a ponta.** A partir daqui, tudo é bônus.

### 📅 Dia 6 — Diferenciais (onde se ganha nota extra)
- **Identidade visual anti-slop** (o mais importante): tema próprio, "ticket stub" como motivo visual, paleta e tipografia escolhidas (ver §6), estados de loading/erro/vazio.
- **Testes** (Vitest) nos 3 invariantes: não vende 2x, não valida 2x, QR forjado é rejeitado.
- Tratamento de erros consistente (respostas de API padronizadas, toasts no front).
- Se sobrar: **mapa de assentos** (evento tipo ASSENTO) e/ou micro-serviço **Python** do QR.

### 📅 Dia 7 — Deploy + Docs + Envio
- Deploy: Front (Vercel), API (Render/Railway), DB (Neon) → **+1 ponto**.
- **README detalhado**: setup passo a passo, variáveis de ambiente, como rodar o banco, credenciais seedadas, o que funciona / limitações conhecidas.
- **`docs/USO-DE-IA.md`**: ferramentas usadas, em quais partes, o que foi manual.
- **`docs/DECISOES.md`**: ADRs curtos (Express vs NestJS, TMDb vs Ticketmaster, pista vs assento, etc.).
- Revisão final do fluxo em produção com os dados seedados → **enviar no formulário.**

---

## 6. Estratégia anti-"AI slop" (o diferencial que decide a nota)

O enunciado bate 3x nessa tecla. Plano concreto:

- **Tema com conceito:** o produto é sobre *ingressos*. Usar o "ticket stub" (aquele recorte serrilhado da beira do ingresso) como assinatura visual em cards e no ingresso. Isso não sai pronto de nenhuma ferramenta.
- **Paleta e tipografia escolhidas de propósito** (documentar a escolha no README) — fugir do roxo-gradiente padrão de IA.
- **Estados reais:** loading, vazio ("nenhum evento"), erro, sucesso — não só o caminho feliz renderizado.
- **Microcópia com voz** ("Seu lugar tá guardado por 10 min", "Bem-vindo à portaria") em vez de textos genéricos.
- **README conta as escolhas visuais** — "a tela X é assim porque...". É literalmente o que pediram.

> Regra: se a tela parece que qualquer prompt geraria igual, refazer. Tem que ter uma decisão minha visível.

---

## 7. Checklist de pontuação (o que marcar antes de enviar)

**Obrigatórios**
- [ ] 3 papéis (organizador, cliente, portaria) com auth funcionando
- [ ] Organizador cria evento a partir do catálogo TMDb
- [ ] Vitrine pública com busca (data, local, preço)
- [ ] Reserva (pista) segurando estoque, sem vender 2x
- [ ] Pagamento simulado: confirma **e** recusa
- [ ] Ingresso com QR em "Meus ingressos"
- [ ] Compartilhar ingresso por link
- [ ] Portaria: câmera + manual, 4 retornos claros, sem validar 2x
- [ ] QR não forjável (assinatura verificada)
- [ ] **Seed**: 1 organizador, 2 clientes, 1 portaria, ≥1 evento publicado com ingressos
- [ ] README detalhado (setup, env, banco, credenciais, limitações)

**Diferenciais (todos contam)**
- [ ] Deploy publicado (**+1 ponto garantido**)
- [ ] Identidade visual própria (anti-slop)
- [ ] Testes automatizados (Vitest nos invariantes)
- [ ] Busca/filtro avançado, painel do organizador, cancelamento com devolução
- [ ] Docker Compose
- [ ] `docs/USO-DE-IA.md` + `docs/DECISOES.md` versionados
- [ ] Git flow com commits descritivos ao longo da semana
- [ ] (Stretch) Mapa de assentos · micro-serviço Python

**Não fazer (fora do escopo):** nota fiscal, revenda entre usuários, app nativo, recuperação de senha, e-mail de ingresso.

---

## 8. Gestão de risco

- **Buffer:** núcleo termina no Dia 5, sobrando 2 dias. Se algo atrasar, o fluxo já roda.
- **Sempre entregável:** commitar só com o fluxo funcionando até o ponto atual. Nada de branch quebrada no `main`.
- **Corta primeiro (se apertar):** mapa de assentos → micro-serviço Python → filtros avançados. Nunca cortar: fluxo ponta a ponta, seed, README, deploy.
- **API externa fora do ar:** cachear a resposta do TMDb no banco no momento da criação do evento (o evento não depende da API depois de criado).

---

## 9. Próximo passo

Começar o **Dia 1** em modo mentor: eu te guio passo a passo, você aplica o código e a gente valida cada checkpoint. Primeiro bloco: criar o repositório, o monorepo e subir o Postgres via Docker.
