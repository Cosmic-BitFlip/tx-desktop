# Inventário do desktop atual — tx-home / mango (Termux, Moto G06)

Levantamento somente-leitura feito em 19/12/2026 sobre a sessão Wayland ativa e os
arquivos em `$HOME`, `$PREFIX/bin`, `$PREFIX/etc` e `$PREFIX/var`. Não altera nada.

**Legenda**

- **MANTER** — continua necessário na nova pilha (Noctalia + Umbriel), com adaptação indicada quando houver.
- **SUBSTITUIR** — sai da pilha atual e é trocado pelo recurso nativo indicado do Noctalia/Umbriel ou por pacote já existente no Termux.
- **REMOVER** — legado/backup/sobra sem uso na sessão atual; não há equivalente a portar.
- **Em uso** — comprovado por processo vivo, `ps`, chamada em script/QML ativo ou config carregada. "Sob demanda" = script/UI chamado só quando o usuário aciona.

**Ambiente observado na sessão ativa**

- `WAYLAND_DISPLAY=wayland-0`, `DISPLAY=:0`, `XDG_RUNTIME_DIR=$PREFIX/tmp`, `TMPDIR=$PREFIX/tmp`.
- `PULSE_SERVER=127.0.0.1`, `GALLIUM_DRIVER=virpipe`, `WLR_BACKENDS=txwl` (compositor),
  `WLR_LIBINPUT_NO_DEVICES=1`, `DBUS_SESSION_BUS_ADDRESS=unix:path=$HOME/.cache/tx-bus`.
- `MANGO_INSTANCE_SIGNATURE=$PREFIX/tmp/mango-<pid>.sock`.
- `~/.tx-home/session` contém `wayland` (o app tx-home abre a tela Wayland nativa, não o X11).
- Não há `systemd`, `logind`, system bus, `i3`, `picom`, `dunst`, `svkbd`, `hsetroot` nem `xrdb` rodando.
- `~/.config/autostart` e `~/.config/gtk-3.0` estão vazios. `~/.termux/termux.properties` não tem nenhuma opção ativa (tudo comentado).

---

## 1. Processos, daemons e serviços

| Componente / processo | O que faz | Em uso? (evidência) | Classificação | Substituto / observação |
|---|---|---|---|---|
| App Android **tx-home** (host Wayland `WaylandActivity`) | Tela nativa que hospeda o compositor via `$PREFIX/tmp/txwl.sock`; grava `~/.tx-home/session`; expõe FIFOs `$PREFIX/var/run/tx-home/{prefs,control.fifo,touchbridge.fifo,gesture.fifo,surface}` | Sim — socket `txwl.sock` e FIFOs são consumidos por mango/tx-ctl/tx-pref | **MANTER** | Camada Android; Noctalia/Umbriel não têm equivalente. O backend do Umbriel precisa ser adaptado a esse host (PLAN §4.1/§6). |
| **txd** 0.1.0 (`$PREFIX/bin/txd`, pid 7686) | Traduz APIs Android em arquivos sob `$PREFIX/var/android/` (sensores, áudio, câmera, clipboard, wifi, SMS, chamadas, TTS, lanterna, backlight...); socket `.txd.sock`; `txd status`: uptime, lazy 20, sinks 16 | Sim — filho de `com.termux`; `tx-ctl` usa `$PREFIX/var/android/audio/music` | **MANTER** | Ponte Android sem equivalente em Noctalia/Umbriel. `txd` não é pacote dpkg (binário avulso NDK). |
| **txwl-bridge** (`$PREFIX/bin/txwl-bridge`) | Ponte cliente Wayland ↔ host `txwl` com `AHardwareBuffer_sendHandleToUnixSocket`, screencopy e virtual pointer (strings do binário) | Sob demanda — não estava na lista de processos; é usado pela pilha de GPU/host `txwl` | **MANTER** | Infra Android/Wayland; não vem do Noctalia/Umbriel. |
| **mango** (`$PREFIX/lib/mango-termux/mango`, pid 11611) | Compositor Wayland (fork `mango-termux`, wlroots com patch Mali; backend `txwl`, GPU AHB, `LD_PRELOAD` shim) | Sim — processo raiz da sessão; config `~/.config/mango/config.conf`; IPC `mmsg` | **SUBSTITUIR** | **Umbriel** (compositor). Lacunas: backend `txwl`/`termuxgui` em vez de DRM, wlroots do Termux sem `have_drm_backend/have_libinput_backend/have_session`, libinput ≥1.29 ausente (PLAN §4–6). |
| **virgl_test_server_android** (`$PREFIX/libexec/virglrenderer/virgl_test_server`, pid 11670) | Servidor VirGL para o renderizador GL (`GALLIUM_DRIVER=virpipe`) iniciado por `exec_once=virgl_test_server_android` e por `mango-gpu`/`.tx-start.sh` | Sim — filho do mango | **MANTER** | Dependência de runtime da GPU/compositor atual; revalidar no bring-up do Umbriel com EGL/AHB. Não há equivalente Noctalia/Umbriel. |
| **tx-supervise** (`~/.local/bin/tx-supervise`, pid 11618) | Watchdog: grava crash/backoff em `~/.cache/tx/{crash,supervisor.log,safe}`, reinicia mango, quickshell, tx-clip, wvkbd e pulseaudio; modo seguro (`~/.cache/tx/safe`, `TX_SAFE=1`) sobe só barra mínima | Sim — supervisor ativo; `supervise.pid`/lock em `~/.tx-home` | **MANTER** (adaptar) | Não há watchdog nativo em Noctalia/Umbriel; trocar checagens `mmsg`/`quickshell ipc`/`mango` por IPC do Umbriel (`umbriel`/`UMBRIEL_SOCKET`) e `noctalia msg`; manter backoff/modo seguro. |
| **`tx-ctl boot` / `bar_start` / `kbd_start`** (2 shells bash + `notif-mirror`) | Orquestração da sessão: garante `dbus-daemon` em `~/.cache/tx-bus`, pulseaudio TCP, `quickshell -c tx`, `tx-tema gen`, `tx-visual apply`, `notif-mirror`, `tx-clip watch`, `pulseaudio`; iniciado por `exec_once=tx-ctl boot` do mango | Sim — processos filhos ativos | **SUBSTITUIR** | Script de sessão próprio para **Umbriel + Noctalia** (sem systemd; exportar `WAYLAND_DISPLAY`, `UMBRIEL_SOCKET`, `XDG_CURRENT_DESKTOP`, `XDG_RUNTIME_DIR`) + watchdog adaptado. Partes de Android (notif-mirror, tx-clip, tx-pref) e o barramento D-Bus continuam como MANTER. |
| **quickshell -c tx** 0.3.2 (pid 11687) | Shell/UI atual em QML (`~/.config/quickshell/tx/`): barra layer-shell, fundo, painel, menu de apps, visão de janelas, notificações, tema/visual | Sim — carrega `shell.qml` | **SUBSTITUIR** | **Noctalia** (shell C++), integrado ao **Umbriel** via IPC JSONL (`UMBRIEL_SOCKET`) e `ext-workspace`/foreign-toplevel/layer-shell (PLAN §3.2). |
| **tx-ctl orientwatch** + **inotifywait** (pid 20493) | Lê `$PREFIX/var/run/tx-home/surface`; quando o app gira, iguala o output via `wlr-randr`/`mmsg` (`outsync`) e reaplica wallpaper (`wallset`) | Sim — processo ativo | **MANTER** (adaptar) | Bridge de orientação do app tx-home. No Umbriel deve virar reação a eventos de output/backend `txwl` (gap de integração; Noctalia/Umbriel sozinhos não leem o FIFO/surface do app). |
| **tx-ctl gesturewatch** | Lê bloqueado o FIFO `$PREFIX/var/run/tx-home/gesture.fifo` (gestos de 3 dedos do app) e executa a ação configurada em `tx-visual get g_<dir>` via `gacao` | Sim — processo ativo | **MANTER** (adaptar) | Não há leitura nativa desse FIFO no Noctalia/Umbriel; manter ponte e traduzir ações para IPC do Umbriel / `noctalia msg` (ver §5). |
| **notif-mirror** (filho de `tx-ctl boot`) | A cada 10 s lê `termux-notification-list` e reenvia como `notify-send -a <app>` para o D-Bus de sessão, deduplicando em `~/.cache/tx/notif-seen` | Sim — processo ativo | **MANTER** (adaptar) | **UI/histórico/DND** → Noctalia (serviço de notificações no D-Bus de sessão); a origem Android (Termux:API) não tem equivalente e continua pelo espelho. Requisitos: Termux:API + acesso a notificações; Noctalia como dono de `org.freedesktop.Notifications`. |
| **tx-clip watch** + `wl-paste --watch` + `wl-copy` | Sincroniza clipboard Android (`termux-clipboard-get/set`) com o clipboard Wayland (`wl-copy`/`wl-paste`); estado em `~/.cache/tx/{clip.last,clip.log,run,watch.pid}` | Sim — processos ativos | **SUBSTITUIR** (UI) / **MANTER** bridge | UI/histórico do clipboard → Noctalia (ext/wlr-data-control). A sincronização com o Android continua via script `tx-clip` + Termux:API. Obs.: `wl-copy`/`wl-paste` existem em `$PREFIX/bin`, mas `dpkg-query` não identificou o pacote `wl-clipboard` como instalado. |
| **pulseaudio -D --exit-idle-time=-1 --load=module-native-protocol-tcp auth-ip-acl=127.0.0.1 auth-anonymous=1** (pid 11853) + `pactl` | Servidor de áudio PulseAudio em TCP local; usado por foot/apps, `tx-ctl vol`, `Midia.qml`/cava e heartbeat do supervisor | Sim — processo ativo; config/estado em `~/.config/pulse/` | **SUBSTITUIR** | **PipeWire 1.4.9 + WirePlumber 0.5.19** (já nos repositórios Termux, presentes no PLAN §1.3). Noctalia usa PipeWire para volume/áudio; sem user services systemd, subir manualmente no script de sessão. `pactl`/compatibilidade pulse pode continuar para apps antigos (validar). |
| **dbus-daemon --session --address=unix:path=$HOME/.cache/tx-bus --fork** | Barramento D-Bus de sessão privado do desktop (notificações, MPRIS, Noctalia via sdbus-c++) | Sim — processo ativo | **MANTER** | Necessário para o Noctalia (sdbus-c++); iniciar manualmente no script de sessão. **Não há system bus** (limitação para tray/polkit/BlueZ/secret service, PLAN §2.2). |
| **wvkbd-mobintl** (pid 30144) | Teclado virtual Wayland (cópia patcheada do wvkbd com fonte/cores do tema; args `-H 590 -L 259 ... --bg 232136 ...` gerados por `tx-ctl kbd_args`/`tx-tema`) | Sim — processo vivo (pode ficar escondido); controlado por `tx-ctl kbd/kbdshow/kbdhide/kbdreload` | **MANTER** | Não há teclado virtual pronto no Noctalia/Umbriel; lacuna de compositor (virtual-keyboard/input-method) e de UI. Cores continuam a cargo do gerador de tema adaptado. |
| **Xwayland :0 -rootless** (pid 11672) | Servidor X11 sem raiz para apps X11 dentro do Wayland | Sim — sob demanda do compositor | **MANTER** | Pacote Xwayland do Termux; continua necessário para apps X11 (Firefox X11, etc.). |
| **gvfsd** / **gvfsd-metadata** (pids 32700 / 904) | Daemons GIO/GVFS disparados por apps GTK/GIO (metadados, lixeira, montagem) | Sim — ativos, mas são do ambiente GIO | **MANTER** | Pacote gvfs do Termux; não é específico do shell/compositor. |
| **GDBus/MPRIS/Notification server do Quickshell** | O Quickshell expõe D-Bus (`quickshell` em `$DBUS_SESSION_BUS_ADDRESS`), recebe notificações/MPRIS para a UI | Sim enquanto shell | **SUBSTITUIR** | Noctalia passa a prover serviço de notificações, MPRIS e OSD no D-Bus de sessão. |
| **systemd / logind / system bus / NetworkManager / BlueZ** | Não existem no Termux/Moto G06 | Ausentes | — | Lacuna conhecida: Noctalia degrada (tray/MPRIS/notificações/Secret Service/Bluetooth/polkit/sleep desligados; sdbus-c++ obrigatório no build; PAM/polkit ausentes; libsecret/libsodium linkados). Umbriel opera com `-Dinit=none`. Ver PLAN §2. |

