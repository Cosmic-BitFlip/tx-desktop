# Plano de portabilidade para Termux (Moto G06)

## Escopo e base analisada

Análise somente leitura de `./umbriel` e `./noctalia`; nenhum código upstream foi alterado. Alvo: Termux aarch64 no Moto G06, GPU Mali, tela 720x1640 em retrato, toque, root temporário, sem systemd/logind, D-Bus limitado, `/tmp` não gravável (usar `$TMPDIR`), compositor Wayland nativo já existente, patch de GPU do mango reaproveitável e Luciole já compilada.

Versões de referência encontradas:

- **Umbriel**: `VERSION=1.1.0`, commit `0a69746` (`https://github.com/noctalia-dev/umbriel`).
- **Noctalia**: `VERSION=5.8.0`, commit `f112674` (`https://github.com/noctalia-dev/noctalia`).

---

## 1. Dependências de build no Meson

### 1.1 Umbriel

Evidência principal: `umbriel/meson.build`. O projeto usa C++23 (`default_options`), Meson `>=1.3`, e fixa `wlroots-0.20` em `>=0.20.1,<0.21.0` porque `umbrielfx` compila contra layouts de estruturas privadas do wlroots (`umbriel/meson.build:62-65`).

| Dependência | Exigência | Situação no Termux / observação |
|---|---|---|
| Meson / C++ | Meson `>=1.3`, C++23 | Meson 1.12.1 disponível localmente (não via pacote apt); clang 21.1.8 e ninja presentes. |
| `wayland-server`, `wayland-client` | `wayland-server >=1.24` | 1.26.0 instalado, compatível. |
| `wayland-protocols` | `>=1.47` | 1.49 instalado, compatível. |
| `wlroots-0.20` | `>=0.20.1,<0.21.0` | **0.20.3 instalado, mas com features incompatíveis** (ver abaixo). Meson exige `WLR_HAS_SESSION=1`, `WLR_HAS_LIBINPUT_BACKEND=1` e `WLR_HAS_XWAYLAND=1` (`umbriel/meson.build:86-103`). |
| `xkbcommon` | `>=1.10.0` | 1.13.3 instalado. |
| `libinput` | `>=1.29` | **Ausente no Termux** (sem pacote instalável nos repositórios atuais); dependência direta e também exigida pelo wlroots. |
| `libeis-1.0` | `>=1.3` | Pacote `libei` 1.6.0 existe no repositório x11, mas não está instalado; `libeis-1.0.pc` ausente localmente. Confirmar o nome do `.pc` fornecido após instalar. |
| `pixman-1` | `>=0.43.0` | 0.46.4 instalado. |
| `tomlplusplus`, `nlohmann_json` | sem versão mínima | 3.5.1 e 3.12.0 instalados. |
| `cairo`, `pangocairo` | sem versão mínima | 1.18.6 / instalado. |
| `libdrm` | `>=2.4.129` | 2.4.134 instalado. |
| `libdisplay-info` | `>=0.3.0` | 0.4.0 instalado. |
| `libudev` | opcional | **Não instalado**; `libudev-zero` 1.0.5 está no repositório, mas falta instalar/confirmar `libudev.pc`. Sem ele (e sem backend DRM do wlroots), `UMBRIEL_HAS_NATIVE_DRM_POLICY=0` (`umbriel/meson.build:148-154`). |
| `lcms2` | opcional via opção `lcms2` | 2.20 instalado (pacote `littlecms`, `lcms2.pc` presente). Pode ser habilitado ou deixado a critério do build. |
| XCB (`xcb`, `xcb-icccm`, `xcb-ewmh`, `xcb-shape`, `xcb-randr`) | presentes | `.pc` correspondentes presentes. |
| `jemalloc` | opcional, somente glibc | **Não empacotado no Termux**; em bionic deve ficar desabilitado. |
| `tracy` | opcional | Não disponível no Termux; manter desabilitado. |

Opções Meson relevantes de Umbriel: `tests`, `harness`, `jemalloc`, `init` (`systemd|dinit|all|none`, padrão `all`), `tracy`, `lcms2`. Para Termux, `-Dinit=none` é o caminho natural (sem systemd/logind). Testes exigem `wayland-server` e `xcb-render`.

**Flags atuais do wlroots instalado** (`$PREFIX/lib/pkgconfig/wlroots-0.20.pc`):

```text
have_drm_backend=false
have_x11_backend=true
have_libinput_backend=false
have_termuxgui_backend=true
have_xwayland=true
have_gles2_renderer=true
have_vulkan_renderer=true
have_gbm_allocator=true
have_udmabuf_allocator=false
have_session=false
have_color_management=false
```

Portanto o configure do Umbriel **falhará** nos testes de `WLR_HAS_SESSION` e `WLR_HAS_LIBINPUT_BACKEND` e na dependência `libinput >=1.29`. Além disso, o wlroots do Termux é um build adaptado com backend `termuxgui`, sem os backends DRM/libinput/session que o Umbriel pressupõe.

### 1.2 Noctalia

