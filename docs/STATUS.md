# STATUS.md — o agente atualiza SOMENTE este arquivo para registrar progresso

Marque `[x]` só quando a tarefa estiver pronta E (se tiver `[HUMANO]`) o humano confirmou.

## Tarefas
- [x] T0.1 Criar o repo e a estrutura
- [ ] T0.2 Limpeza do que é lixo comprovado
- [x] T0.3 Workflow reutilizável tx-ci
- [ ] T0.4 Consertar o OpenVox
- [x] T1.1 Workflow de build do Umbriel (falha controlada)
- [x] T1.2 Patch 0001 opção meson termux + fake headers
- [x] T1.3 Patch 0002 arquivos AHB e txwl
- [ ] T1.4 Patch 0003 portar scenefx-termux.patch para o umbrielfx
- [ ] T1.5 Patch 0004 backend txwl no Umbriel
- [ ] T1.6 Empacotar umbriel-termux e o shim
- [ ] T2.1 Script de execução
- [ ] T2.2 Primeira imagem
- [ ] T2.3 Configuração leve
- [ ] T3.1 Dependências simples do Noctalia
- [ ] T3.2 libqalculate
- [ ] T3.3 sdbus-c++
- [ ] T3.4 Patch PAM e polkit opcionais
- [ ] T3.5 Pacote noctalia-termux
- [ ] T3.6 Teste na bancada
- [ ] T4.1 Mapear o tx-ctl
- [ ] T4.2 Script de sessão
- [ ] T4.3 Adaptar tx-supervise e orientwatch
- [ ] T5.1 Escala para 720 px
- [ ] T5.2 Patches de layout
- [ ] T5.3 Ações por toque e gestos
- [ ] T5.4 Teclado virtual
- [ ] M6 Paridade (uma linha por item, adicione conforme avançar)
- [ ] M7 Distribuição

## Tarefa atual
T1.4 — em andamento.

## BLOQUEIOS
(vazio) Formato: `Tx.y | data | o que tentou | log (últimas 20 linhas) | o que precisa do humano`