---

## 2. Scripts executáveis

### 2.1 `~/.local/bin`

| Script | Função | Em uso? | Classificação | Substituto / observação |
|---|---|---|---|---|
| `tx-ctl` | Backend central em bash: `boot`, `bar_start`, `kbd_start`, `vol/volstep/bri/torch/touchmode`, `bat/sys/weather/toggles/wifi`, `orient/orientwatch/wallset/wallnext/wallcache/wallposter/wallanim/wallsearch/walldl`, `apps/launch`, `kbd/kbdshow/kbdhide/kbdreload`, `closeall/reload`, `tags/view/dispatch/clients/focusedid/curtag/close/focus/wsrel/gmove/gclose/overview/gacao/gesturewatch`, `supervised`; fala `mmsg`, `quickshell ipc`, `termux-*`, `wlr-randr`, `inotifywait`, `ffmpeg`, `curl`/`wget` | Sim (chamado por compositor, Quickshell, atalhos e supervisor) | **SUBSTITUIR** (dividir) | Compositor/janelas/workspaces/overview → IPC nativo do **Umbriel** (ações/eventos JSONL); barra/painel/notificações/tema/wallpaper/mídia → **Noctalia**; sobras Android/Termux (torch, touchmode, apps Android, wallhaven, wallpaper por orientação, wifi/weather via Termux:API) → scripts mantidos/adaptados. |
| `tx-visual` | Gera `~/.cache/tx/mango-visual.conf` (Wayland) ou `picom.conf`+`i3-visual` (X11) a partir de `~/.config/tx/visual` + defaults; gerencia presets em `~/.config/tx/presets` (`list/save/load/del`); `apply`/defaults chamam `tx-tema gen` | Sim (boot, UI de Configurações, gestos) | **SUBSTITUIR** | Aparência/efeitos/animação do **Umbriel** (config TOML: cores, bordas, gaps, sombras, blur/efeitos, curvas/duração, opacidade) + preferências de barra/painel do **Noctalia**. Presets unificados de shell+compositor: lacuna (Umbriel tem presets de efeitos; não equivalentes completos). |
| `tx-tema` | Lê os 36 arquivos `.theme` (12 famílias) de `~/.config/themes/`; gera `~/.cache/tx/{tema,tema.json,Xtema,foot.ini,mango-cores.conf,i3-cores}`; aplica via `mmsg dispatch reload_config`, `quickshell ipc -c tx call panel tema`, `tx-ctl kbdreload`; comandos `list/set/gen` | Sim (boot e Configurações › Tema) | **SUBSTITUIR** | **Theming do Noctalia** (tema/paleta) + cores/bordas do **Umbriel** (`appearance`). Lacuna: converter os 36 `.theme` para o formato do Noctalia e regenerar cores do foot/wvkbd; `Xtema`/`i3-cores` são saída X11 (REMOVER). |
| `tx-wayland` | Inicia o mango com GPU AHB: cria/sobe `dbus-daemon` em `~/.cache/tx-bus`, grava `~/.tx-home/session=wayland`, espera o socket do host `$PREFIX/tmp/txwl.sock` (até `TXWAIT_SECS=120`), limpa sockets velhos, executa `mango-gpu`, sobe `tx-supervise`, espera socket IPC do mango; opções `--stop/--restart` | Sim (foi o iniciador da sessão atual; não fica rodando) | **SUBSTITUIR** | Script de sessão **Umbriel + Noctalia** reutilizando a espera pelo host `txwl.sock` e o `dbus-daemon` de sessão; semeia variáveis do Umbriel (`UMBRIEL_SOCKET`, `XDG_CURRENT_DESKTOP=umbriel`, `WAYLAND_DISPLAY`). |
| `mango-gpu` | Sobe mango com GPU via Android (`MANGO_TERMUX_RENDERER=ahb`, `LD_PRELOAD` shim, `WLR_BACKENDS=txwl`), limpa `shim.ok`/`direct.fail`, registra log em `~/.tx-home/wayland.log` | Sim (invocado por `tx-wayland`; não fica rodando) | **SUBSTITUIR** | Arranque do **Umbriel** com o patch de GPU do mango/AHB; manter a lógica de espera do host e limpeza de sockets. |
| `tx-supervise` | Ver §1 | Sim | **MANTER** (adaptar) | Ver §1. |
| `notif-mirror` | Ver §1 | Sim | **MANTER** (adaptar) | Ver §1. |
| `tx-clip` | Comandos `in/out/watch/env/diag`: sincroniza clipboard Android ↔ Wayland; `watch` roda loop com `wl-paste --watch ... out`; estado em `~/.cache/tx/` | Sim (`tx-clip watch` + `wl-paste --watch tx-clip out`) | **MANTER** (bridge) | UI/histórico → Noctalia; script de sincronização Android permanece. |
| `tx-firefox` | Aplica o bloco de toque de `~/.config/tx/firefox-user.js` no `user.js` dos perfis Firefox existentes (marcador próprio, substitui bloco) | Sob demanda | **MANTER** | Configuração de app externo (Firefox); sem equivalente Noctalia/Umbriel. |
| `tx-cursor` | Gera tema de cursor Xcursor Rose Pine em `~/.local/share/icons/tx-cursor` | Sob demanda (tema referenciado em `cursor_theme=tx-cursor` no mango) | **MANTER** | Tema Xcursor funciona em Wayland (Umbriel exporta `XCURSOR_THEME`/`XCURSOR_SIZE`); útil manter. |
| `tx-pref` | `chave=valor`, `--get`, `--list`: fala com o app tx-home via `$PREFIX/var/run/tx-home/{prefs,control.fifo}`; chaves: `touchMode` (direct/trackpad/simulated/next), `dragScroll`, `volumeKeys` (compositor/android), `backKey` (keyboard/compositor/android), `clipboardSync`, `debug`, `fullscreen`, `gestures` (on/off) | Sim (usado pelo app/scripts; `tx-ctl toggles` lê `prefs`) | **MANTER** | Contrato com o app Android tx-home; sem equivalente Noctalia/Umbriel. |
| `tx-diag` | Diagnóstico: coleta estado/logs e copia resumo via `termux-clipboard-set` | Sob demanda | **MANTER** (adaptar) | Manter diagnóstico; atualizar caminhos/processos para Umbriel/Noctalia. |
| `tx-doctor` | Checagem de saúde (processos, arquivos, sockets, configs em `~/.cache/tx`, `~/.tx-home`, `$PREFIX/var/run/tx-home`) | Sob demanda | **MANTER** (adaptar) | Trocar checagens de `quickshell`/`mmsg`/`mango` por `umbriel`/`noctalia` (Umbriel expõe diagnósticos de config; ver `umbriel` docs configuration.md). |
| `tx-gpu` | `show`: imprime `ahb`; `on|off|toggle`: compatibilidade (sempre `ahb`); no-op na prática | Sim apenas pela página Sessão do QML | **REMOVER** | No-op de compatibilidade do shell antigo; a UI Sessão será substituída; se precisar de info de renderizador, usar diagnóstico do Umbriel. |
| `tx-kbdfix` | No-op X11 (reposicionava painéis acima do svkbd; agora só `sys.exit(0)`) | Não | **REMOVER** | Legado X11/svkbd; não há painéis X11 no Wayland. |
| `tx-teste` | Sobe UI de um repo alternativo via Quickshell para testes; `fim` encerra | Sob demanda (desenvolvimento) | **REMOVER** | Ferramenta de teste do shell QML antigo; não se aplica ao Noctalia. |
| `tx-touch-log` | Lê `$PREFIX/var/run/tx-home/touchbridge.fifo` e imprime eventos de toque | Sob demanda (diagnóstico) | **MANTER** | Útil para validar toque/bridge no bring-up do backend novo. |
| `tx-ctl.bak` | Backup antigo do `tx-ctl` | Não | **REMOVER** | Sobra; versão atual é `tx-ctl`. |