Evidência principal: `noctalia/meson.build`, `noctalia/lib/meson.build`, `noctalia/PACKAGING.md` e `noctalia/BUILDING.md`. Usa C++23 e Meson `>=1.1`. Não há opções de recurso para desligar D-Bus, PipeWire, PAM, polkit ou libsecret: as dependências são linkadas incondicionalmente.

| Dependência | Exigência | Situação no Termux / observação |
|---|---|---|
| Meson / C++ | Meson `>=1.1`, C++23 | Meson 1.12.1 / clang 21.1.8 presentes. |
| `sdbus-c++` | obrigatória | **Ausente no Termux** (sem pacote/.pc). Bloqueia o configure; necessário empacotar/portar ou tornar opcional via patch. |
| `wayland-client`, `wayland-protocols` | obrigatórias | 1.26.0 e 1.49 instalados. |
| `cairo`, `pango`, `pangocairo` | `pango >=1.50` | Todos instalados (pango 1.59.0). |
| `xkbcommon`, `glib-2.0`, `gobject-2.0`, `gio-2.0` | obrigatórias | Instalados (glib/gio 2.90.2). |
| `libsecret-1` | `>=0.20` | 0.21.8.2 instalado. |
| `libsodium` | `>=1.0.18` | 1.0.22 instalado. |
| `polkit-agent-1`, `polkit-gobject-1` | obrigatórias | **Ausentes no Termux** (sem pacote/.pc). Necessário empacotar ou tornar opcional via patch. |
| `libpipewire-0.3`, `wireplumber-0.5` | obrigatórias | PipeWire 1.4.9 instalado; `wireplumber-0.5.pc` 0.5.19 fornecido pelo pacote `pipewire` (inclui headers, biblioteca e binários `wireplumber`/`pw-cli`). |
| `libcurl`, `libxml-2.0`, `nlohmann_json`, `tomlplusplus` | obrigatórias | Instalados: 8.24.0, 2.15.4, 3.12.0, 3.5.1. |
| `libqalculate` | obrigatória | **Ausente no Termux**; há apenas `qalculate-gtk` no repositório x11, não a biblioteca `libqalculate` com `.pc`. |
| `md4c` | obrigatória | 0.6.0 disponível no repositório stable, **não instalado**. |
| `libical` | obrigatória | 4.0.9 disponível no repositório stable, **não instalado**. |
| `pam` (`cc.find_library('pam')`) | obrigatória | **Ausente no Termux** (sem libpam/headers). Também é necessário para compilar `noctalia-pam-helper`. |
| `libwebp`, `sndfile` | obrigatórias | 1.6.0 e 1.2.2 instalados. |
| `jemalloc` | opcional, glibc | Não empacotado; desabilitar em bionic. |
| Bibliotecas de `lib/` (UI) | `wayland-client`, `wayland-egl`, `egl` ou fallback `epoxy`, `glesv2` ou fallback `epoxy`, `freetype2`, `fontconfig`, `cairo`, `cairo-ft`, `pango`, `pangocairo`, `pangoft2`, `harfbuzz`, `xkbcommon`, `glib-2.0`, `gio-2.0`, `nlohmann_json`, headers `stb` | Instalados: egl 1.5, glesv2 3.2, gbm 26.3.2, wayland-egl/epoxy, freetype 2.15, fontconfig 2.18.4, harfbuzz 15.2.0, headers `stb` presentes (`lib/meson.build:30-70`). |
| Codecs de `lib/` | `librsvg-2.0`, `libwebp`, `libwebpdemux`, `libjxl`, `libjxl_threads` | Instalados: librsvg 2.63.5, libwebp 1.6.0, libjxl 0.13.0 (`lib/meson.build:256-267`). |
| Luau / Wuffs | vendorizados por padrão | Manter o padrão vendorizado; `-Dsystem_libraries=true` exigiria cópias do sistema, não verificadas como pacotes Termux. |

Opções Meson de Noctalia: `tests`, `pam_service` (padrão `login`), `jemalloc`, `native_optimizations`, `system_libraries`. O helper `noctalia-pam-helper` é compilado separadamente em `noctalia/meson.build:1061-1073` com `NOCTALIA_PAM_SERVICE` e instalado em `libexecdir/noctalia`, e o caminho absoluto é embutido em `NOCTALIA_PAM_HELPER`. Testes exigem `wayland-server`, `dbus-run-session`, `python3` e `openssl`.

### 1.3 Resumo de lacunas de pacotes no Termux

