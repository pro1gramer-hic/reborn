# reborn

Traga a sua sessão do Linux de volta depois de qualquer falha, corte de energia ou desligamento forçado: os seus aplicativos, janelas, telas e áreas de trabalho, do jeito que você os deixou.

> **Nota de tradução:** rascunho preparado com assistência de IA, ainda
> **pendente de revisão por uma pessoa falante fluente de português** antes
> de qualquer merge. Nenhuma revisão fluente foi feita até aqui, e este texto
> não deve ser apresentado como revisado linha a linha por um falante fluente.
> [Read in English](../README.md)

![reborn trazendo uma sessão de volta depois de um corte de energia](demo.gif)

<sub>Gravado pela CI numa tela virtual: `.github/workflows/demo.yml`.</sub>

**Estado: ainda no início, mas utilizável.** A versão 0.1.0 é a primeira pensada para o uso diário. Por favor, [relate](https://github.com/pro1gramer-hic/reborn/issues) o que não voltar como deveria.

## Instalar

### Debian, Ubuntu e seus derivados

amd64 e arm64, qualquer versão ainda com suporte:

```sh
sudo install -d -m 755 /etc/apt/keyrings
curl -fsSL https://pro1gramer-hic.github.io/reborn/reborn.asc | sudo tee /etc/apt/keyrings/reborn.asc >/dev/null
sudo tee /etc/apt/sources.list.d/reborn.sources >/dev/null <<'EOF'
Types: deb
URIs: https://pro1gramer-hic.github.io/reborn
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/reborn.asc
EOF
sudo apt update
sudo apt install reborn
```

A chave que assina o repositório tem a impressão digital `000C E354 19BB DF49 A038  8277 7A89 DD1A 1788 20E7`.

### Fedora

Fedora 43 e posteriores, x86_64 e aarch64, a partir do [COPR](https://copr.fedorainfracloud.org/coprs/god-h1c/reborn/):

```sh
sudo dnf copr enable god-h1c/reborn
sudo dnf install reborn
```

### Arch Linux

Os pacotes `reborn` e `reborn-bin` estão a caminho do AUR. Até lá, compile um a partir de [`dist/aur`](../dist/aur) com `makepkg -si` e depois ative-o para o seu usuário: `systemctl --user enable reborn.service`.

### Depois de instalar

O reborn passa então a iniciar com cada sessão gráfica. No GNOME, saia e entre de novo uma vez e depois execute `gnome-extensions enable reborn@pro1gramer-hic.github.io`.

Para removê-lo, veja [Desinstalar](uninstall.md).

## Usar

Não há nada para fazer: o reborn guarda a sessão cada vez que uma janela abre, se move ou fecha. Depois de uma falha, um corte de energia ou um desligamento forçado, ele traz a sessão de volta quando você entra de novo. Uma sessão que você fechou corretamente não é restaurada.

Para ver o que ele sabe, e o que ele faria:

```sh
reborn status              # the session, the last snapshot, the quarantine
reborn list                # the applications of the last snapshot
reborn restore --dry-run   # what a restore would start, and where it would put each window
reborn restore             # restore the last snapshot now
reborn forget              # erase the snapshots, the restore journal and the quarantine
reborn update              # update reborn if there is a newer version, after asking
```

Para ser perguntado por ele mesmo, no primeiro terminal que você abrir depois de cada início da máquina, execute `reborn update --on` uma vez (bash e zsh). `reborn update --off` para isso. O próprio reborn continua sem tocar na rede: ele lê o que o APT ou o DNF já sabem, e são eles que instalam a atualização, com `sudo`, só se você disser que sim.

Se a máquina cair de novo enquanto um aplicativo estiver sendo restaurado, esse aplicativo é colocado em quarentena. Ele não é mais restaurado, até `reborn forget`.

## Ambientes de trabalho

| Ambiente de trabalho | Aplicativos | Janelas colocadas |
|---|---|---|
| X11: Xfce, MATE, Cinnamon, i3, Openbox… | ✓ | tela, lugar, tamanho, área de trabalho, maximizada |
| sway | ✓ | área de trabalho; lugar e tamanho das janelas flutuantes |
| Hyprland | ✓ | área de trabalho; lugar e tamanho das janelas flutuantes |
| KDE Plasma (KWin, Wayland) | ✓ | tela, lugar, tamanho, área de trabalho, maximizada |
| GNOME (Wayland), com a extensão do reborn | ✓ | tela, lugar, tamanho, área de trabalho, maximizada |
| outros compositores wlroots (Wayfire, river, labwc…) | ✓ | só maximizada: o protocolo deles não permite mais |

## Por quê

O Windows reinicia os aplicativos registrados depois de uma atualização ou de sair da sessão, mas só os aplicativos que aceitam participar, e não de forma confiável depois de um corte de energia. Os ambientes de trabalho do Linux, na maioria, não restauram nada depois de uma falha, e o Wayland só ganhou um protocolo de gerenciamento de sessões em 2026. O reborn pretende fazer melhor, em todas as distribuições e ambientes de trabalho:

- funciona para todos os aplicativos, sem que o aplicativo precise aceitar participar
- sobrevive a um corte de energia: a sessão é guardada continuamente e escrita de forma atômica
- coloca cada janela de volta na tela e na área de trabalho certas, e dentro da área visível se uma tela tiver sumido
- transparente: veja e escolha o que será restaurado antes de acontecer
- privado por padrão: gerenciadores de senhas, autenticadores, Tor Browser, navegação privada e processos de root nunca são restaurados; linhas de comando nunca são guardadas, e títulos de janela só para os navegadores e editores que precisam deles

## Princípios

- um único binário pequeno em Rust, sem runtime, orientado a eventos (0 % de CPU quando ocioso)
- nunca roda como root, nunca toca na rede, relança os aplicativos só através dos arquivos `.desktop` instalados deles
- degradação honesta: se um ambiente de trabalho não permite colocar janelas, o reborn ainda relança os aplicativos e diz isso
- pacotes nativos (`.deb`, `.rpm`, AUR), instalados uma vez e esquecidos

## Roteiro

| Marco | Escopo |
|---|---|
| M0 | repositório, CI, esqueleto do projeto |
| M1 | instantâneo e restauração da sessão no X11 |
| M2 | Wayland: Sway, Hyprland, KDE Plasma |
| M3 | GNOME (extensão do Shell) |
| M4 | adaptadores de aplicativos: terminais, editores, navegadores ([guia](adapters.md)) |
| M5 | pacotes nativos, auditoria de segurança e v0.1.0 |
| M6 | contribuidores: guias, boas primeiras issues, pacotes das distribuições |

## Contribuir

Contribuições são bem-vindas. Um ambiente de trabalho ou um aplicativo que volta mal, um pacote para a sua distribuição, uma correção: comece por [CONTRIBUTING.md](../CONTRIBUTING.md). Todas as pessoas que participam seguem o [código de conduta](../CODE_OF_CONDUCT.md). Uma falha de segurança é relatada de forma privada, como [SECURITY.md](../SECURITY.md) explica.

```sh
cargo test
cargo clippy --all-targets
```

Toda mudança passa primeiro por testes, e a CI rejeita avisos, código morto e dependências sem uso.

## Contribuidores

Obrigado a todas as pessoas que tornam o reborn melhor:

- [@vashisht-k](https://github.com/vashisht-k): a primeira contribuição de fora, comandos citados corretamente na prévia ([#83](https://github.com/pro1gramer-hic/reborn/pull/83)), depois caracteres de controle escondidos mostrados como texto ([#84](https://github.com/pro1gramer-hic/reborn/pull/84))
- [@yxvsef](https://github.com/yxvsef): a tradução do README para o espanhol ([#102](https://github.com/pro1gramer-hic/reborn/pull/102))
- [@foundhack](https://github.com/foundhack): o MATE Terminal de volta nas suas pastas ([#105](https://github.com/pro1gramer-hic/reborn/pull/105)), painéis e o ambiente de trabalho deixados fora do instantâneo no X11 ([#106](https://github.com/pro1gramer-hic/reborn/pull/106))
- [@jordanwinner](https://github.com/jordanwinner): entradas de ambiente de trabalho ilegíveis ignoradas ([#108](https://github.com/pro1gramer-hic/reborn/pull/108)), o QTerminal de volta nas suas pastas ([#109](https://github.com/pro1gramer-hic/reborn/pull/109)), comandos completados em bash, zsh e fish ([#114](https://github.com/pro1gramer-hic/reborn/pull/114))

## Licença

[GPL-3.0-or-later](../LICENSE)