### 2.2 `$PREFIX/bin`, `$PREFIX/etc` e scripts de shell

| Item | Função | Em uso? | Classificação | Observação |
|---|---|---|---|---|
| `$PREFIX/bin/mmsg` | Wrapper `LD_LIBRARY_PATH=$PREFIX/lib/mango-termux mmsg "$@"` (IPC do mango) | Sim (`tx-ctl`, binds, supervisor) | **SUBSTITUIR** | **CLI IPC do Umbriel** (`umbriel`, socket `$XDG_RUNTIME_DIR/umbriel-$WAYLAND_DISPLAY.sock`, PLAN §3.1). |
| `$PREFIX/bin/mango-gpu` → `~/.local/bin/mango-gpu` | Symlink do lançador GPU | Sim | **SUBSTITUIR** | Ver `mango-gpu`. |
| `$PREFIX/bin/mango` (ELF NDK r30), `mango-wl` (script: `LD_PRELOAD=libtermux-gui-c.so`, `WLR_BACKENDS=tgui`, `WLR_RENDERER=vulkan`), `mango-termux`, `mangonag`, `mango.bak` | Binários/launchers alternativos do compositor mango; em execução está `$PREFIX/lib/mango-termux/mango` | Não (não são os processos ativos) | **REMOVER** | Duplicatas/backups do compositor atual; validar antes de apagar (`mango-wl` usa backend `tgui`/Vulkan e `libtermux-gui-c.so`, não a pilha ativa `txwl`/AHB). |
| `$PREFIX/bin/tx-home-setup` | Setup inicial (legado X11): instala `x11-repo`, `xkeyboard-config`, `dbus`, `pulseaudio`; pergunta por XFCE/openbox+xterm; `termux-setup-storage`; copia `tx-start.sh`; cria `~/.tx-home/setup-done` | Não — `setup-done` já existe; hook de profile não roda mais | **REMOVER** | Fluxo X11 antigo. Se precisar de setup novo, criar script de sessão Wayland/Umbriel/Noctalia. |
| `$PREFIX/etc/profile.d/tx-home.sh` | Hook de shell interativo que chama `tx-home-setup` se faltar `~/.tx-home/setup-done` | Não (setup-done existe) | **REMOVER** | Ver acima. |
| `$PREFIX/share/tx-home/tx-start.sh` | Cópia-fonte do script X11 antigo (termux-x11, i3, virgl) usada por `tx-home-setup` | Não | **REMOVER** | Legado X11. |
| `~/.tx-start.sh` | Script X11 antigo (sobe termux-x11 + i3; chama `tx-ctl boot` no X11; GPU VirGL) | Não (sessão é Wayland) | **REMOVER** | Legado X11; comentário no próprio arquivo diz que no Wayland não roda. |
| `~/.bashrc`, `~/.profile`, `~/.zshrc` | Hook `[ -x ~/.local/bin/tx-wayland-init ] && tx-wayland-init` | Não — `tx-wayland-init` **não existe** (3 ocorrências mortas) | **REMOVER** (as linhas) | Remover hooks mortos; substituir por arranque explícito/novo script de sessão no port. |
| `$PREFIX/bin/tx-barra`, `tx-notifs`, `tx-wayland-init` | Symlinks quebrados para `~/.local/bin/...` inexistentes | Não | **REMOVER** | Restos de versões antigas. |
| `~/.config/autostart/` | Diretório vazio | — | **REMOVER** | Não há autostart. |
| `~/.config/gtk-3.0/` | Diretório vazio | — | **REMOVER** | Sem `settings.ini`. |
| `~/.termux/termux.properties` | Config do Termux sem opções ativas (todas comentadas) | Default | **REMOVER** (conteúdo inerte) | Nada do desktop depende dele; revisar se precisar de teclas extras do Termux. |

---

## 3. Configurações e dados do desktop

### 3.1 Configs ativas da pilha atual

| Arquivo | Função | Em uso? | Classificação | Substituto / lacuna |
|---|---|---|---|---|
| `~/.config/mango/config.conf` | Config do compositor: opacidades/foco, animações (abrir/fechar/mover/tag, curvas, durações), layouts/tags 1–9 (`tag_rule` tile), scroller, gaps/borda/cantos/sombras, regras de janela flutuante (diálogos/pavucontrol/galculator), env Wayland (`MOZ_ENABLE_WAYLAND`, `GDK_BACKEND=wayland`, `SDL_VIDEODRIVER=wayland`, `QT_QPA_PLATFORM=wayland`, `ELECTRON_OZONE_PLATFORM_HINT=auto`, `PULSE_SERVER`), `source_optional` de `mango-cores.conf`/`mango-visual.conf`, binds de teclado/mouse/axis/gestos, `exec_once=tx-ctl boot`, `exec_once=virgl_test_server_android`, `GALLIUM_DRIVER=virpipe` | Sim — lida pelo mango ativo | **SUBSTITUIR** | **Umbriel**: `config.toml` (keybinds/actions, aparência, animação/efeitos, gaps/bordas, regras de camada/janela, saída/DRM/backend). Mapear cada chave do mango para o equivalente; itens sem equivalente (ex.: `overcircle`, `toggleoverlay`, `mmsg`) viram lacuna/ação do Umbriel. |
| `~/.cache/tx/mango-cores.conf` | Cores geradas por `tx-tema` (tags, bordas, foco, urgente, root) | Sim — `source_optional` do config.conf | **SUBSTITUIR** | Cores do **Umbriel** (`appearance`) + **Noctalia** theming. |
| `~/.cache/tx/mango-visual.conf` | Ajustes visuais gerados por `tx-visual` (bordas, gaps, sombras, raio, animações, opacidade inativa, blur, curvas) carregados por `source_optional` | Sim | **SUBSTITUIR** | Config de efeitos/animação/aparência do **Umbriel**. Efeitos/blur dependem de EGL/GBM/AHB (PLAN §4). |
| `~/.config/tx/visual` | Estado atual dos ajustes de aparência: `c_dopen=200,c_close=disappear,c_open=slide-in,c_dclose=200,forma=medio,margem=14,cutout=90,i3_ext=14,c_raio=14,i3_borda=0,c_inativa=85,relogio=12h,pos=topo,fonte_pct=100,g_up=teclado,g_left=ws_prox,g_right=ws_ant,opac_apps=88,wpanim=1,wp_trans=fade,wp_pausa=0,blur=0,blur_cam=0` | Sim — lida por `tx-visual`, `Visual.qml`, `gesturewatch` | **SUBSTITUIR** | Preferências de aparência/barra/efeitos → **Noctalia** (config TOML) + **Umbriel** (efeitos/animação); `cutout=90` e layout retrato sem equivalente nativo (lacuna); ações de gesto (`g_up/g_left/g_right/g_down`) migram para config do shell/ponte. |
| `~/.config/tx/preferences.conf` | Conteúdo: `touch_mode=3,back_key_action=keyboard,volume_keys=compositor` | Não — nenhum script/config ativo referencia este arquivo; prefs atuais vivem no FIFO do app (`tx-pref`) | **REMOVER** | Legado; preferências correntes: `$PREFIX/var/run/tx-home/prefs` + `tx-pref`. |
| `~/.config/tx/todo` | Tarefas do shell (`0|texto` / `1|texto`) | Sim — lida/gravada por `shell.qml` (`Vista todo`) | **MANTER** (dados) | **Lacuna**: não há widget de tarefas nativo entre os widgets listados do Noctalia (clock, calendar, audio_visualizer, fancy_audio_visualizer, weather, media_player, button, sticker, label, volume, sysmon). Manter o arquivo/dados e recriar a UI como plugin/port ou remover se descartado. |
| `~/.config/tx/wall-v`, `~/.config/tx/wall-h` | Arquivos atuais de wallpaper por orientação | Sim — usados por `tx-ctl wallset/wallnext` | **SUBSTITUIR** | Estado de wallpaper do **Noctalia** (validar seleção por orientação/rotação). |
| `~/.config/tx/firefox-user.js` | Bloco de prefs de toque do Firefox (`pointer: coarse`, sem hover, menu por toque longo, pinch zoom, barras finas) aplicado por `tx-firefox` | Sob demanda | **MANTER** | App externo; sem equivalente Noctalia/Umbriel. |
| `~/.config/mango/config.conf.bak`, `.bak2` | Backups antigos do config do mango | Não | **REMOVER** | Sobras. |
| `~/.cache/tx/safe` | Marcador de modo seguro do `tx-supervise` | Ativo quando o supervisor entra em backoff | **MANTER** (adaptar) | Mecanismo do supervisor adaptado; sem equivalente nativo. |

### 3.2 Configs do Quickshell (`~/.config/quickshell/tx/`)