- **Faltam e precisam ser portados/empacotados ou contornados por patch**: `libinput >=1.29`, `sdbus-c++`, bibliotecas de desenvolvimento do polkit (`polkit-agent-1`, `polkit-gobject-1`), `libpam`/PAM, `libqalculate`.
- **Existem nos repositórios, mas não estão instalados**: `md4c` 0.6.0, `libical` 4.0.9, `libei` 1.6.0 (repositório x11; confirmar `libeis-1.0.pc`), `libudev-zero` 1.0.5 (confirmar `libudev.pc`).
- **Opcionais que devem ficar desligados**: `jemalloc` (glibc-only) e `tracy`. `lcms2` está disponível via `littlecms`.
- **Já instalado e compatível**: wayland 1.26.0, wayland-protocols 1.49, xkbcommon 1.13.3, pixman 0.46.4, libdrm 2.4.134, libdisplay-info 0.4.0, cairo 1.18.6, pango 1.59.0, toml++ 3.5.1, nlohmann_json 3.12.0, glib/gio 2.90.2, libsecret 0.21.8.2, libsodium 1.0.22, pipewire 1.4.9 + wireplumber 0.5.19, libcurl 8.24.0, libxml2 2.15.4, libwebp 1.6.0, sndfile 1.2.2, librsvg 2.63.5, libjxl 0.13.0, freetype 2.15, fontconfig 2.18.4, harfbuzz 15.2.0, egl/glesv2/gbm/wayland-egl/epoxy, XCB (+icccm/ewmh/shape/randr), xwayland 26.1.0, headers `stb`, lcms2 2.20.

---

## 2. Dependência de sistema e degradação em runtime

### 2.1 Umbriel

- **systemd/logind/D-Bus**: não há link obrigatório contra systemd. `umbriel/src/core/sd_bus.cpp:23-25` faz `dlopen("libsystemd.so.0")` com fallback para `libelogind.so.0` para usar a ABI opcional do sd-bus. `src/lock/locked_hint.cpp` usa logind (`LockedHint`) e `src/input/system_keymap.cpp` consulta systemd-localed para teclado X11, ambos com fallback quando indisponíveis.
- A opção `-Dinit` controla a instalação/uso de serviços de sessão (`systemd`/`dinit`). `src/server/server.cpp` tenta `dbus-update-activation-environment`, `systemctl --user start --no-block umbriel-session.target` e isolamento de apps com `systemd-run`; `src/core/application_scope.cpp` detecta escopo via `SYSTEMD_EXEC_PID`/cgroup. O comando de ambiente de sessão verifica o endereço do bus e é pulado se ausente; sem systemd essas integrações ficam inativas. Construir com `-Dinit=none` é o caminho esperado; iniciar o Umbriel manualmente e exportar o ambiente.
- **PipeWire, NetworkManager, BlueZ, PAM**: não foram encontradas referências no código ou no Meson do Umbriel. Não há dependência direta desses serviços.
- **Ambiente exportado pelo compositor**: `WAYLAND_DISPLAY`, `UMBRIEL_SOCKET`, `XDG_CURRENT_DESKTOP=umbriel`, `XDG_SESSION_DESKTOP=umbriel`, `XDG_SESSION_TYPE=wayland`, `XCURSOR_SIZE`/`XCURSOR_THEME`, opcionalmente `DISPLAY`, tokens de ativação e `LIBEI_SOCKET`. Os serviços de sessão publicam `WAYLAND_DISPLAY DISPLAY XDG_CURRENT_DESKTOP XDG_SESSION_DESKTOP XDG_SESSION_TYPE XCURSOR_THEME XCURSOR_SIZE UMBRIEL_SOCKET` via `dbus-update-activation-environment`. Sem esse utilitário/D-Bus, o lançamento da shell precisa herdar essas variáveis explicitamente.
- **`XDG_RUNTIME_DIR`**: obrigatório para o socket IPC (`umbriel-$WAYLAND_DISPLAY.sock`); se ausente ou vazio, o IPC é desabilitado/fica inconsistente. Definir um runtime dir gravável no Termux.

### 2.2 Noctalia

- **D-Bus (sdbus-c++)**: dependência de compilação obrigatória. Em runtime, os construtores de `SessionBus`/`SystemBus` chamam `sdbus::createSessionBusConnection()`/`createSystemBusConnection()` (`src/dbus/session_bus.cpp:27`, `src/dbus/system_bus.cpp:32`). Em `src/app/application_services.cpp`:
  - `initEarlySessionBusAndTray()` captura exceção, registra `dbus disabled`, guarda o erro para notificação interna e deixa a bandeja desabilitada;
  - `initSystemBusServices()` captura exceção, zera `m_systemBus` e pula os serviços de sistema;
  - `initSessionBusServices()` só inicializa serviços de barramento se `m_bus != nullptr` (debug, MPRIS, observação do nome de notificações, Secret Service, janela ativa do KDE), enquanto localização/clima/calendário locais continuam;
  - erros individuais de `sdbus::Error` são capturados.