## Descobertas e decisões novas
2026-12-19 | T1.3 | patch `0002-termux-ahb-txwl.patch` (src/termux/{ahb,txwl}.{c,h} + meson) e `ninja` no CI (run 50553097667). `txwl.c` compila (2 warnings de enum cast em txwl.c:267). `ahb.c` falha SÓ nos 3 símbolos da T1.4: `fx_renderer_set_buffer_egl_image_provider`, `fx_renderer_set_buffer_dmabuf_provider`, `fx_renderer_create_with_egl`. Outros erros pré-existentes descobertos ao compilar tudo (ficam para T1.5 "compila inteiro"): (1) 16 shaders `.h` falham porque `embed.sh` tem shebang `#!/bin/sh` e no Termux/container não existe `/bin/sh`; (2) `getrandom` (animation.cpp:47, private_state_file.cpp:77) e `memfd_create` (allocator.cpp:99, color_manager.cpp:1390, screenshot.cpp:827/833, view.cpp:87) não declarados (bionic esconde APIs > minSdk; precisa `__ANDROID_UNAVAILABLE_SYMBOLS_ARE_WEAK__` ou fallback); (3) `std::timespec_get` (log.cpp:385) unresolved using declaration (bionic); (4) `server.cpp:1112` usa `m_session->events.active` e o fake `wlr/backend/session.h` não tem `events`.
2026-12-19 | T1.2 | `meson setup ... -Dtermux=true` passou no CI (run 50552903148); patch `0001-meson-termux.patch` adiciona opção `termux`, fake headers em `termux-compat/` e `-DUMBRIEL_TERMUX=1`. Funções `libinput_*` usadas em src (todas com stub em `termux-compat/libinput.h`): accel_create/destroy/set_points; device_config_accel_apply/get_default_profile/get_default_speed/get_profiles/is_available/set_profile/set_speed; calibration_get_default_matrix/has_matrix/set_matrix; click_get_default_method/get_methods/set_method; dwt_get_default_enabled/is_available/set_enabled; left_handed_get_default/is_available/set; scroll_get_default_button/get_default_button_lock/get_default_method/get_default_natural_scroll_enabled/get_method/get_methods/get_natural_scroll_enabled/has_natural_scroll/set_button/set_button_lock/set_method/set_natural_scroll_enabled; send_events_get_default_mode/get_modes/set_mode; tap_get_default_button_map/get_default_drag_enabled/get_default_drag_lock_enabled/get_default_enabled/get_finger_count/set_button_map/set_drag_enabled/set_drag_lock_enabled/set_enabled; device_get_device_group/get_output_name/has_capability; device_switch_has_switch. `wlr_libinput_get_device_handle`/`wlr_libinput_backend_create`/`wlr_input_device_is_libinput` em fake `wlr/backend/libinput.h`. `wlr_session_create/destroy/change_vt/open_file/close_file` em fake `wlr/backend/session.h` (`wlr_session_lock_*` é protocolo normal; `wlr_session_find_gpus` só em comentário). CI precisou de `libglvnd-dev` (headers EGL/GLES2).
2026-12-19 | T0.4 | openvox: workflow agora chama tx-ci build-deb.yml; build ok (run 50552395229); `dpkg-deb -c` mostra `./data/data/com.termux/files/usr/bin/openvox`; `Architecture: aarch64`; aguardando humano instalar. Antes: tx-ci não passava DEPS_PKG para o container (cargo não encontrado); corrigido em `ad7bb4c` passando como argumento.
2026-12-19 | T1.1 | proof (run 50552476779, log): `Run-time dependency wayland-server found: YES 1.26.0` / `wayland-client found: YES 1.26.0` / `wayland-protocols found: YES 1.49` / `wlroots-0.20 found: YES 0.20.3` / `Fetching value of define "WLR_HAS_SESSION" with dependency wlroots-0.20: 0` / `` / `meson.build:87:2: ERROR: Problem encountered: Umbriel requires wlroots built with session support` / `` / `A full log can be found at /data/data/com.termux/files/home/work/umbriel/build/meson-logs/meson-log.txt` / `Process completed with exit code 1.` — deps instaladas no container: clang ninja pkg-config git python curl ca-certificates meson(pip) x11-repo libwayland libwayland-protocols wlroots libxkbcommon libdrm libdisplay-info libpixman tomlplusplus nlohmann-json libcairo pango libei libudev-zero littlecms md4c libical (todas em x11-repo: wlroots, libxkbcommon, libei).
2026-12-19 | T0.1 | `find ~ -maxdepth 6 \( -name PLAN.md -o -name INVENTARIO.md \)` achou os dois em `~/noctalia-port/docs/`; copiados para `tx-desktop/docs/`.
2026-12-19 | T0.3 | workflow do luciole (lido): checkout -> clona luciole no ref -> docker termux/termux-docker:aarch64 -> copia repo+src para $HOME/work -> `bash build.sh` (apt deps, patches, meson/ninja, pkgroot, dpkg-deb) -> coleta `build.log`/meson-log/`*.deb` -> upload artifact -> release `latest`. Movido para `tx-ci` build-deb.yml (inputs nome/versao/deps_pkg/build_script/patches_dir) e release.yml; luciole virou `uses: Cosmic-BitFlip/tx-ci/...@master`. Build ok (run 50551573695); `dpkg-deb -c` mostra `./data/data/com.termux/files/usr/bin/luciole`, `Architecture: aarch64`.
2026-12-19 | T0.2 | `grep -rn` achou referências ativas e não movi: `~/.config/wallpaper{,-land}` (fallback em `~/.local/bin/tx-ctl`), `~/.tx-home/pulse.log` (`tx-supervise`), `~/.cache/tx/i3-{cores,visual}` (`tx-tema`/`tx-visual`). `~/.config/quickshell/tx/shell-x11.qml` não tocado (regra). Hooks de `tx-wayland-init` em `.bashrc/.profile/.zshrc` são linhas, não movidos.

## Registro de sessões
2026-12-19 | T0.1 | criados estrutura, upstream.lock (3 SHAs de 40 chars) e docs (PLAN, INVENTARIO, STATUS) em tx-desktop | 528f09e
2026-12-19 | T0.2 | 49 itens REMOVER com 'Em uso?=Não' movidos para `~/.tx-lixeira/2026-12-19/`; `docs/LIMPEZA.md` escrito; aguardando confirmação humana | 324d395
2026-12-19 | T0.3 | tx-ci com build-deb.yml e release.yml; luciole chama tx-ci e build passou; dpkg-deb -c conferido | 3faed80 (tx-ci) / 728b286+4e1cf80 (luciole)
2026-12-19 | T1.1 | build-umbriel.yml clona umbriel no SHA do upstream.lock, aplica patches/umbriel/*.patch, instala deps e roda meson setup; falhou como esperado no error() de WLR_HAS_SESSION | 1f5a37b
2026-12-19 | T0.4 | openvox chama tx-ci; `.deb` com prefixo Termux correto; aguardando instalacao humana | 16d3f62 (openvox) / ad7bb4c (tx-ci)
2026-12-19 | T1.2 | patch 0001-meson-termux.patch com opcao termux + fake headers; meson setup -Dtermux=true passou no CI (run 50552903148); adicionado libglvnd-dev as deps do workflow | f22882d / 465ea62