Todos os QML abaixo são **ativos** exceto `shell-x11.qml` (legado X11 explicitamente inativo no modo Wayland).

| Arquivo | Função | Em uso? | Classificação | Equivalente Noctalia/Umbriel / lacuna |
|---|---|---|---|---|
| `shell.qml` (1346 linhas) | Shell principal: `PanelWindow` da barra (`tx-bar`, layer Top, pílula única com recorte central de câmera), `PanelWindow` de fundo (`tx-fundo`, Background: imagem/vídeo/gif com transições e auto-troca), `PanelWindow` do painel (`tx-painel`, Overlay) com abas deslizáveis (ferramentas, clima/hora/data, mídia+cava, recursos), `Vista` de janela em foco, notificações, calendário, tarefas, configurações (busca + subpáginas), `PanelWindow` do menu de apps (`tx-apps`) e da visão de janelas (`tx-visao`), IpcHandler `vol` e `panel` (`visao`, `apps`, `config`, `tema`, `visuais`, `painel`, `notif`, `terminal`, `tarefas`, `teclado`, `toggleTouchMode`, `walltab`, `wall`), popup de volume | Sim | **SUBSTITUIR** | **Noctalia**: barra/painel/launcher/notificações/OSD/calendário/mídia/tema/configurações; **Umbriel**: workspace/janelas/overview/IPC. Lacunas: layout retrato 720x1640/recorte de câmera, tocha/modo de toque, tarefas, wallhaven, vídeo animado de wallpaper, gestos FIFO (ver §7). |
| `Catalogo.qml` | Metadados dos ajustes e busca sem acento; define as 11 páginas de Configurações (Tiling, Wallpaper, Sessão, Tema, Barra, Aparência, Animação, Compositor, Gestos, Notificações, Presets) e seus widgets (sliders/selects) | Sim — carregado por `shell.qml` | **SUBSTITUIR** | Configurações/pesquisa nativas do **Noctalia** + config do **Umbriel**; `wallhaven`/presets/ajustes Android ficam como lacuna ou plugin. |
| `Visual.qml` | Fonte única dos ajustes visuais (`~/.config/tx/visual`): lê defaults, `get/set`, animação, `recarregar`, `reset`, helpers de easing/duração | Sim | **SUBSTITUIR** | Config do **Noctalia** (aparência) + **Umbriel** (efeitos/animação). |
| `Tema.qml` | Lê `~/.cache/tx/tema.json`, expõe paleta (`base`, `text`, `overlay`, `foam`, `pine`, `love`, `muted`, etc.), `destaque(cor)` | Sim | **SUBSTITUIR** | **Theming nativo do Noctalia** (tema/cores) integrado à aparência do Umbriel. |
| `Notificacoes.qml` | Cartões de notificação sobrepostos (posição configurável, DND/silêncio, timeout, máximo), mantém lista em memória | Sim — carregado no painel | **SUBSTITUIR** | **Noctalia notifications** (cartões, histórico, DND, timeout). Origem Android segue via `notif-mirror` (MANTER adaptado). |
| `Midia.qml` | Player MPRIS + visualizador cava do PulseAudio (config `~/.config/cava/tx.conf`) na página Mídia | Sim — carregado quando o painel abre a página Mídia | **SUBSTITUIR** | **Noctalia** media widget + `audio_visualizer`/`fancy_audio_visualizer` (PipeWire). Requer D-Bus de sessão (MPRIS) e PipeWire/WirePlumber manuais; cava/PulseAudio saem. |
| `Apps.qml` | Lista/grid de apps lida dos `.desktop` (inclui `android-*.desktop` gerados) com busca e lançamento; usado na janela overlay `tx-apps` | Sim — carregado ao abrir o menu | **SUBSTITUIR** | **Launcher do Noctalia**. Lacuna a validar: lançamento das entradas Android (`Exec=android-launch ...`) e ícones; possivelmente precisará manter/ajustar as entradas `.desktop`. |
| `FundoVideo.qml` | Reprodução de wallpaper em vídeo (mp4/webm) via QtMultimedia/VideoOutput, com controle de pausa/mudo | Sim quando o wallpaper atual é vídeo/gif animado | **SUBSTITUIR** | **Wallpaper do Noctalia**. Lacuna: suporte a vídeo/GIF animado e pausa por bateria não confirmado no Noctalia; validar/portar como plugin se necessário. |
| `shell-x11.qml` (738 linhas) | Variante legada do shell para i3/X11 (painéis para termux-x11) | Não — inativa no modo Wayland | **REMOVER** | Legado X11. |

### 3.3 Demais configs e assets

| Item | Função | Em uso? | Classificação | Observação |
|---|---|---|---|---|
| `~/.config/themes/*/*.theme` (12 famílias, 36 arquivos: ayu, catppuccin, dracula, everforest, gruvbox, kanagawa, monokai, nord, one, rose-pine, solarized, tokyo-night) | Paletas usadas por `tx-tema` (list/set/gen) e pela UI Tema | Sim | **MANTER** (dados) | Coleção de paletas do usuário; mecanismo `tx-tema` é substituído pelo theming do Noctalia; converter/importar os temas ou recriar como temas do Noctalia. |
| `~/.config/foot/foot.ini` + `~/.cache/tx/foot.ini` | Config do terminal foot; o cache é gerado por `tx-tema` (cores/opacidade) e incluído pelo `foot.ini` | Sim (`foot` rodando, 2 instâncias) | **MANTER** (foot) | Terminal externo permanece; geração automática de cores por tema deve ser recriada para o tema do Noctalia (ou usar include gerado). |
| `~/.config/cava/config` + `~/.config/cava/tx.conf` | Config do cava (24 barras, raw, PulseAudio) usada por `Midia.qml` | Sim quando a página Mídia abre | **SUBSTITUIR** | Noctalia `audio_visualizer` nativo via PipeWire; cava deixa de ser necessário. |
| `~/.config/pulse/*` (cookie, `*-default-sink/source`, volumes, stream-volumes, card-database) | Estado/estatísticas do daemon PulseAudio | Sim | **SUBSTITUIR** | Estado do **PipeWire/WirePlumber** (gerido pelo WirePlumber). |
| `~/.config/rscam/config` + `~/.local/share/applications/rscam.desktop` | Config/entrada do app rscam (câmera) | App externo | **MANTER** | Não faz parte da shell; mantém entrada no launcher. |
| `~/.config/luciole/{config.toml,settings.toml}` | Config do gerenciador de arquivos Luciole (grid, hidden, ordenação; opacidade 0.68) | App externo (binário instalado; não rodando na fotografia) | **MANTER** | Configs do app; não dependem do shell. |
| `~/.config/mimeapps.list` | Associação `.apk` → Termux | Sim (resolver GIO/Android) | **MANTER** | Genérico do ambiente; sem equivalente Noctalia. |
| `~/.config/dconf/user` | Estado dconf de apps GTK/X11 | Não usado pela shell | **MANTER** | Pertence a apps externos GTK; revisar depois. |
| `~/.config/i3/config` | Config do i3 (legado X11) | Não — i3 não roda | **REMOVER** | Legado X11. |
| `~/.config/picom/picom.conf` | Config do compositor X11 picom | Não — picom não roda | **REMOVER** | Legado X11. |
| `~/.Xresources` | Recursos X11 (cores/fonte) | Não — sem `xrdb` rodando | **REMOVER** | Legado X11. |
| `~/.config/xfce4/`, `~/.config/Thunar/` | Configs de apps XFCE/Thunar do setup X11 antigo | Não (apps não ativos na sessão) | **REMOVER** | Se Thunar for mantido como app, migrar depois; não pertencem à pilha Wayland. |
| `~/.config/wallpaper` (jpg), `~/.config/wallpaper-land` (jpg grande) | Wallpapers avulsos antigos | Não referenciados pela pilha Wayland (o seletor usa `wallpapers-v`/`wallpapers-h`) | **REMOVER** | Sobras da fase X11; mover para as pastas de wallpapers se quiser preservar. |
| `~/.config/wallpapers-v/` (9 arquivos: jpg/png/gif/mp4) e `~/.config/wallpapers-h/` (3: jpg/png/gif) | Biblioteca de wallpapers retrato/paisagem usada pelo seletor e `tx-ctl wallset/wallnext/wallsearch/walldl` | Sim | **MANTER** (assets) | Apontar o gerenciador de wallpaper do Noctalia para essas pastas/importar; manter script wallhaven (lacuna). |
| `~/.local/share/applications/android-*.desktop` (61) + `~/.local/share/icons/hicolor/128x128/apps/android-*.png` (61) | Entradas `.desktop` e ícones gerados dos apps Android instalados (`Exec=android-launch <pacote>`, `X-Android-Package=...`), usados pelo menu de apps | Sim (launcher) | **MANTER** (dados) | Alimentam o launcher do Noctalia se ele ler `~/.local/share/applications`; validar `Exec=android-launch`. O gerador dessas entradas não foi encontrado em `~/.local/bin`/`share/tx-home` (provavelmente parte do app/extensão). |
| `~/.local/share/icons/tx-cursor` | Tema de cursor gerado por `tx-cursor` | Sim (referenciado por `cursor_theme=tx-cursor`) | **MANTER** | Compatível com Wayland. |
| `~/.config/tx-home/gestures/example.sh`, `~/.local/share/tx-home/example.sh` | Exemplos de leitura de `touchbridge.fifo` | Não | **REMOVER** | Amostras duplicadas; documentação equivalente em `dotfiles-termux/docs/TOUCH-BRIDGE.md`. |
| `~/.termux/termux.properties` | Ver §2.2 | — | **REMOVER** | — |

### 3.4 Estado e caches (`~/.cache/tx`, `~/.tx-home`, `$PREFIX/var/run/tx-home`, `$PREFIX/var/android`)