- **logind**: o monitor de suspensão é desabilitado com aviso se o caminho de sessão do logind não existir. Sem systemd/logind, esse recurso não funciona e não deve ser tratado como bloqueante de boot.
- **systemd**: lançamento de entradas de desktop tenta usar o serviço systemd; fora dele, avisa e executa o app diretamente. `IdleInhibitor` tem fallback por âncoras Wayland.
- **PipeWire/WirePlumber**: PipeWire é dependência linkada; a construção do serviço é envolvida em try/catch, registra `pipewire disabled` e zera os objetos de áudio. Há reconexão em background para volume quando o daemon some (`BUILDING.md`, `src/pipewire/wireplumber_mixer.cpp`). No Termux é preciso iniciar `pipewire` e `wireplumber` manualmente (ou via script), já que não há user services do systemd; sem eles, áudio/controle de mídia ficam indisponíveis, mas a shell continua.
- **PAM / tela de bloqueio**: `libpam` é linkada obrigatoriamente e o helper `noctalia-pam-helper` é um executável separado (`src/auth/pam_helper_main.cpp`) com serviço PAM configurável (`-Dpam_service`, padrão `login`). O helper é procurado ao lado do executável, no caminho `libexec` compilado ou em `NOCTALIA_PAM_HELPER_PATH` absoluto (`PACKAGING.md`). A tela de bloqueio usa `PamAuthenticator` e, opcionalmente, digital via barramento de sistema; **não foi encontrado fallback de senha sem PAM**. Portanto bloquear/desbloquear dependerá de uma stack PAM funcional no Termux e do helper instalado no caminho correto, ou de patch específico.
- **polkit**: o agente Polkit só é criado se houver barramento de sistema e se `org.freedesktop.PolicyKit1` tiver dono; sem system bus ele não inicia. Ainda assim, as bibliotecas polkit são exigidas na compilação.
- **libsecret/libsodium/GIO**: linkadas incondicionalmente no build. Cliente libsecret tolera ausência de Secret Service; persistência criptografada avisa se a inicialização do libsodium falhar.
- **BlueZ**: integração Bluetooth do Noctalia fica em `src/dbus/bluetooth/` e depende do barramento de sistema/serviço BlueZ; não há dependência de compilação de biblioteca BlueZ, e sem system bus esses serviços ficam desativados. Não foi encontrada referência a NetworkManager no código/Meson; rede é feita via `libcurl` e localização/clima/calendário locais continuam sem D-Bus. Validar em campo.
- **Assets e prefixo**: a árvore `assets/` é necessária em runtime (traduções, etc.), e a biblioteca precisa de `fonts/noctalia-tabler.ttf` e `fonts/tabler.json` ou encerra com erro. A busca pode ser sobrescrita por `NOCTALIA_APP_ASSETS_DIR` e `NOCTALIA_LIBRARY_ASSETS_DIR`. Os caminhos compilados de `prefix`/`datadir`/`libexecdir` precisam bater com o prefixo do Termux (`/data/data/com.termux/files/usr`) ou ser ajustados por variável de ambiente. `noctalia msg` usa socket Unix em `$XDG_RUNTIME_DIR/noctalia-$WAYLAND_DISPLAY.sock`; unidades systemd em `assets/noctalia.service.in` não são instaladas (`PACKAGING.md`).

---

## 3. IPC e protocolos shell ↔ compositor

### 3.1 IPC nativo do Umbriel

Implementado em `umbriel/src/server/ipc.cpp`, documentado em `umbriel/docs/user/ipc.md`. É um socket Unix local em `$XDG_RUNTIME_DIR/umbriel-$WAYLAND_DISPLAY.sock` (desabilitado se `XDG_RUNTIME_DIR` estiver ausente/vazio ou se o caminho não couber no socket). O CLI aceita `UMBRIEL_SOCKET` para sobrescrever o caminho.

- Protocolo: requisições e respostas JSON delimitadas por nova linha (`{"cmd":...}` → `{"ok":...}` ou `{"err":"..."}`).
- Limites: requisição máxima de 64 KiB (o feed de áudio `effect-audio` é limitado a 4.096 bytes por linha), backlog de saída máximo de 256 KiB; conexões de áudio só aceitam `effect-audio` e o primeiro produtor aceito detém o feed.
- Consultas/ações: `effects`, `windows`, `focused-window`, `workspaces`, `submap`, `layers`, `outputs`, permissões/revogação de captura de entrada, atalhos globais, `action` (foco, troca/movimentação de workspace, layout, `session-quit`, `overview-toggle`, etc.), `output-create/destroy`, `config-*`, `output-preview/confirm/revert`, entre outros (`ipc.md`).
- Assinaturas persistentes: `{"cmd":"subscribe","events":[...]}` com eventos `theme`, `overview`, `keyboard_layout`, `windows`, `workspaces`, `submap`, `screencast`, `layers`, `outputs`. São snapshots completos, não deltas; mudanças idênticas consecutivas são omitidas; `windows`, `workspaces`, `layers` e `outputs` são limitados a um snapshot a cada 16 ms (`ipc.md:176-197`).
- `effect-audio`: versão 2, exatamente 64 números finitos em `[0,1]` ordenados de graves a agudos; coordenada normalizada de espectro, não promete centros/limites de frequência exatos (`ipc.md:281-293`).
- O CLI `umbriel` (`src/cli/ipc_client.cpp`) resolve `UMBRIEL_SOCKET` ou o caminho padrão no runtime dir e usa `UMBRIEL_LAUNCH_TOKEN`.

### 3.2 Integração do Noctalia com Umbriel

