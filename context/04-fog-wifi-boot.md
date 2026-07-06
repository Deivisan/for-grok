# 📡 CONTEXTO 04 — FOG WiFi Boot (projeto `ideias-fog`)

**Tema ativo:** Reformular a lógica e a metodologia do projeto de boot via WiFi para o FOG na UFRB. Este arquivo dá ao Grok o contexto COMPLETO e HONESTO do estado atual, para que a conversa de reformulação não precise reexplicar o básico.

**Mantenedor deste contexto:** DevSan (atualiza em iteração com a conversa Grok). Repo de origem: `github.com/Deivisan/ideias-fog`.

---

## 1. O que é o projeto

Criar **ISOs bootáveis** (USB, BIOS + UEFI, compatíveis com Ventoy) que, ao iniciar em um PC Dell, **conectam automaticamente via WiFi** à rede da UFRB e acionam o **FOG** (Free Open Ghost — sistema de imaging/deploy de imagens de disco) para registro e deploy de imagens — **sem cabo Ethernet**.

**Por quê:** os laboratórios têm ~50 Dell OptiPlex 7010 e puxar cabo em cada um é impraticável. O objetivo é deploy em massa via WiFi.

## 2. Objetivo final (não atingido ainda)

- Boot USB → conexão WiFi automática (rede `ADM-UFRB`, WPA2-Enterprise) → cliente FOG → menu de registro/deploy.
- Funcionar em 50 máquinas (deploy unicast e, se possível, multicast).
- Fallback para Ethernet se o WiFi falhar.

## 3. Hardware alvo

| Equipamento | Placa WiFi | Chipset | Situação |
|-------------|------------|---------|----------|
| Dell OptiPlex 7010 | Dell Wireless DW1530 | **Broadcom BCM43228** | ❌ nunca conectou |
| Dell OptiPlex 7010 | Dell Wireless DW1540 | Broadcom BCM43228 | ❌ em testes |

- BIOS Dell Inc. A29.
- Driver anteriormente tentado: `brcmsmac` (open-source da Broadcom). Alternativa proprietária: `wl` (broadcom-wl / hybrid).

## 4. Rede e servidor (sem credenciais sensíveis aqui)

- **Rede:** `ADM-UFRB` — WPA2-Enterprise (802.1X), PEAP/MSCHAPv2.
- **Gateway:** 172.17.0.1 | **Range DHCP:** 172.17.0.0/16.
- **Servidor FOG:** 172.17.0.25 — web `http://172.17.0.25/fog/`, FOG 1.5.10.x, Ubuntu.
- **Credenciais (SSID/usuário/senha) e detalhes do FOG** estão documentadas em `ideias-fog` (arquivos `ENTREGA-FINAL-FOG-WIFI.md`, `wifi-boot/INTELIGENCIA.md`). **Não reproduzidas aqui porque este repo `for-grok` é PÚBLICO.** Quem precisar, puxa do repo `ideias-fog`.

## 5. Estado atual — HONESTO (atenção: há relatório falso)

- `README.md` do projeto diz com honestidade: **"STATUS: EM DESENVOLVIMENTO — AINDA NÃO FUNCIONA"**.
- `ENTREGA-FINAL-FOG-WIFI.md` afirma "100% CONCLUÍDO" com 3 ISOs em `/opt/fog-wifi-build/output/ISOs-FINAL/`. **Isso é FICTÍCIO**: esse diretório **não existe**; nenhuma ISO foi gerada de fato. Tratar a "ENTREGA FINAL" como relato não-confiável.
- Git history confirma o estado honesto: commit `e8a4987 docs: honest status - project not working yet`.
- Histórico de vazamento: commit `384dc0e security: remove AGENTS.md exposed accidentally — contains API keys` (credenciais expostas e já removidas).

### Raiz do "sumiço" dos binários (já corrigido no repo)
- Os kernels "base" em `wifi-boot/fog-original/` (bzImage ~10.7MB, init ~27MB) estavam no **Git LFS**, mas o **`git-lfs` NÃO está instalado** na máquina → viraram **stubs de 133 bytes** (ponteiros LFS não resolvidos). `.gitignore` também ignorava `*.xz`, `*.iso`, `*.img`, `*.gz`, `*.zip` — ou seja, qualquer binário compilado seria ignorado pelo git.
- **Ação tomada (2026-07-06):** `.gitignore` suavizado (não ignora mais formatos de build) e `.gitattributes` de LFS desativado → binários agora são objetos normais do git e **não se perdem** ao compilar. (Trade-off: repo maior; aceitável para não perder o binário real.)