| Item | Função | Em uso? | Classificação | Observação |
|---|---|---|---|---|
| `~/.cache/tx/{tema,tema.json,Xtema,foot.ini,mango-cores.conf,mango-visual.conf,i3-cores,i3-visual}` | Artefatos gerados por `tx-tema`/`tx-visual` | Sim (Wayland usa `tema*`, `foot.ini`, `mango-*`; `Xtema`/`i3-*` são saída X11) | **SUBSTITUIR** | Estado/cache do Noctalia/Umbriel (`$XDG_CACHE_HOME/noctalia`, `~/.cache/umbriel/umbriel.log`, estado do Noctalia em `$XDG_STATE_HOME/noctalia` ou `$NOCTALIA_STATE_HOME/noctalia`). |
| `~/.cache/tx/{apps.all,recent,notif-seen,wallpaper,wallthumb,screen,kbd,kbd.started,run,watch.pid,clip.last,clip.log,bat,bri,wifi,wth,orient.log,supervisor.log,restart.log,apply.log,run.log,crash/,wall/,thumbs/}` | Caches/estado/logs de `tx-ctl`, `tx-visual`, `tx-clip`, `notif-mirror`, supervisor e orientação | Sim | **SUBSTITUIR** | Caches equivalentes do Noctalia/Umbriel; manter apenas os usados por bridges Android adaptadas (`notif-seen`, `clip.*`, `wallpaper` se o script de wallpaper continuar). |
| `~/.cache/tx/{backup/,tx-entrega,tx-entrega2..tx-entrega10,full.qml,cards.py,cores.py,qs-old.log,qs-test.log,i3-cores,i3-visual,wlc,wlc.log,apk.path,apk.sha}` | Sobras de entregas/versões antigas, scripts QML antigos, logs de teste, saída X11 | Não | **REMOVER** | Lixo/legado; sem referência na pilha ativa. |
| `~/.tx-home/session` | Contém `wayland`; o app tx-home lê para escolher a tela | Sim | **MANTER** | Contrato com o app Android; a nova sessão deve continuar gravando `wayland`. |
| `~/.tx-home/{setup-done,i3.log,pulse.log,x11.log,qs2.log,virgl.log}` | Marca do setup legado e logs antigos | Não | **REMOVER** | Legado X11/setup. |
| `~/.tx-home/{wayland.log,start.log,qs.log,dispatch.log,supervise.pid,supervise.lock,wayland.lock,qt.diverge}` | Estado/logs da sessão atual (mango, boot, Quickshell, dispatch do mmsg, supervisor) | Sim | **SUBSTITUIR** | Logs/estado serão do Umbriel/Noctalia; adaptar caminhos no supervisor/scripts. |
| `~/.tx-home/wayland-stopped` | Marcador criado por `tx-wayland --stop` para o supervisor não ressuscitar o mango | Sob demanda | **MANTER** (adaptar) | Mecanismo de parada intencional do supervisor adaptado. |
| `$PREFIX/var/run/tx-home/{prefs,control.fifo,touchbridge.fifo,gesture.fifo,surface,shim.ok,direct.fail}` | Contrato runtime com o app tx-home: preferências, controle de opções, eventos de toque, gestos de 3 dedos, tamanho da surface e flags de shim/direct | Sim | **MANTER** | Pontes Android; `prefs`/`control.fifo` via `tx-pref`; `touchbridge.fifo`/`gesture.fifo` consumidos por scripts/ponte; `surface` por `orientwatch`. Sem equivalente Noctalia/Umbriel. |
| `$PREFIX/tmp/txwl.sock` | Socket do host Wayland do app tx-home | Sim | **MANTER** (adaptar backend) | Contrato obrigatório do backend `txwl`; o Umbriel precisará falar com esse host (PLAN §4.1/§6). |
| `$PREFIX/var/android/` (README, `.txd.sock`, `.txd.log`, `.awake`; diretórios `audio/`, `backlight/`, `call/`, `calllog/`, `camera/`, `clipboard/`, `contacts/`, `download/`, `infrared/`, `leds/`, `location/`, `media/`, `mic/`, `net/`, `notify/`, `power_supply/`, `sensors/`, `sms/`, `telephony/`, `tts/`, `usb/`, `vibrator/`, `wallpaper/`, `share/` etc.) | Interface de arquivos do `txd` para funções Android. Leitura: `clipboard/get`, `location/{json,latitude,longitude,altitude,accuracy}`, `telephony/{deviceinfo,cellinfo}`, `audio/volume_json`, `contacts/list`, `sms/inbox`, `calllog/list`, `notify/list`, `camera/info`, `net/wifi/scan`, `tts/engines`, `usb/list`, `media/info`, `infrared/frequencies`, `sensors/list`, `sensors/<nome>`, `power_supply/*`, `net/wifi/{ssid,bssid,ip,rssi,link_speed_mbps,frequency_mhz,mac,state,json}`, `audio/<stream>/max_volume`. Escrita: `vibrator/vibrate`, `notify/{toast,post}`, `tts/speak`, `clipboard/set`, `sms/send`, `call/dial`, `net/wifi/enable`, `camera/{photo,photo_front}`, `media/{play,control}`, `mic/record`, `wallpaper/set`, `share/file`, `download/url`, `backlight/screen/brightness`, `leds/torch/brightness`, `audio/<stream>/volume`. Controle: `txd status|ping|stop` | Sim | **MANTER** | Interface Android do txd; não há equivalente em Noctalia/Umbriel. Contém dados sensíveis (SMS/contatos/localização); manter permissões restritas. |

---

## 4. Widgets e interface (QML atual) → equivalência

| Recurso atual | O que faz | Em uso? | Classificação | Equivalente Noctalia/Umbriel / lacuna |
|---|---|---|---|---|
| Barra principal (`tx-bar`, `shell.qml:405+`) | Pílula no topo/base com itens à esquerda/direita configuráveis (`esq_itens`/`dir_itens`): ícone do menu de apps (glifo configurável), workspaces (ativos/ocupados), relógio (12h/24h/segundos), clima, bateria, wifi, volume, teclado, notificações, configurações; espaço central reservado para o recorte da câmera (`cutout=90`); altura/ícone/escala/fonte (`JetBrainsMono Nerd Font`) | Sempre | **SUBSTITUIR** | **Barra do Noctalia** (widgets nativos e ordenação: launcher, clock, weather, battery, volume, media, taskbar, settings, sysmon etc.). Lacunas: recorte de câmera/posicionamento em retrato 720x1640; itens Android (tocha? não está na barra; teclado wvkbd, wifi via Termux:API). |
| Fundo / wallpaper layer (`tx-fundo`, `FundoVideo.qml`) | Imagem estática, gif/apng/webp animado ou vídeo (mp4/webm) com transições (fade/zoom/deslizar), pausa com painel aberto, troca automática por timer (`wp_auto`), leitura do marcador `~/.cache/tx/wallpaper` | Sempre | **SUBSTITUIR** | **Wallpaper do Noctalia** (imagem). Lacuna: animação/vídeo e troca automática/rotação por orientação precisam de validação/plugin. |
| Página Ferramentas do painel (`paginas` índice 0) | Sliders de volume e brilho, cartão de Wi-Fi (SSID/sinal/velocidade/5G) que abre o painel de internet do Android, toggles: lanterna (tocha), modo de toque (direct/trackpad/simulated), não perturbar (DND), abrir foot, abrir Configurações | Ao abrir o painel | **SUBSTITUIR** | **Control center do Noctalia** (sliders de volume/brilho, atalhos, DND, media). Lacunas: tocha (Android `termux-torch`/txd), modo de toque, cartão Wi-Fi/Android settings, abrir foot (pode ser launcher). |
| Página Clima/Hora/Data (índice 1) | Relógio grande, data pt_BR, clima/temperatura/vento/umidade | Ao abrir o painel | **SUBSTITUIR** | Widgets **clock/weather** do Noctalia (+ calendário). |
| Página Mídia + cava (índice 2, `Midia.qml`) | Player MPRIS (título/artista/controles) + visualizador de áudio via cava/PulseAudio | Ao abrir a página | **SUBSTITUIR** | **Noctalia** media widget + audio_visualizer (PipeWire). |
| Página Recursos (índice 3) | Bateria %, RAM %, disco % | Ao abrir a página | **SUBSTITUIR** | Widget **sysmon** do Noctalia; bateria precisa de provedor (Termux:API/txd) já que não há UPower/logind. |
| Popup de volume (`volVisivel`, IPC `vol.mostrar`) | OSD sob a barra quando `tx-ctl volstep` é chamado pelas teclas de volume | Sob demanda | **SUBSTITUIR** | **OSD do Noctalia** (volume/brilho) com backend PipeWire; teclas de volume via binds do Umbriel/Noctalia. |
| Cartões de notificação (`Notificacoes.qml`) | Cartões temporários de notificações com silêncio/DND, posição (esquerda/centro/direita), timeout e máximo; alinhados à barra | Sempre que há notificação | **SUBSTITUIR** | **Notificações do Noctalia** (cartões/histórico/DND). Origem Android `notif-mirror` mantida. |
| Vista "janela em foco" | Botões para layout (tile/scroller/grid/monocle), alternar flutuante, fullscreen, enviar para workspace 1–4, fechar janela | Sob demanda | **SUBSTITUIR** | Ações/IPC do **Umbriel** (layouts, `window-toggle-floating`, `window-toggle-fullscreen`, mover workspace, `window-close`) e UI do Noctalia; validar mapeamento dos nomes de layout. |
| Vista Notificações (sino) | Lista reversa de notificações, alternar DND, limpar tudo, fechar ao tocar | Ao tocar no sino | **SUBSTITUIR** | **Noctalia notifications** (centro/histórico). |
| Vista Calendário | Grade mensal pt_BR, navegação de meses, dia atual destacado, botão/contador de tarefas pendentes | Ao tocar no relógio | **SUBSTITUIR** | Widget **calendar** do Noctalia (klocal? local/CalDAV via libical; PLAN §2.2). Integração com contador de tarefas: lacuna (ver Tarefas). |
| Vista Tarefas | Adicionar (`entTodo`, Enter), marcar/desmarcar, limpar (com confirmação em dois toques quando tudo), persistência em `~/.config/tx/todo` | Ao abrir pelo calendário | **MANTER** (dados) | Sem widget de tarefas nativo no Noctalia; recriar como plugin/port ou descartar (lacuna). |
| Vista Configurações | Menu com busca de ajustes (`Catalogo.buscar`) + 11 subpáginas: Tiling (layout/gaps), Wallpaper (tiras `wallpapers-v/h`, miniaturas, busca Wallhaven, sortear), Sessão (abrir Termux, reiniciar barras, recarregar compositor, reiniciar tudo, fechar todas as janelas, GPU), Tema (famílias/variantes com cores), Barra (glifo do menu/colar/glifos, ordem/visibilidade de itens), Aparência (cores, opacidades, forma, margem, cutout, raio, fonte, blur, relógio, clima, bateria), Animação, Compositor (cantos, sombras, opacidade inativa, borda, gaps), Gestos, Notificações (urgentes, teste), Presets (salvar/aplicar/apagar) | Sob demanda | **SUBSTITUIR** | **Configurações do Noctalia** (shell/barra/painel/tema/wallpaper) + config do **Umbriel** (aparência/animação/efeitos/keybinds/layout). Lacunas: busca Wallhaven + download, presets completos de shell+compositor, ajustes Android (tocha, modo de toque), cutout/retrato, texto pt_BR das configurações (verificar tradução). |
| Menu de apps (`tx-apps` + `Apps.qml`) | Overlay em layer-shell com foco de teclado exclusivo; grid/lista de apps dos `.desktop` (incluindo 61 Android), busca e lançamento | Ao tocar no ícone do menu | **SUBSTITUIR** | **Launcher do Noctalia** (busca, grade, sidebar). Lacuna a validar: entradas `android-*.desktop`/`android-launch`, ícones e teclado virtual na busca. |
| Visão/troca de janelas (`tx-visao`) | Overlay com cards horizontais das janelas abertas (`tx-ctl clients`): ícone/nome, tocar = focar, arrastar para cima = fechar, X = fechar; tocar fora fecha | Sob demanda (gesto/overview/atalho) | **SUBSTITUIR** | **Overview do Umbriel** (`overview-toggle` via IPC) + window switcher do **Noctalia**. Lacunas: UI de cards com swipe-para-fechar/toque custom não é nativa; verificar gesto de toque. |
| Transição de tema (`veu`) | Cartão colorido cresce a partir do toque ao trocar de tema | Sob demanda | **REMOVER** | Efeito cosmético do QML antigo; theming do Noctalia não tem essa animação nativa. |
| Recorte de câmera / layout retrato (`cutout`, margem 14, pílula) | Barra em pílula com vão central para o furo da câmera em 720x1640 retrato | Sempre | **SUBSTITUIR** com lacuna | Sem correspondente nativo no Noctalia/Umbriel (defaults de barra/launcher pensados para telas largas; PLAN §5.1). Exigirá ajuste de `uiScale`/larguras e possivelmente patch de layout/cutout. |