- `compositors::detect()` reconhece Umbriel por `UMBRIEL_SOCKET` ou dica de desktop (`src/compositors/compositor_detect.cpp`).
- `src/compositors/umbriel/umbriel_runtime.cpp` descobre o socket por `UMBRIEL_SOCKET` ou `$XDG_RUNTIME_DIR/umbriel-$WAYLAND_DISPLAY.sock` (verifica `S_ISSOCK`), faz requisições/ações pontuais e mantém stream de eventos persistente assinando `windows`, `overview`, `keyboard_layout`, `workspaces` e `outputs`; reconecta com backoff de 2 s até 30 s. O mecanismo genérico de assinatura usa `{"cmd":"subscribe","events":[...]}` (`src/compositors/compositor_event_subscriptions.cpp:30-31,190-191`).
- `UmbrielWorkspaceBackend`, `UmbrielOutputBackend` e `UmbrielKeyboardBackend` consomem IPC/eventos. O backend de workspaces “junta ocupação/snapshots de janelas do IPC às identidades do ext-workspace” (`src/compositors/umbriel/umbriel_workspace_backend.h:19`).
- `UmbrielAudioProvider` envia `{"cmd":"effect-audio","version":2,"bands":[...]}` pelo socket para alimentar efeitos visuais de áudio do compositor (`src/compositors/umbriel/umbriel_audio_provider.cpp:161`). Esse caminho é independente do PipeWire do lado do Umbriel; o Noctalia obtém o espectro do seu próprio serviço PipeWire/Noctalia.
- `CompositorPlatform` liga backends de saída/workspace/teclado, overview e `session-quit` ao runtime Umbriel (`src/compositors/compositor_platform.cpp`). No encerramento, usa `requestAction("session-quit", {{"skip_confirmation", true}})` para pular a confirmação do compositor; overview usa `overview-toggle`.
- Detecção e ambiente: o Umbriel precisa exportar `UMBRIEL_SOCKET`, `WAYLAND_DISPLAY` e `XDG_CURRENT_DESKTOP=umbriel` para a shell (ou o script de sessão faz isso), e ambos precisam compartilhar o mesmo `XDG_RUNTIME_DIR`.

### 3.3 Protocolos Wayland adjacentes

- **Protocolos locais do Umbriel** (`umbriel/protocols/`): `umbriel-input-capture-v1`, `umbriel-global-shortcuts-v1`, `umbriel-capture-scale-v1`, `umbriel-output-region-capture-v1`, `umbriel-toplevel-icon-v1`. Também gera/usa `wlr-layer-shell-unstable-v1`, `wlr-data-control-unstable-v1`, `wlr-foreign-toplevel-management-unstable-v1`, `wlr-output-management-unstable-v1`, `wlr-virtual-pointer-unstable-v1`, `virtual-keyboard-unstable-v1`, `input-method-unstable-v2`, `server-decoration`, `xdg-activation-v1`, `viewporter`, `fractional-scale-v1`, `ext-workspace-v1`, `ext-foreign-toplevel-list-v1`, `xdg-toplevel-icon-v1` e protocolos padrão via wlroots (`meson.build`).
- **Protocolos que o Noctalia vincula** (`noctalia/meson.build`, `noctalia/lib/meson.build`): `ext-workspace`, `ext-foreign-toplevel-list`, `ext-data-control`, `ext-session-lock`, `ext-idle-notify`, `ext-image-capture-source`, `ext-image-copy-capture`, `idle-inhibit`, `wlr-layer-shell`, `wlr-foreign-toplevel-management`, `wlr-data-control`, `wlr-gamma-control`, `wlr-output-management`, `wlr-output-power-management`, `wlr-screencopy`, `xdg-output`, `xdg-shell`, `xdg-activation`, `viewporter`, `fractional-scale`, `cursor-shape`, `virtual-keyboard`, além de adaptadores específicos para outros compositores (`dwl-ipc-unstable-v2`, `hyprland-focus-grab-v1`, `hyprland-toplevel-mapping-v1`, `org-kde-plasma-virtual-desktop`) e `umbriel-toplevel-icon-v1`.
- Para o par Umbriel+Noctalia, o essencial é o socket JSONL + os protocolos compartilhados (especialmente `ext-workspace` e foreign-toplevel/layer-shell); os protocolos de outros compositores não são exigidos pelo Umbriel.

---

## 4. Renderização do Umbriel: backend, GPU, EGL/GBM e alocação

### 4.1 Seleção de backend e política DRM

Evidência: `umbriel/src/server/backend_manager.cpp`, `src/config/fields_drm.cpp`.

- O caminho padrão usa `wlr_backend_autocreate` (mais um backend headless filho para `output-create`).
- `resolveDrmBackendEnvironment()` classifica como “nativo” quando `WLR_BACKENDS` está ausente e `WAYLAND_DISPLAY`/`WAYLAND_SOCKET`/`DISPLAY` não estão definidos, ou quando `WLR_BACKENDS` contém `drm`. Só aceita um `drm` e, opcionalmente, `libinput`; rejeita mistura de backends.
- Quando há política `[drm]` (`ignored_devices`, `ignored_pci_addresses`), registra que ignora `WLR_DRM_DEVICES`/`WLR_RENDER_DRM_DEVICE` herdados, enumera cards DRM via udev, prefere a tela de boot, abre com `wlr_session_open_file` + `wlr_drm_backend_create`, cria renderer explicitamente com `fx_renderer_create_with_drm_fd_gbm(primary_fd)` para não enumerar GPUs excluídas via EGL, e varre `/proc/self/fd` para rejeitar dispositivos abertos por engano. Isso exige backend DRM do wlroots e libudev (`UMBRIEL_HAS_NATIVE_DRM_POLICY`, `umbriel/meson.build:148-154`). Sem essa política, chama `fx_renderer_create(m_backend)`.
- Consequência no Termux: o wlroots instalado tem `have_drm_backend=false` e `have_session=false`. A política `[drm]` nativa não estará disponível sem reconstruir o wlroots; o backend efetivo no Termux tende a ser o `termuxgui` (ou wayland aninhado), e o Umbriel precisará ser adaptado para aceitar esse backend em vez de exigir o caminho DRM/libinput.

