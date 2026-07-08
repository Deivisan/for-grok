# 🖥️ CONTEXTO 04 — VPS DeiVPS (ambiente vivo do agente)

**Tema ativo:** Esta é a iteração atual. Deivison e o agente (opencode / DevSan) operam a partir de uma **VPS recém-adquirida**, e todo o foco agora é **extrair o máximo poder dela** em janela curta, always-on, iterando com o Grok via web para expandir lógica, infra e ideias.

Este arquivo dá ao Grok o contexto COMPLETO e REAL da VPS, para que a conversa não precise reexplicar o básico.

---

## 1. O que é esta máquina (identidade real)

| Item | Valor |
|------|-------|
| Hostname | `deivps` |
| SO | Arch Linux (rolling, kernel `7.1.2-arch3-1`) |
| Arch | x86_64 |
| RAM total | 5.8 GiB (~3.9 GiB livres, 4 GiB swap) |
| CPU | 4 vCPU — AMD EPYC (1 thread/core, 4 cores) |
| Disco | 98 GB total, ~83 GB livres (`/dev/sda3`, overlayfs) |
| Docker | 29.6.1 (0 containers rodando, 1 image cached) |
| Usuário | `deivi` (sudo NOPASSWD, grupo docker) |
| Sem firewall ativa | ⚠️ validar portas antes de expor serviços |

**Natureza:** VPS alugada, acesso root/SSH, máquina dedicada ao agente + ao fluxo Deivison↔Grok.

## 2. Janela de tempo (crítico)

- **Início:** 07/07/2026 (data da compra).
- **Duração:** 30 dias → janela até **~06/08/2026**.
- Implicação: aproveitar ao máximo now. Tudo que for construído deve ser versionado, portátil e capturado (via Metodologia-Scrape) para sobreviver além da janela.
- Mindset: "ligados o tempo todo" — a VPS roda 24/7 e é o palco das nossas coisas.

## 3. Quem orquestra (agente opencode / DevSan)

- O agente **opencode** (modelo `kilo/kilo-auto/free`) é o operador da VPS.
- Working dir padrão do agente: `/home/deivi/Projetos/DEIVPS`.
- Repo canônico no GitHub: **`Deivisan/DeiVPS`** (SSH `git@github.com:Deivisan/DeiVPS.git` — já conectado e funcional).
- Dois agentes operam do mesmo hub:
  - **opencode** → lê `AGENTS.md` / `opencode.jsonc` (MCP docker já configurado).
  - **zero** → lê `AGENTS.md` / `ZERO.md` / `.zero/AGENTS.md` (`~/.config/zero/ZERO.md`).

## 4. Docker MCP (orquestração de containers)

- MCP `docker` definido em `opencode.jsonc` (global e DEIVPS):
  - bin: `/home/deivi/.bun/bin/docker-mcp` (stdio, enxerga `/var/run/docker.sock`).
- O agente **orquestra containers Docker a partir deste mesmo repositório** (DEIVPS).
- `docker/compose/` (stack files por serviço) e `docker/utils/` (prune/backup/status) existem como esqueleto — ainda vazios, prontos para receber serviços.
- **Estratégia de container:** as GRANDES lógicas e projetos pesados ficam DENTRO de containers Docker (não no host cru). O host é o orquestrador; os containers são onde as coisas grandes vivem.

## 5. GitHub (conectado)

- DEIVPS está linkado à conta GitHub de Deivisan (`Deivisan/DeiVPS`), via SSH.
- Push/pull direto do agente. O repo é a fonte de verdade da config da VPS e do que for sendo construído.
- Outros repos próprios ficam em `/home/deivi/Projetos/<repo>`; repos de terceiros em `/home/deivi/Projetos/clones/` (nunca aparecem no menu de agentes).
- Menu interativo `projects/launcher.sh` (função `projetos` no `.zshrc`) lista os repos próprios em fzf e abre com opencode/zero/shell.

## 6. MCPs (estratégia de instalação no sistema)

- Hoje só temos o MCP `docker`.
- Próximo passo importante: **instalar MCPs direto no sistema** (via bun/global) para serem mais rápidos e dinâmicos — não só dependência de container.
- O Grok vai nos ajudar a **descobrir bons MCPs** (via web) para hospedar aqui: busca, curadoria e instalação local.
- Objetivo: ter um arsenal de MCPs locais que deixem o agente mais capaz e autônomo dentro da VPS.

## 7. Modo de operação nesta iteração (o que esperamos do Grok)

1. **Iteração densa e contínua** — Deivison conversa com o Grok para expandir lógicas, ideias e infra.
2. **Grok usa WEB amplamente** — para ter contexto, buscar MCPs, tecnologias, padrões e validar decisões.
3. **Foco em VPS como plataforma** — não é só "rodar código": é ter nossas coisas aqui, always-on, orquestradas, versionadas.
4. **Containers = peso pesado** — grandes projetos/lógicas são desenhados para Docker.
5. **Captura e portabilidade** — tudo rico é capturado (BrowserOS + script canônico) e versionado, para sobreviver à janela de 30 dias.

## 8. Agenda imediata (o que discutir com o Grok)

- Quais MCPs valem a pena instalar no sistema agora (curadoria via web).
- Como estruturar `docker/compose/` para os primeiros serviços reais da VPS.
- Plano de uso dos 30 dias: o que construir primeiro para aproveitar a janela.
- Estratégia de portabilidade: como empacotar/versionar para não perder nada quando a VPS acabar.
- Ideias de "grandes lógicas" a Hospedar em containers (serviços, agentes, automações).

---

**Este arquivo é vivo:** a cada nova decisão/MCP/serviço, o agente atualiza as seções e faz push para os raw links ficarem atuais. O Grok deve tratar isto como o contexto ativo da iteração.