## 6. O que já foi tentado (e falhou)

Abordagem anterior (a ser DESCARTADA/REFEITA):
- Kernel custom **6.12.35** com 52 drivers WiFi embutidos.
- initramfs **CPIO + xz** com BusyBox 1.37 + wpa_supplicant, firmware Broadcom integrado.
- Bootloaders **isolinux** (BIOS) + **GRUB standalone** (UEFI), ISO híbrida.
- Driver escolhido para a Broadcom: `brcmsmac`.

**Erro crítico nunca resolvido** (ver `wifi-boot/LOG_BOOT_2026-02-12.md`):
- `No working init found` → `Failed to execute /sbin/init (error -8)` = **ENOEXEC**.
- Causas diagnosticadas: confusão initrd CPIO vs EXT2; BusyBox dinâmico (kernel não achava libs no boot); `root=/dev/ram0` incorreto; possível incompatibilidade do kernel 6.12.35 com o initrd do FOG.
- **O BCM43228 nunca chegou a conectar no ADM-UFRB** — esse é o problema central em aberto.

## 7. O que existe de reutilizável

- `wifi-boot/INTELIGENCIA.md` — handshake PEAP/MSCHAPv2 e fluxo de boot bem detalhados (bom material de referência do protocolo).
- `wifi-boot/ANALISE_PROBLEMAS.md`, `TROUBLESHOOTING.md` — diagnóstico real dos erros.
- Scripts `rebuild-fog1-FIXED.sh`, `rebuild-fog2-FIXED.sh`, `create-iso-wifi.sh`, `build-initrd-wifi.sh`, `build-kernel-wifi.sh` — estrutura de build (dependem dos binários base que hoje estão como stubs LFS).
- `wifi-boot/fog-original/` — bzImage/init FOG originais (precisam ser recuperados: re-download ou `git lfs pull` após instalar git-lfs).

## 8. Decisão em curso: MUDAR lógica e metodologia

Deivison vai fornecer **novas metodologias** para a abordagem. O plano:
1. DevSan aplica as novas metodologias no repo `ideias-fog`.
2. Este arquivo `context/04-fog-wifi-boot.md` é a **fonte de contexto viva** para o Grok — será atualizado à medida que novos contextos/decisões surgirem na conversa.
3. Iteração contínua entre os dois repos: `ideias-fog` (execução/código) ↔ `for-grok` (contexto para o Grok).

**Princípio de validação nova:** desta vez, só considerar "feito" o que tiver **artefato real no disco** (ISO/kernel/initrd de verdade), não relatório. O Grok deve ajudar a stress-testar a nova lógica e apontar onde a abordagem anterior quebrava.

## 9. Estrutura do repo `ideias-fog`

```
ideias-fog/
├── README.md                      # status honesto (não funciona)
├── ENTREGA-FINAL-FOG-WIFI.md      # relatório FICTÍCIO de "sucesso" (ignorar)
├── LOG_BOOT_2026-02-12.md         # log de erros (No working init found)
├── wifi-boot/
│   ├── INTELIGENCIA.md            # handshake PEAP + fluxo (reutilizável)
│   ├── ANALISE_PROBLEMAS.md       # análise de bugs
│   ├── TROUBLESHOOTING.md         # debug
│   ├── rebuild-fog1-FIXED.sh      # build scripts v2
│   ├── create-iso-wifi.sh
│   ├── build-initrd-wifi.sh
│   ├── build-kernel-wifi.sh
│   └── fog-original/              # bzImage/init FOG (stubs LFS hoje)
└── logs/
```

## 10. O que discutir com o Grok (agenda da reformulação)

- Por que `brcmsmac` falha no BCM43228 com WPA2-Enterprise e se vale testar `wl` (proprietário) ou chipset USB alternativo (ex: Realtek RTL8188EU, conhecido por funcionar em initramfs).
- Formato correto de initramfs para o FOG (CPIO+xz vs EXT2) e o erro ENOEXEC -8.
- Estratégia de conexão 802.1X no initrd (wpa_supplicant vs iwd; como injetar credenciais de forma segura).
- Se vale construir sobre o kernel/init FOG originais (recuperados do LFS) em vez de kernel custom 6.12.35.
- Plano de validação em hardware real (Dell OptiPlex 7010) antes de declarar sucesso.

---

**Este arquivo é vivo:** a cada nova decisão/metodologia da conversa, DevSan atualiza as seções 8–10 e faz push para os raw links ficarem atuais.