### 4.2 `umbrielfx`, EGL e GBM

Evidência: `umbriel/umbrielfx/meson.build`, `umbrielfx/render/fx_renderer/fx_renderer.c`, `umbrielfx/render/egl.c`.

- `umbrielfx` é um fork embutido do wlrfx/scenefx (MIT), compilado contra estruturas privadas do wlroots 0.20: renderer GLES2/3 sobre EGL com blur/efeitos/shaders, importação/exportação DMA-BUF e sincronização explícita/implícita (`linux-drm-syncobj`).
- `renderer_autocreate` usa `open_preferred_drm_fd`: respeita `WLR_RENDERER_FORCE_SOFTWARE` (fd `-1`), `WLR_RENDER_DRM_DEVICE` (deve ser render node), o DRM fd do backend, ou o primeiro render node DRM via `drmGetDevices2`. Em seguida chama `wlr_egl_create_with_drm_fd` e `fx_renderer_create_egl` (`fx_renderer.c:461-499`).
- `umbrielfx/render/egl.c`: tenta `EGL_PLATFORM_DEVICE_EXT` casando o DRM fd via `eglQueryDevicesEXT` e cai para `EGL_PLATFORM_GBM_KHR` com `gbm_create_device` no render/primary node; o caminho GBM explícito usa `drm_fd_strategy=WLR_EGL_DRM_FD_GBM_EXACT` (`egl.c:604-660`).
- O Meson do Umbriel não declara `dependency('egl'/'gbm')` diretamente, mas `wlroots-0.20.pc` exige `egl`, `gbm`, `glesv2` (e `vulkan`, XCB etc. em `Requires.private`); o `nix/package.nix` lista `libGL`/`libgbm`. No Termux há `egl 1.5`, `glesv2 3.2`, `gbm 26.3.2`, além do patch de GPU do mango a reaproveitar. O risco é a implementação EGL/GBM proprietária da Mali e o fato de o backend DRM do wlroots não existir no build atual do Termux.

### 4.3 Alocador, DMA-BUF, software e limite de FDs

- `src/server/allocator.cpp`: quando backend e renderer têm DRM fd `< 0` (por exemplo, renderização por software sem DRM), cria um alocador próprio com `memfd` alinhado e `/dev/udmabuf` (`UDMABUF_CREATE`); caso contrário usa `wlr_allocator_autocreate`. O `.pc` do wlroots do Termux informa `have_udmabuf_allocator=false`; é preciso confirmar se `/dev/udmabuf` existe e é acessível no aparelho/root temporário, senão o fallback software pode falhar.
- `src/core/fdlimit.cpp`: na inicialização, eleva o limite soft de `RLIMIT_NOFILE` até o hard e restaura antes de `exec` em filhos, porque `eglDupNativeFenceFDANDROID` falha com limite de 1024 FDs. Em Android/Termux, elevar esse limite pode ser bloqueado por SELinux/seccomp; validar em campo.
- Modo software: `WLR_RENDERER_FORCE_SOFTWARE=1` evita enumeração/dispositivos DRM e usa o caminho de alocador acima. É útil para depuração/primeiro boot, mas efeitos/blur em 720x1640 na Mali precisam de renderização GPU para desempenho aceitável.

---

## 5. Premissas de paisagem, retrato 720x1640 e toque

### 5.1 Layout e escala