---

## 5. Atalhos, binds, gestos e IPC

### 5.1 Binds do compositor (`~/.config/mango/config.conf`) — em uso pelo mango ativo

| Atalho | Ação mango | Equivalente Umbriel / observação |
|---|---|---|
| `SUPER+r` | `reload_config` | Umbriel: recarregar config (`config-reload`/IPC); ver docs de config (`runtime overrides`/`config-*`). |
| `SUPER+d` | `spawn_shell quickshell ipc -c tx call panel apps` | Abrir launcher do Noctalia (IPC `noctalia msg`/atalho nativo). |
| `SUPER+space`, `SUPER+Return` | `spawn foot` | `spawn foot` (Umbriel `[keybinds]`). |
| `SUPER+SHIFT+k` | `spawn_shell tx-ctl kbd` | Mostrar/ocultar wvkbd (ponte mantida; bind no Umbriel). |
| `XF86AudioRaiseVolume`/`LowerVolume` | `spawn_shell tx-ctl volstep ±1` | Ajuste de volume via PipeWire/Noctalia OSD; bind no Umbriel. |
| `SUPER+m` | `quit` | Ação de saída do Umbriel (`session-quit`/confirm). |
| `ALT+q` | `killclient` | `window-close` do Umbriel. |
| `SUPER+Tab` | `toggleworkspaceoverview all` | `overview-toggle` do Umbriel (validar escopo "all"). |
| `ALT+Tab` | `overcircle next` | Troca de foco/janela; verificar equivalente (não documentado com esse nome). |
| `ALT+setas` | `focusdir` | `window-focus-left/right/up/down` do Umbriel (`docs/user/keybinds.md`). |
| `SUPER+SHIFT+setas` | `move_client` | Ações de mover janela do Umbriel (validar nomes). |
| `SUPER+g` | `toggleglobal` | Sem equivalente confirmado (lacuna). |
| `ALT+\` | `togglefloating` | Ação de flutuar do Umbriel. |
| `ALT+a` | `togglemaximizescreen` | Maximizar (validar ação do Umbriel). |
| `ALT+f` / `ALT+SHIFT+f` | `togglefullscreen` / `togglefakefullscreen` | Fullscreen do Umbriel; fake-fullscreen validar. |
| `SUPER+i` / `SUPER+SHIFT+I` | `minimized` / `restore_minimized` | Minimizar janelas: verificar suporte/ação no Umbriel (lacuna possível). |
| `SUPER+o` | `toggleoverlay` | Sem equivalente confirmado (lacuna). |
| `ALT+z` | `toggle_scratchpad` | Scratchpads do Umbriel (docs configuration.md §Scratchpads). |
| `SUPER+n` | `switch_layout` | Troca de layout do Umbriel. |
| `ALT+e` / `ALT+x` | `set_proportion 1.0` / `switch_proportion_preset` | Layout master do Umbriel (proporções); validar. |
| `ALT+SUPER+CTRL+setas` | `scroller_stack` | Layout scrolling do Umbriel (validar). |
| `ALT+SHIFT+Return` | `dwindle_toggle_split_direction` | Layout dwindle do Umbriel (validar). |
| `SUPER+Left/Right`, `CTRL+Left/Right`, `CTRL+SUPER+Left/Right` | `viewtoleft`, `viewtoright`, `viewtoleft_have_client`, `viewtoright_have_client`, `tagtoleft`, `tagtoright` | Navegação/movimentação de workspaces do Umbriel (ações de workspace; validar variantes "have_client"). |
| `Ctrl+1..9` / `Alt+1..9` | `view N 0` / `tag N 0` | Trocar/enviar workspace no Umbriel (validar índice 1..9). |
| `alt+shift+setas` | `focusmon left/right` | Foco entre monitores (Umbriel outputs/focus). |
| `SUPER+Alt+setas` | `tagmon left/right` | Enviar tag/workspace para monitor (validar). |
| `ALT+SHIFT+X/Z/R` | `incgaps ±1` / `togglegaps` | Gaps do Umbriel (`appearance`/config). |
| `CTRL+SHIFT+setas` | `movewin ±0/±50` | Mover janela flutuante (validar ações de mover). |
| `CTRL+ALT+setas` | `resizewin ±0/±50` | Redimensionar janela (validar ações de redimensionar). |
| Mouse: `SUPER+btn_left` mover/redimensionar (`curmove`), `NONE+btn_middle` `togglemaximizescreen,0`, `SUPER+btn_right` `curresize` | Binds de mouse do mango | Mapear para binds/ações do Umbriel (interação de ponteiro/toque). |
| Eixo: `SUPER+UP/DOWN` (`axisbind`) → `viewtoleft/right_have_client` | Navegação por scroll | Mapear para ações de workspace do Umbriel. |
| Gestos de touchpad 3 dedos (`left/right/up/down` → `focusdir`), 4 dedos (`right/left` → `viewprev/next_have_client`, `up/down` → `enter/leaveworkspaceoverview`) | Gestos nativos do compositor | Config de gestos/binds do Umbriel; validar suporte a gestos (docs `input.md`). |
| IPC handlers do shell (`shell.qml`): targets `vol` (`mostrar`) e `panel` (`visao`, `visaoFechar`, `apps`, `fechar`, `config`, `tema`, `visuais`, `painel`, `notif`, `terminal`, `tarefas`, `teclado`, `toggleTouchMode`, `walltab`, `wall(q)`) | Chamados por `tx-ctl`, binds e `tx-gpu`/scripts via `quickshell ipc -c tx call panel ...` | **SUBSTITUIR** | Ações equivalentes do Noctalia (`noctalia msg`) e do Umbriel (IPC JSONL); `toggleTouchMode`/`wall` específicos Android/wallhaven ficam como scripts/ponte. |

### 5.2 Gestos de 3 dedos do app tx-home (via `gesture.fifo`)

Fluxo: app tx-home grava direção no FIFO → `tx-ctl gesturewatch` lê → `tx-visual get g_<dir>` → `gacao <ação>`.
Valores atuais em `~/.config/tx/visual`: `g_up=teclado`, `g_left=ws_prox`, `g_right=ws_ant` (`g_down` ausente; padrão do código: `fechar`).
Ações suportadas por `gacao`: `fechar`, `overview`, `ws_prox`, `ws_ant`, `mover_prox`, `mover_ant`, `painel`, `apps`, `notif`, `tarefas`, `terminal`, `teclado`, `config` (via `quickshell ipc`).
**Classificação: MANTER a ponte** (adaptar ações para IPC do Umbriel/Noctalia). **Lacuna**: Noctalia/Umbriel não leem esse FIFO nem têm gestos multitoque nativos do app; o app tx-home entrega os gestos de 3 dedos (o `wl_touch` do Noctalia é de um dedo só, PLAN §5.2).

### 5.3 Teclas físicas/Android e teclado virtual

| Item | Função | Em uso? | Classificação | Observação |
|---|---|---|---|---|
| `tx-pref` chaves `trackpad`/`touchMode`, `volumeKeys` (compositor/android), `backKey` (keyboard/compositor/android), `dragScroll`, `clipboardSync`, `gestures` | Opções do app tx-home para toque, teclas físicas e sincronização | Sim (app/scripts) | **MANTER** | Bridge Android; sem equivalente Noctalia/Umbriel. |
| `wvkbd-mobintl` + `tx-ctl kbd*` (`kbd_args` usa cores de `tema.json`; `kbd_start` calcula tamanho ~5/14 da tela) | Teclado virtual Wayland com tema/cores do desktop | Sim | **MANTER** | Lacuna de teclado virtual nativo; adaptar geração de cores ao tema do Noctalia. |
| `~/.config/tx/preferences.conf` | `touch_mode=3, back_key_action=keyboard, volume_keys=compositor` (sem referências ativas) | Não | **REMOVER** | Legado; preferências atuais via tx-pref/FIFO. |
| `~/.termux/termux.properties` | Sem opções ativas (teclas extras etc. comentadas) | — | **REMOVER** | Nada configurado no Termux. |

---

## 6. Pontes Android/Termux/txd (consolidado)

| Ponte | Protocolo / endpoint | Quem usa | Classificação | Lacuna / ação no port |
|---|---|---|---|---|
| Host Wayland do app tx-home | Unix socket `$PREFIX/tmp/txwl.sock` (Wayland cliente/servidor via `txwl-bridge`, AHardwareBuffer) | mango (`WLR_BACKENDS=txwl`), `tx-wayland`, `tx-supervise` | **MANTER** | Backend do Umbriel precisa suportar este host (adaptar backend `txwl`/`termuxgui` no Umbriel; PLAN §4.1/§6). |
| Superfície/rotação | `$PREFIX/var/run/tx-home/surface` → `tx-ctl orientwatch` → `outsync` (`mmsg`/`wlr-randr`) + `wallset` | tx-ctl | **MANTER** (adaptar) | Trocar `wlr-randr`/`mmsg` por output management do Umbriel/backend; manter leitura do FIFO. |
| Preferências do app | `$PREFIX/var/run/tx-home/{prefs,control.fifo}` via `tx-pref` | App tx-home, `tx-ctl toggles`, usuário | **MANTER** | Sem equivalente; manter. |
| Eventos de toque | `$PREFIX/var/run/tx-home/touchbridge.fifo` | `tx-touch-log`, exemplos | **MANTER** | Diagnóstico/validação de toque; exemplos REMOVER. |
| Gestos de 3 dedos | `$PREFIX/var/run/tx-home/gesture.fifo` → `tx-ctl gesturewatch` → `gacao` | App tx-home | **MANTER** (adaptar) | Traduzir ações para IPC Umbriel/Noctalia; lacuna de multitoque nativo. |
| `txd` | Arquivos sob `$PREFIX/var/android/` (ver §3.4) + socket `.txd.sock`; controle `txd status|ping|stop` | Scripts/apps (ex.: `tx-ctl` lê `audio/music`), app tx-home | **MANTER** | Sem equivalente Noctalia/Umbriel; permissões restritas (dados sensíveis). |
| Termux:API | `termux-battery-status`, `termux-wifi-connectioninfo`, `termux-volume`, `termux-brightness`, `termux-torch`, `termux-notification`, `termux-notification-list`, `termux-clipboard-get/set` | `tx-ctl`, `tx-clip`, `notif-mirror`, `tx-supervise`, `tx-diag`/`tx-doctor` | **MANTER** | Pacote `termux-api` já instalado; Noctalia não tem provedores para bateria/brilho/tocha/wifi Android nem UPower/NetworkManager. |
| Notificações Android | `termux-notification-list` → `notify-send` → D-Bus de sessão → serviço de notificações | `notif-mirror` (loop 10 s) | **MANTER** (bridge) / **SUBSTITUIR** (UI) | Noctalia assume `org.freedesktop.Notifications`; validar `notify-send`, dedup `notif-seen`, DND do Noctalia. |
| Clipboard Android | `termux-clipboard-get/set` ↔ `wl-copy`/`wl-paste` (`tx-clip watch/in/out`) | `tx-clip` | **MANTER** (bridge) / **SUBSTITUIR** (UI) | Noctalia clipboard usa data-control Wayland; sincronização Android continua no script. |
| Lanterna/tocha | `tx-ctl torch` (usa `termux-torch`/`txd leds/torch`) | UI do painel | **MANTER** | Sem equivalente Noctalia/Umbriel; manter script/comando. |
| Modo de toque | `tx-ctl touchmode` → alterna `touchMode` no app tx-home | UI do painel | **MANTER** | Sem equivalente; ponte obrigatória para o Moto G06. |
| Teclas de volume | `tx-ctl volstep ±1` → `tx-ctl vol` → `txd audio/<stream>/volume`/`termux-volume`; IPC `vol.mostrar` | Binds XF86 | **SUBSTITUIR** (UI/OSD → Noctalia) | Backend áudio → PipeWire/WirePlumber; manter script de fallback Android (txd/termux-volume) se necessário. |
| Brilho | `tx-ctl bri` → `termux-brightness`/`txd backlight/screen/brightness` | Slider do painel | **SUBSTITUIR** (UI → Noctalia OSD/control center) | Provedor backlight Android continua script/termux-api (sem sysfs/logind no Termux). |
| Wi-Fi/status | `tx-ctl wifi` → `termux-wifi-connectioninfo`; `tx-ctl weather` (rede/curl) | Barra/painel | **SUBSTITUIR** (widgets → Noctalia weather/sysmon) | Wi-Fi via Termux:API (sem NetworkManager no Termux); validar provedor de rede do Noctalia. |
| Abrir Termux / Android settings | `am start -n com.termux/.app.TermuxActivity`; `am start -a android.settings.panel.action.INTERNET_CONNECTIVITY` | Página Sessão / cartão Wi-Fi | **MANTER** | Scripts de ponte Android; sem equivalente Noctalia/Umbriel. |
| Entradas de apps Android | `~/.local/share/applications/android-*.desktop` (61) + ícones `android-*.png` (61) | Launcher (`Apps.qml` → futuro launcher Noctalia) | **MANTER** (dados) | Validar execução de `Exec=android-launch` no launcher do Noctalia. |
| Wallhaven | `tx-ctl wallsearch`/`walldl` (HTTP via curl/wget + miniaturas; salva em `wallpapers-v/h`) | Subpágina Wallpaper | **MANTER** (script) | Sem equivalente no Noctalia; recriar como plugin/ferramenta CLI ou manter script. |
| Wallpapers por orientação | Pastas `~/.config/wallpapers-v`, `wallpapers-h` + `~/.config/tx/wall-v`, `wall-h` + `tx-ctl wallset/wallnext` | Fundo/painel/rotação | **MANTER** (biblioteca) / **SUBSTITUIR** (estado/rotação) | Noctalia gerencia wallpaper; validar seleção por orientação e rotação. |
| Diagnóstico/recuperação | `tx-supervisor`, `tx-diag`, `tx-doctor`, `tx-touch-log`, logs em `~/.tx-home`/`~/.cache/tx` | Sob demanda/supervisor | **MANTER** (adaptar) | Atualizar checagens para Umbriel/Noctalia; manter backoff/modo seguro. |
| Cursor | `tx-cursor` → Xcursor Rose Pine (`tx-cursor`) | Mango/config cursors | **MANTER** | Exportar por `XCURSOR_THEME`/`XCURSOR_SIZE`; sem equivalente Noctalia (genérico Xcursor). |

---

## 7. Tabela de paridade — recurso atual → equivalente Noctalia/Umbriel → lacuna

| Recurso atual | Equivalente no Noctalia/Umbriel | Lacuna / observação |
|---|---|---|
| Compositor Wayland com GPU Mali/AHB (mango + patch + `virgl_test_server_android` + host `txwl`) | **Umbriel** (compositor; wlroots; backend/DRM/libinput; `umbrielfx` EGL/GBM/blur/efeitos) | wlroots do Termux sem `have_drm_backend`/`have_libinput_backend`/`have_session`; libinput ≥1.29 ausente; backend precisa aceitar `txwl`/`termuxgui`; EGL/GBM/AHardwareBuffer/`/dev/udmabuf`/limite de FDs; sem systemd/logind (`-Dinit=none`). PLAN §4–6. |
| Barra layer-shell própria (`tx-bar`) com itens/ordem/recorte de câmera/relógio/tema fonte | **Barra do Noctalia** (widgets nativos: clock, weather, battery, volume, media, taskbar, launcher, settings, sysmon etc.; config TOML) | Sem recorte de câmera/margem para 720x1640 retrato (defaults largos); validar escala/fonte; itens Android (wifi/bateria via Termux:API; teclado wvkbd) precisam de provedor/plugin. |
| Painel/control center em abas swipe (`tx-painel`) | **Control center do Noctalia** + widgets (audio_visualizer, weather, media_player, sysmon) | Tocha, modo de toque, cartão Wi-Fi/Android settings não têm equivalente; layout retrato/720px exige ajuste; slider de brilho precisa provedor Android. |
| Papel de parede estático + pastas retrato/paisagem + fade/zoom/deslizar + troca automática | **Wallpaper do Noctalia** (config/desktop wallpaper) | Seleção por orientação/rotação e troca automática a validar; biblioteca `wallpapers-v/h` precisa ser suportada/importada. |
| Papel de parede animado (gif/apng/webp, mp4/webm via `FundoVideo.qml`/QtMultimedia) | **Wallpaper do Noctalia** | Suporte a vídeo/GIF animado e pausa por bateria não confirmado no Noctalia; provável plugin/port. |
| Busca/download Wallhaven (`tx-ctl wallsearch/walldl`) | Nenhum nativo (Noctalia tem libcurl) | Lacuna: manter script/plugin CLI de wallhaven e integração na UI de wallpaper. |
| Notificações (cartões, lista, DND, timeout/posição, espelho Android) | **Notificações do Noctalia** (D-Bus, histórico, DND, OSD) | Origem Android via `notif-mirror` (MANTER); D-Bus de sessão precisa ser iniciado manualmente; validar `notify-send`, `notif_urg` (regras por app urgente) e DND compartilhado. |
| Launcher/menu de apps (`tx-apps`, `Apps.qml`) com 61 entradas Android | **Launcher do Noctalia** (busca, grade, sidebar) | Validar `android-*.desktop`/`Exec=android-launch` e ícones; teclado virtual wvkbd na busca; possivelmente manter gerador de entradas. |
| Overview/troca de janelas (`tx-visao`, cards horizontais, swipe para fechar) | **Overview do Umbriel** (`overview-toggle`) + window switcher do **Noctalia** | UI de cards com toque/arrasto não é nativa; validar gesto e fechar por arrasto (ou aceitar troca). |
| Ações de janela (layouts tile/scroller/grid/monocle, floating, fullscreen, mover workspace, fechar) | **Ações/IPC do Umbriel** (workspaces, `action`, layouts) | Mapear nomes de layout/ações e validar cada uma (ex.: `tagsilent`, `setlayout`, `togglefloating`, `killclient`). |
| Workspaces/tags 1–9 (barra com ativos/ocupados, `viewtoleft/right`, `tag N`) | **Umbriel** (workspaces/eventos `workspaces`, `ext-workspace`) + widget de barra do **Noctalia** | Validar tags numeradas, "have_client" e sincronização de eventos; sem systemd, sem problema direto de IPC (socket JSONL). |
| Binds de teclado/mouse/axis/gestos do mango | **Umbriel** `[keybinds]`/ações + config de entrada; binds globais do **Noctalia** | Muitas ações têm equivalente direto; `overcircle next`, `toggleglobal`, `toggleoverlay`, `minimized`, `scroller_stack`, `movewin/resizewin` etc. precisam validação; suporte a gestos/binds de mouse no Umbriel a confirmar. |
| Gestos de 3 dedos Android (`gesture.fifo` → `tx-ctl gesturewatch` → `gacao`) | Nenhum nativo (Noctalia/Umbriel não leem o FIFO do app; toque Wayland é de 1 dedo) | **Lacuna**: manter ponte adaptada (traduzir `gacao` para IPC do Umbriel/Noctalia) e app tx-home como origem; multitoque/pinça sem suporte nativo (PLAN §5.2). |
| Rotação/orientação (`surface` → `orientwatch` → `wlr-randr`/`mmsg` + wallpaper) | **Umbriel** (outputs/`output-management`) + Noctalia (wallpaper) | Integração com a surface/FIFO do app tx-home inexistente; adaptar ao backend `txwl` e eventos de output. |
| Teclado virtual wvkbd (`wvkbd-mobintl`, `tx-ctl kbd/kbdshow/kbdhide/kbdreload`, cores do tema) | Nenhum pronto (Umbriel usa virtual-keyboard/input-method; Noctalia não traz teclado virtual) | **Lacuna**: manter wvkbd + bridge; adaptar geração de cores ao tema do Noctalia e foco/altura do teclado no compositor. |
| Aparência e efeitos do compositor (blur, opacidade inativa, sombras, bordas, gaps, raio, animações/curvas) | **Umbriel** `appearance`, `effects`, `animation`, blur/shadows/borders/gaps | Alinhar chaves do `visual`/`mango-visual.conf` às seções do Umbriel; blur/efeitos dependem de GPU/EGL/GBM funcional; validar custo em 720x1640. |
| Presets de aparência (`tx-visual preset list/save/load/del`, inclui shell+compositor+fontes) | **Umbriel** presets de efeitos (`docs/user/effects.md`) + config do **Noctalia** | Lacuna de preset unificado (tema+aparência+efeitos+gestos+shell) — Noctalia e Umbriel têm configurações separadas; recriar script/plugin ou aceitar presets separados. |
| Tarefas (`~/.config/tx/todo`, `Vista todo`) | Nenhum widget de tarefas na lista de widgets do Noctalia | **Lacuna**: manter arquivo e portar UI como plugin/widget ou descartar. |
| Calendário pt_BR (grade mensal + badge de tarefas) | Widget **calendar** do **Noctalia** | Validar visual/idioma pt_BR; badge/integração de tarefas exige plugin (lacuna). |
| Relógio/data (12h/24h/segundos, pt_BR) | Widget **clock** do **Noctalia** (formatos configuráveis) | Equivalente direto; validar formato/data pt_BR. |
| Clima na barra/painel | Widget **weather** do **Noctalia** (libcurl) | Equivalente provável; validar provedor/cidade e offline mode. |
| Bateria %/ícone, RAM, disco, Wi-Fi | Widget **sysmon** do **Noctalia** + bateria/rede | RAM/disco via `/proc` funcionam; **bateria** sem UPower/logind e **Wi-Fi** sem NetworkManager precisam de provedor Termux:API/txd (lacuna). |
| Mídia (MPRIS + cava) | **Noctalia** media widget + `audio_visualizer`/`fancy_audio_visualizer` (PipeWire) | Trocar PulseAudio/cava por PipeWire/WirePlumber iniciados manualmente; D-Bus de sessão necessário para MPRIS; validar players. |
| Volume/brilho (sliders + popup OSD) | **Noctalia** control center + OSD (volume/brilho) | Volume via PipeWire; brilho precisa provedor Android (`termux-brightness`/txd backlight); teclas de volume via binds do Umbriel/Noctalia. |
| DND / não perturbar (`dnd`, `notif_urg`) | **Noctalia** DND/notificações | Mapear `dnd` para o DND do Noctalia; validar regras de apps urgentes (se ausente, plugin). |
| Clipboard (histórico/UI + sync Android) | **Noctalia** clipboard (data-control) + `tx-clip` (MANTER) | UI/histórico nativo; sincronização Android continua no script (lacuna só do contrato Android). |
| Tema (36 arquivos `.theme`, geração foot/mango/wvkbd, `tema.json`) | **Noctalia** theming/temas + cores do **Umbriel** | Converter os 36 temas e recriar geração de cores do foot e do wvkbd; `Xtema`/`i3-cores` saem (X11). |
| Sessão (abrir Termux, reiniciar barras/compositor, reiniciar tudo, fechar tudo) | **Noctalia** session menu/power + **Umbriel** IPC (`reload-config`, `session-quit`); script de sessão sem systemd | Abrir Termux, modo seguro/restart total e `closeall` específicos do tx-home continuam em script; sem systemd/logind, reiniciar serviços é manual/watchdog adaptado. |
| Cursor (`tx-cursor`, Xcursor Rose Pine) | Xcursor padrão (Umbriel exporta `XCURSOR_THEME`/`XCURSOR_SIZE`) | Sem equivalente Noctalia; manter tema Xcursor. |
| Notificações de toque/vibração, tocha, modo de toque, teclas físicas Android (tx-pref) | Nenhum nativo | **Lacuna**: manter `tx-ctl torch/touchmode` e `tx-pref` (app tx-home). |
| Watchdog/modo seguro/diagnóstico (`tx-supervise`, `safe`, `tx-diag`, `tx-doctor`, logs) | Nenhum watchdog/safe-mode nativo; diagnósticos do Umbriel/Noctalia só para suas próprias configs | **Lacuna**: adaptar `tx-supervise` para reiniciar `umbriel`/`noctalia` e manter modo seguro com barra mínima via Noctalia/script. |

**Notas finais de escopo**

- Itens do alvo que **não existem hoje** no desktop atual e, portanto, não têm linha de paridade de origem: tela de bloqueio/PAM do Noctalia (exige PAM/helper; sem fallback sem PAM), agente polkit (exige system bus + libs polkit; ausentes), bandeja/tray e serviços de system bus, secret service (libsecret sem bus), Bluetooth (BlueZ/system bus). Noctalia precisa de `sdbus-c++` (não existe no Termux) e linka PAM/polkit/libsecret/libsodium incondicionalmente (PLAN §1.3/§2.2).
- Configs de aplicativos que não fazem parte da shell/compositor (ex.: `~/.config/{mpv,nvim,ranger,gh,lazygit,GIMP,mozilla,...}`, `~/.config/luciole`, `~/.config/rscam`, `~/.config/openvox`, `~/.config/lightcraft`, `~/.config/ytm-player`) não foram classificadas por não integrarem a pilha de desktop inventariada; `luciole` e `rscam` foram anotados por terem configs/entradas no launcher.
- Tudo que é **MANTER** pode exigir adaptação de caminhos/IPC (indicado na coluna de observação); tudo que é **SUBSTITUIR** aponta o recurso do Noctalia/Umbriel ou pacote Termux correspondente; tudo que é **REMOVER** é legado X11, sobra ou backup sem uso comprovado na sessão Wayland atual.