- **Não há modo retrato dedicado nem reflow geral**. A única lógica explicitamente sensível à orientação está em `src/shell/settings/settings_window.cpp:50-80`: tamanho padrão `1280x600`, mínimo `1020x500`, fração `kWindowOutputFraction=0.66F`; em saída retrato (`outputW < outputH`), a largura mínima é limitada a 66% da borda curta (com piso de `minH`), e a janela segue proporção áurea orientada como a saída.
- Defaults em `src/config/config_types.h`: barra no topo por padrão, suportando top/bottom/left/right; `barThicknessDefault=34`, `marginEnds=100`; launcher com largura padrão `760`; control center largura padrão `700` e `preferredHeight() = scaled(520)` (`src/shell/control_center/control_center_panel.h:99-100`); larguras do control center: 1.0× tela no modo completo, 0.85× compacto, 0.75× sem sidebar; dock desabilitado por padrão (inferior); acessibilidade `uiScale=1.0`, `fontScale=1.0`.
- Launcher: `kLauncherHeight=620` no layout com navegador e `500` no restante; grade fixa de 5 colunas de apps, tile de 94 no menu inicial, sidebar 164, navegação compacta com largura 680 (`src/shell/launcher/launcher_panel.h`, `src/shell/launcher/launcher_panel.cpp`).
- `src/shell/panel/panel_manager.cpp:700-722`: `openPanel` limita largura/altura do painel ao tamanho lógico efetivo da saída menos `2 * Style::spaceSm` (`spaceSm=8.0`), como proteção, **sem reflow da área útil**. Em 720 px de largura, o launcher padrão de 760 é cortado para ~704 px; o control center de 700 fica no limite; a grade de 5 colunas e a navegação compacta de 680 ficam apertadas. 1640 px de altura acomodam bem painéis de 620/520, mas a largura é o gargalo.
- Escala: `contentScale` dos painéis usa `accessibility.uiScale`; a escala da saída é tratada em `noctalia/lib/wayland` (metadados de escala, razão modo/lógico, `wl_output.scale` inteiro e `fractional-scale-v1`). Com escala fracionária ativa, os buffers são dimensionados na escala configurada e `wl_surface` usa buffer scale 1 (`lib/wayland/surface.cpp`, `wayland_connection.h`). Em 720x1640, reduzir `uiScale`/`fontScale` ou adaptar larguras padrão é a alavanca imediata; reflow para retrato exige patches localizados.

### 5.2 Toque

- `noctalia/lib/wayland/wayland_seat.cpp` vincula `wl_touch` e rastreia **um único** `m_activeTouchId`. Eventos `down`/`up`/`motion`/`frame`/`cancel` são convertidos em `PointerEvent` com `.touch = true`: `down` sintetiza enter + motion + botão pressionado; `up` sintetiza soltura + leave; toques simultâneos extras são ignorados (`wayland_seat.cpp:48-55,485+`).
- Resultado: toque simples, arrasto e rolagem por emulação de ponteiro funcionam se o compositor/backend entregar `wl_touch` e eventos de ponteiro coerentes; **não há suporte a pinça/multitoque** no código analisado. Para gestos de duas dedos ou teclado virtual será necessário verificar/implementar no compositor e na shell.

---

## 6. Riscos ordenados por dificuldade

1. **Altíssima — wlroots e entrada/backend no Termux.** O wlroots instalado (0.20.3) não tem `have_drm_backend`, `have_libinput_backend` nem `have_session`, e o Meson do Umbriel falha nesses checks; `libinput >=1.29` e `libudev` também faltam. O Umbriel é fixado em wlroots `<0.21` e `umbrielfx` depende de structs privadas do wlroots 0.20. Opções: (a) reconstruir/portar wlroots 0.20.x com sessão/libinput/DRM preservando o backend `termuxgui` e obter `libinput`/udev; ou (b) patchear o Umbriel para aceitar o backend `termuxgui`/Wayland aninhado existente e adaptar a camada de entrada/toque/teclado. A opção (a) mexe em stack Android profunda (sessão/logind ausente, /dev/dri/input); a (b) exige alterações upstream significativas, sempre como `.patch` em `patches/`. O backend `termuxgui` atual já fornece entrada do app, então alinhar o Umbriel a ele tende a ser menos custoso que reconstruir sessão/DRM, mas isso precisa ser validado experimentalmente.
2. **Alta — dependências obrigatórias ausentes do Noctalia sem feature flags.** `sdbus-c++`, `polkit-agent-1`/`polkit-gobject-1`, `libpam` e `libqalculate` não existem no Termux e bloqueiam o configure/link. É necessário empacotá-los/portá-los para bionic ou criar patches para torná-los opcionais com stubs. PAM é crítico para a tela de bloqueio (sem fallback de senha), e D-Bus é o barramento central de vários serviços. `libsecret`, `libsodium`, PipeWire e polkit também são linkados incondicionalmente.
3. **Alta — renderização Mali/EGL/GBM, `umbrielfx` e alocação.** O caminho EGL device/GBM, sincronização DMA-BUF/fences, `eglDupNativeFenceFDANDROID` (limite de FDs) e o alocador fallback com `/dev/udmabuf` precisam funcionar na Mali proprietária e no Android/Termux, sem backend DRM do wlroots. `have_udmabuf_allocator=false` no wlroots atual e a disponibilidade de `/dev/udmabuf`/elevação de `RLIMIT_NOFILE` são incógnitas. Reaproveitar o patch de GPU do mango e validar com `WLR_RENDERER_FORCE_SOFTWARE` versus EGL/GBM.
4. **Média-alta — sessão sem systemd/logind e D-Bus limitado.** Umbriel com `-Dinit=none` perde ativação via systemd/dbus-update-environment e escopos de app; logind/LockedHint e sleep ficam inativos. Noctalia degrada quando sessão/system bus falham (tray, MPRIS, notificações, Secret Service, Bluetooth, polkit, sleep desligados; áudio sem PipeWire/WirePlumber fica sem controle), mas o D-Bus de sessão limitado do Termux (tx-bus) e a ausência de system bus tornam muitos recursos inoperantes. PipeWire/WirePlumber precisam ser iniciados manualmente. Validar o ambiente exportado (`XDG_RUNTIME_DIR`, `WAYLAND_DISPLAY`, `UMBRIEL_SOCKET`, `XDG_CURRENT_DESKTOP=umbriel`).
5. **Média — usabilidade em retrato 720x1640 e toque.** Defaults de launcher/control center/configurações foram pensados para telas largas; o launcher é cortado e a grade de 5 colunas fica apertada. A única adaptação de orientação é a janela de configurações. O toque é emulado como ponteiro de um dedo, sem multitoque/pinça. Exigirá ajuste de `uiScale`/dimensões e possíveis patches de layout; efeitos/blur podem pesar na GPU.
6. **Média-baixa — assets, prefixo e caminhos de runtime.** Sem a árvore de assets e `fonts/noctalia-tabler.ttf`/`tabler.json` a biblioteca encerra; o helper PAM precisa estar no caminho ao lado do executável, `libexec` compilado ou `NOCTALIA_PAM_HELPER_PATH`; prefixos compilados devem corresponder ao prefixo Termux (`/data/data/com.termux/files/usr`) ou ser sobrescritos por `NOCTALIA_*_ASSETS_DIR`/`NOCTALIA_PAM_HELPER_PATH`. Garantir `XDG_RUNTIME_DIR` gravável, usar `$TMPDIR` em vez de `/tmp`, e revisar logs (`~/.cache/umbriel/umbriel.log`, `umbriel-stderr.log`).

---

## 7. Ordem sugerida de build e bring-up

1. **Preparar o ambiente Termux**: definir `TMPDIR` e `XDG_RUNTIME_DIR` graváveis; instalar os pacotes já disponíveis (`md4c` 0.6.0, `libical` 4.0.9, `libei` 1.6.0, `libudev-zero` 1.0.5) e verificar `pkg-config --exists libeis-1.0 libudev`; confirmar `/dev/udmabuf`, `/dev/dri`, permissões e se o processo consegue elevar `RLIMIT_NOFILE`. Se optar por sessão/DRM, portar `libinput >=1.29` primeiro.
2. **Destravar o build do Umbriel/wlroots**: decidir entre reconstruir wlroots 0.20.x com sessão/libinput/DRM preservando `termuxgui`, ou criar patches para o Umbriel aceitar o wlroots do Termux (`have_session=false`, `have_libinput_backend=false`, `have_drm_backend=false`) e o backend `termuxgui`. Manter qualquer alteração de upstream como arquivo `.patch` em `patches/`; manter compatibilidade de structs privadas do wlroots 0.20 para o `umbrielfx`. Configurar inicialmente com `-Dinit=none -Dtests=disabled -Dharness=disabled -Djemalloc=disabled` e `-Dlcms2` conforme disponível.
3. **Compilar o Noctalia**: portar/empacotar ou tornar opcionais `sdbus-c++`, polkit, PAM e `libqalculate`; configurar com prefixo igual ao do Termux (`/data/data/com.termux/files/usr`), `-Dpam_service=login` (ou serviço PAM equivalente), `-Djemalloc=disabled`, `-Dtests=disabled`, mantendo Luau/Wuffs vendorizados. Instalar `noctalia-pam-helper` e assets/fontes; definir `NOCTALIA_APP_ASSETS_DIR`/`NOCTALIA_LIBRARY_ASSETS_DIR`/`NOCTALIA_PAM_HELPER_PATH` se os caminhos compilados não coincidirem.
4. **Validar a UI do Noctalia isoladamente**: executar a shell no compositor Wayland nativo já existente/Luciole com EGL/GLES e toque, confirmando renderização, fonte Tabler, escala e eventos de toque antes de depender do IPC do Umbriel. Em paralelo, validar o renderer do Umbriel: primeiro modo software/headless + IPC, depois EGL/GBM na Mali reaproveitando o patch do mango; checar `umbriel outputs`, `umbriel subscribe`, criação de alocador e logs.
5. **Subir a sessão Umbriel + Noctalia**: iniciar Umbriel manualmente com `-Dinit=none` em um `XDG_RUNTIME_DIR` compartilhado; exportar `WAYLAND_DISPLAY`, `UMBRIEL_SOCKET`, `XDG_CURRENT_DESKTOP=umbriel`, `XDG_SESSION_DESKTOP=umbriel`, `XDG_SESSION_TYPE=wayland`; confirmar a detecção `CompositorKind::Umbriel` e o stream de eventos `windows/overview/keyboard_layout/workspaces/outputs`. Iniciar `pipewire`/`wireplumber` e um barramento de sessão mínimo por script; verificar a degradação esperada sem system bus/systemd e que a tela de bloqueio só será usada após PAM funcional.
6. **Adaptar retrato/toque e fechar lacunas**: ajustar `uiScale`/dimensões ou patchear launcher/control center/janelas para 720x1640; validar gestos de toque (e implementar multitoque se necessário); depois tratar recursos dependentes de D-Bus de sistema/PAM (polkit, Bluetooth, notificações, bandeja, tela de bloqueio) e desempenho de efeitos na Mali. Uma tarefa/um commit por etapa, conforme `AGENTS.md`.
