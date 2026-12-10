<div align="center">

# Linux no Android: desktop acelerado por GPU e Home Assistant, sem root

**Transforme qualquer celular ou tablet Android antigo em um desktop Linux de verdade (XFCE, KDE Plasma, LXQt, MATE) ou em um servidor Home Assistant sempre ligado. Um comando, sem root, sem PC.**

[![shellcheck](https://github.com/mayukh4/linux-android/actions/workflows/shellcheck.yml/badge.svg)](https://github.com/mayukh4/linux-android/actions/workflows/shellcheck.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Android](https://img.shields.io/badge/platform-Android%207%2B-3ddc84.svg)](https://termux.dev)
[![Termux](https://img.shields.io/badge/Termux-F--Droid-000000.svg)](https://f-droid.org/en/packages/com.termux/)
[![Stars](https://img.shields.io/github/stars/mayukh4/linux-android?style=flat)](https://github.com/mayukh4/linux-android/stargazers)
[![listed on unshittify.dev](https://unshittify.dev/badge.svg)](https://unshittify.dev/p/linux-android/)

**Português** · [English](README.en.md) · [中文](README.zh.md)

[![Assista ao vídeo de instalação](https://github.com/user-attachments/assets/bb2efabe-ffff-4098-ba58-45d1e68a6aaf)](https://youtu.be/tYm2rQpkOcg)

▶ **[Assista à montagem completa no YouTube](https://youtu.be/tYm2rQpkOcg)**: cada passo abaixo, em um celular real.

</div>

---

> **Sobre este repositório:** é uma cópia do projeto original
> **[mayukh4/linux-android](https://github.com/mayukh4/linux-android)**, mantida por
> **[Promes101](https://github.com/Promes101)**. Os comandos de instalação já apontam
> para esta cópia. Todo o crédito ao autor original (Mayukh Bagchi), sob licença
> **MIT** — veja [LICENSE](LICENSE).
>
> Prefere um guia separado, só com o passo a passo? Veja **[INSTALAR.md](INSTALAR.md)**.

---

## Início rápido: 3 passos

**1. Instale dois apps.** [Termux pelo F-Droid](https://f-droid.org/en/packages/com.termux/) (não o da Play Store) e o [app Termux:X11](https://github.com/termux/termux-x11/releases) (APK mais recente na página de releases).

**2. Abra o Termux e cole isto:**

```bash
termux-wake-lock; pkg upgrade -y && curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/termux-linux-setup.sh | bash
```

Escolha um desktop quando perguntado (pressione Enter para XFCE4). Leva de 10 a 30 minutos.

**3. Inicie o desktop:**

```bash
bash ~/start-linux.sh
```

Depois abra o app **Termux:X11**. É isso.

> **Quer um servidor de casa inteligente em vez disso?** Mesma coisa, outro script:
> ```bash
> termux-wake-lock; pkg upgrade -y && curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/setup-homeassistant.sh | bash
> ```
> Depois `bash ~/start-homeassistant.sh` e abra `http://<ip-do-celular>:8123`. [Detalhes abaixo](#home-assistant-servidor-de-casa-inteligente).

Se algo der errado, veja [Problemas comuns](#problemas-comuns). Se isso te poupou de comprar um Raspberry Pi, uma estrela ajuda outras pessoas a encontrar o projeto.

---

## Índice

- [O que você ganha](#o-que-você-ganha)
- [Funciona no meu celular?](#funciona-no-meu-celular)
- [Qual a diferença do Andronix / UserLAnd?](#qual-a-diferença-do-andronix--userland)
- [Instalação, passo a passo](#instalação-passo-a-passo)
- [Qual desktop escolher?](#qual-desktop-escolher)
- [Aceleração de GPU (Turnip + Zink)](#aceleração-de-gpu-turnip--zink)
- [SSH: acesse o celular pelo PC](#ssh-acesse-o-celular-pelo-pc)
- [ADB no próprio celular (sem PC)](#adb-no-próprio-celular-sem-pc)
- [Apps Windows (Wine)](#apps-windows-wine)
- [Deixe com visual de macOS](#deixe-com-visual-de-macos)
- [Home Assistant: servidor de casa inteligente](#home-assistant-servidor-de-casa-inteligente)
- [Problemas comuns](#problemas-comuns)
- [Perguntas frequentes (FAQ)](#perguntas-frequentes-faq)
- [Notas avançadas](#notas-avançadas)
- [Contribuindo](#contribuindo)

---

## O que você ganha

| | Desktop Linux | Servidor de casa inteligente |
|---|---|---|
| **Script** | `termux-linux-setup.sh` | `setup-homeassistant.sh` |
| **O que é** | Desktop gráfico completo no celular, acelerado por GPU em Snapdragon | Home Assistant Core + HACS opcional, rodando 24/7 |
| **Inclui** | XFCE4 / LXQt / MATE / KDE Plasma, Firefox, VLC, Python 3, Git, SSH, Wine opcional | Container Ubuntu, venv Python, scripts de iniciar/parar/atualizar |
| **Ideal para** | Aprender Linux, desenvolvimento Python, servidor SSH, navegação, mídia | Luzes e tomadas inteligentes, automações, painéis |
| **Tempo** | 10–30 min | 15–45 min |

Os dois scripts:

- **Sem root.** Tudo roda como um app Android normal.
- **Podem ser rodados de novo sem medo.** O que já está instalado é pulado; os atalhos são recriados.
- **Mostram progresso ao vivo.** Cada pacote exibe um cronômetro e a última linha do apt, então um download grande não parece travado.
- **Registram tudo** em `~/termux-setup.log`.
- **Rodam sem perguntas** com flags (`--de kde --no-wine -y`), veja [abaixo](#instalação-passo-a-passo).

Você pode rodar os dois no mesmo celular. Eles não conflitam.

---

## Funciona no meu celular?

Você precisa de:

- Celular ou tablet Android **7+ arm64 (64 bits)**. Quase tudo dos últimos ~8 anos.
- **3 GB+ de RAM** (4 GB+ para KDE Plasma).
- **5–10 GB livres** (mais com Wine).
- Um **Qualcomm Snapdragon** (GPU Adreno) ganha aceleração de hardware completa. Mali, PowerVR e outros também funcionam, com renderização por software — nesse caso escolha XFCE4 ou LXQt.

Verifique a GPU no Termux: `getprop ro.hardware.egl`. Se aparecer `adreno`, você tem aceleração Turnip.

### Aparelhos testados

| Aparelho | Android | GPU | O que rodou | Notas |
|---|---|---|---|---|
| OnePlus 5T | LineageOS | Adreno 540 | Desktop (XFCE4) | Usado no vídeo |
| OnePlus 7 Pro (GM1917) | 12 | Adreno 640 | Desktop (XFCE4) | [#10](https://github.com/mayukh4/linux-android/issues/10) |
| Samsung Galaxy S25 (SM-S931B) | 16 | Adreno 830 | Desktop | Aceleração Turnip funciona, [#4](https://github.com/mayukh4/linux-android/issues/4) |
| Samsung Galaxy Tab A8 | 14 | Mali | Home Assistant + HACS | [#2](https://github.com/mayukh4/linux-android/issues/2) |

**Testou em outro aparelho?** [Adicione o seu](https://github.com/mayukh4/linux-android/issues/new?template=device_report.yml). Um relato de uma linha ajuda a próxima pessoa mais do que você imagina.

---

## Qual a diferença do Andronix / UserLAnd?

A maioria dos apps de "Linux no Android" roda uma distro completa dentro do **proot** e mostra tudo por **VNC**. Funciona, mas todo app passa por uma camada de tradução e a GPU fica parada.

| | **Este repositório** | Distro proot típica (Andronix, UserLAnd, …) |
|---|---|---|
| Desktop roda como | Pacotes nativos do Termux | Uma distro Linux dentro do proot |
| Tela | Termux:X11 (servidor X direto) | Geralmente VNC |
| GPU | **Aceleração Turnip + Zink** em Adreno | Geralmente renderização por software |
| Root | Não precisa | Não precisa |
| Custo | Grátis, MIT, um script bash aberto que você pode ler | Varia |
| Home Assistant | Incluído (segundo script) | Não |

O Home Assistant é o único caso em que este repositório usa proot (um container Ubuntu), porque o HA precisa de um Python glibc.

---

## Instalação, passo a passo

O [início rápido](#início-rápido-3-passos) é tudo que a maioria precisa. Aqui está a mesma coisa, com a explicação do porquê.

### 1. Instale os apps

| App | Onde baixar |
|---|---|
| **Termux** | [F-Droid](https://f-droid.org/en/packages/com.termux/) ou [releases do GitHub](https://github.com/termux/termux-app/releases). **Não use o da Play Store**, que está anos desatualizado e não instala os pacotes atuais. |
| **Termux:X11** | [Releases do GitHub](https://github.com/termux/termux-x11/releases), APK mais recente |

Conceda as permissões que os dois apps pedirem.

### 2. Atualize o Termux primeiro

```bash
termux-wake-lock
pkg upgrade -y
```

O `termux-wake-lock` impede o Android de suspender o Termux quando a tela apaga no meio da instalação. O `pkg upgrade` atualiza o sistema base primeiro, o que evita um crash conhecido de `libpcre` / `libandroid-selinux`. Se a atualização perguntar sobre arquivos de configuração, pressione Enter para manter o padrão.

### 3. Rode o script

```bash
curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/termux-linux-setup.sh | bash
```

Ele pergunta duas coisas: qual desktop você quer e se deseja Wine. Todo o resto é automático.

Prefere ler o script antes de executar? Bom hábito:

```bash
curl -O https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/termux-linux-setup.sh
less termux-linux-setup.sh
bash termux-linux-setup.sh
```

<details>
<summary><b>Instalação sem perguntas (unattended)</b></summary>

```bash
curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/termux-linux-setup.sh | bash -s -- --de kde --no-wine -y
```

| Flag | Significado |
|---|---|
| `--de xfce\|lxqt\|mate\|kde` | Desktop a instalar (padrão `xfce`) |
| `--wine` / `--no-wine` | Suporte a apps Windows (padrão: não) |
| `-y`, `--yes` | Não perguntar nada |
| `-h`, `--help` | Mostrar todas as opções |

O `setup-homeassistant.sh` aceita `--hacs` / `--no-hacs` e `-y` do mesmo jeito.
</details>

### 4. Inicie e pare o desktop

```bash
bash ~/start-linux.sh    # depois abra o app Termux:X11
bash ~/stop-linux.sh
```

### O que é instalado

| Componente | Detalhes |
|---|---|
| **Termux:X11** | Servidor gráfico que renderiza o desktop na tela |
| **Ambiente desktop** | XFCE4, LXQt, MATE ou KDE Plasma |
| **Mesa + Zink** | OpenGL sobre Vulkan, para gráficos acelerados |
| **Turnip** | Driver Vulkan open source para Qualcomm Adreno (se detectado) |
| **D-Bus** | Barramento de sessão que os ajustes de todo desktop precisam |
| **PulseAudio** | Áudio |
| **Firefox, VLC** | Navegador e player de mídia |
| **Git, wget, curl, Python 3 + pip** | Básico para desenvolvimento |
| **OpenSSH** | Servidor e cliente SSH |
| **Wine** *(opcional)* | Apps Windows x86 via Hangover + Box64 |

---

## Qual desktop escolher?

| # | Desktop | Melhor para | Consumo |
|---|---|---|---|
| 1 | **XFCE4** *(padrão)* | A maioria. Rápido, personalizável, dock estilo macOS | Baixo–médio |
| 2 | **LXQt** | Celulares antigos ou com pouca RAM (2–3 GB) | Muito baixo |
| 3 | **MATE** | Visual de desktop clássico | Médio |
| 4 | **KDE Plasma** | Só celulares potentes, visual estilo Windows 11 | Alto |

Na dúvida? **XFCE4.**

---

## Aceleração de GPU (Turnip + Zink)

O script detecta a GPU pelas propriedades de hardware, não pela marca. A Samsung vende celulares com Adreno e com Mali dependendo da região, então a marca não diz nada.

- **Qualcomm Adreno (Snapdragon):** driver Vulkan open source **Turnip** + **Zink** (OpenGL sobre Vulkan). Desempenho quase nativo.
- **Mali / outros:** **Zink + SwRast** (Vulkan por software). Funciona, mas fique em XFCE4 ou LXQt.

O Zink vem do pacote `mesa` do próprio Termux (`$PREFIX/lib/dri/zink_dri.so`, incluído desde o Mesa 23). O script só recorre ao build de terceiros `mesa-zink` se o seu Mesa não tiver Zink ou se você já tiver `mesa-zink` de uma execução anterior. As duas pilhas têm os mesmos nomes de arquivo e não podem ser misturadas.

O ambiente da GPU fica em `~/.config/linux-gpu.sh` e é carregado a cada `start-linux.sh`. Veja o que está sendo usado, de um terminal dentro do desktop:

```bash
vulkaninfo --summary | head -30                       # qual driver Vulkan carregou
glxinfo -B | grep -i "renderer\|opengl version"       # deve dizer "zink"
```

---

## SSH: acesse o celular pelo PC

O OpenSSH já está instalado. No Termux (o app normal, não dentro do desktop):

```bash
sshd                                  # inicia o servidor
passwd                                # define uma senha
whoami                                # seu usuário, ex.: u0_a123
ip addr show wlan0 | grep 'inet '     # seu IP, ex.: 192.168.1.42
```

No PC:

```bash
ssh u0_a123@192.168.1.42 -p 8022
```

O Termux usa a porta **8022**, não a 22 (portas abaixo de 1024 precisam de root).

<details>
<summary>Login mais curto, transferência de arquivos, sshd sempre ligado e chave SSH</summary>

**`~/.ssh/config` no PC:**

```
Host meucelular
    HostName 192.168.1.42
    User u0_a123
    Port 8022
```

Agora é só `ssh meucelular`.

**Copiar arquivos:**

```bash
scp -P 8022 meuArquivo.txt u0_a123@192.168.1.42:~/     # PC → celular
scp -P 8022 u0_a123@192.168.1.42:~/algumArquivo.txt ./  # celular → PC
```

Qualquer cliente SFTP (FileZilla, Cyberduck) funciona no mesmo IP e porta.

**Iniciar o sshd sempre que o Termux abrir:**

```bash
echo 'sshd 2>/dev/null' >> ~/.bashrc
```

**Login sem senha:** no PC, `ssh-keygen -t ed25519`, depois `ssh-copy-id -p 8022 u0_a123@192.168.1.42`.
</details>

---

## ADB no próprio celular (sem PC)

O Termux pode rodar `adb` contra o **próprio celular** pela Depuração sem fio do Android (Android 11+). Útil para corrigir o [phantom process killer](#problemas-comuns) sem computador, conceder permissões ou automatizar o celular pelo Termux.

```bash
pkg install android-tools
```

1. Ative **Opções do desenvolvedor → Depuração sem fio** (o celular precisa estar no Wi-Fi).
2. Toque em **Parear dispositivo com código**. Use tela dividida (ou uma janela flutuante) para ver o código e o Termux ao mesmo tempo.
3. No Termux, com a porta e o código mostrados na tela:
   ```bash
   adb pair localhost:<porta-de-pareamento> <código>
   adb connect localhost:<porta-mostrada-na-tela>
   adb shell
   ```

Agora você tem uma sessão ADB no celular, a partir do próprio celular.

---

## Apps Windows (Wine)

Se você disse sim ao Wine, recebe **Hangover Wine** com **Box64**, que traduz chamadas Windows x86 para ARM64. Ferramentas e utilitários simples costumam funcionar; programas pesados e jogos geralmente não. Rode `winecfg` em um terminal dentro do desktop, ou use o atalho Wine Config.

---

## Deixe com visual de macOS

O XFCE já vem com o dock Plank. Adicione um tema e ícones estilo macOS em um terminal dentro do desktop:

```bash
pkg install papirus-icon-theme
mkdir -p ~/.themes ~/.local/share/plank/themes
curl -fsSL https://raw.githubusercontent.com/vinceliuice/WhiteSur-gtk-theme/master/release/WhiteSur-Dark.tar.xz | tar -xJ -C ~/.themes
cp -r ~/.themes/WhiteSur-Dark/plank ~/.local/share/plank/themes/WhiteSur-Dark

xfconf-query -c xsettings -p /Net/ThemeName     -s WhiteSur-Dark
xfconf-query -c xfwm4     -p /general/theme     -s WhiteSur-Dark
xfconf-query -c xsettings -p /Net/IconThemeName -s Papirus-Dark
```

Para o tema do dock, **Ctrl + clique direito no Plank → Preferences → Theme → WhiteSur-Dark**. Troque `Dark` por `Light` se preferir. Tema de [vinceliuice/WhiteSur-gtk-theme](https://github.com/vinceliuice/WhiteSur-gtk-theme).

---

## Home Assistant: servidor de casa inteligente

Transforme seu celular antigo em um **hub de casa inteligente sempre ligado** para luzes, tomadas e outros dispositivos Wi-Fi, acessível de qualquer navegador da sua rede. O Home Assistant Core roda em um container Ubuntu leve (proot-distro). Sem root, sem nuvem para dispositivos locais.

### Instalar

```bash
termux-wake-lock; pkg upgrade -y && curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/setup-homeassistant.sh | bash
```

Sem perguntas: `... | bash -s -- --hacs -y`. Leva **15–45 minutos**; a parte lenta é compilar as dependências Python do HA.

### Iniciar, parar, atualizar

```bash
bash ~/start-homeassistant.sh
bash ~/stop-homeassistant.sh
bash ~/upgrade-homeassistant.sh   # versão mais nova compatível com o Python do container
```

Depois abra **`http://<ip-do-celular>:8123`** em qualquer dispositivo no Wi-Fi (`ip addr show wlan0 | grep 'inet '` mostra o IP). O primeiro start leva **5–10 minutos**; você cria a conta de administrador no navegador.

### Mantenha rodando 24/7

O Android mata processos do Termux em segundo plano a menos que você mantenha um wake lock:

```bash
# Rodar em segundo plano
termux-wake-lock
nohup bash ~/start-homeassistant.sh > ~/hass.log 2>&1 &

# Ou iniciar sempre que o Termux abrir
echo 'termux-wake-lock && nohup bash ~/start-homeassistant.sh > ~/hass.log 2>&1 &' >> ~/.bashrc
```

Deixe no carregador e vira um servidor dedicado. Também desligue a otimização de bateria do Termux (Configurações → Apps → Termux → Bateria → Sem restrições).

### O que ele controla

| Tipo de dispositivo | Exemplos | Como conecta |
|---|---|---|
| Luzes Wi-Fi | TP-Link Kasa, Govee, LIFX | IP direto na sua rede |
| Tomadas Wi-Fi | TP-Link Kasa, Wemo | IP direto na sua rede |
| Dispositivos de nuvem | Tuya / Smart Life, Govee | API da nuvem |
| Dispositivos Bluetooth | Termômetros, rastreadores, fechaduras | Via [proxy Bluetooth ESPHome](#bluetooth-sensores-e-zigbee) |
| Zigbee | Lâmpadas, sensores, interruptores | Via [coordenador Zigbee de rede](#bluetooth-sensores-e-zigbee) |

### Limitações no Android

- **Sem Bluetooth direto.** O HA acessa Bluetooth via BlueZ, que o Termux e o proot não alcançam. Use um proxy Bluetooth, veja abaixo.
- **Sem dongles USB.** Sticks Zigbee/Z-Wave precisam de root e suporte do kernel. Use um coordenador de rede.
- **Sem descoberta automática (mDNS).** O Android 10+ bloqueia `/proc/net/dev`, o que quebra o Zeroconf. Adicione dispositivos por IP ou por integração de nuvem.
- **Sem add-ons.** Este é o HA Core, não o HA OS, então add-ons baseados em Docker não rodam. As 2000+ integrações nativas e o HACS funcionam.

### Bluetooth, sensores e Zigbee

- **Bluetooth: proxy ESPHome.** Grave um ESP32 de ~US$ 5 com o [Bluetooth proxy do ESPHome](https://esphome.io/components/bluetooth_proxy.html) (um clique pelo navegador em [esphome.github.io/bluetooth-proxies](https://esphome.github.io/bluetooth-proxies/)). Ele entra no seu Wi-Fi e o HA o encontra pela integração ESPHome. O alcance é melhor que o do celular de qualquer forma.
- **Sensores do próprio celular:** instale o [app Home Assistant Companion](https://companion.home-assistant.io/) no mesmo celular e aponte para `http://127.0.0.1:8123`. Bateria, estado de carga, Wi-Fi, sensor de luz e mais aparecem como entidades. O sensor Beacon Monitor também reporta iBeacons que o celular vê.
- **Zigbee sem USB:** um coordenador de rede (SMLIGHT SLZB-06, TubesZB e similares) conecta por Ethernet/Wi-Fi. No ZHA, use `socket://<ip-do-coordenador>:6638` como caminho serial.

### HACS (loja da comunidade)

O [HACS](https://www.hacs.xyz) adiciona integrações, temas e cards de painel da comunidade. O script de instalação oferece instalá-lo.

> **Instale o HACS antes de qualquer outra integração personalizada.** Se `custom_components/` já tiver integrações instaladas à mão, remova-as antes, senão o HACS pode acabar quebrado.

Para instalar depois, manualmente:

```bash
proot-distro login ubuntu -- sh -c "cd ~/hass-config && wget -O - https://get.hacs.xyz | bash -"
```

Reinicie o Home Assistant e vá em **Configurações → Dispositivos e serviços → + Adicionar integração → HACS**, marque os avisos e autorize com o GitHub. [Documentação de configuração do HACS](https://www.hacs.xyz/docs/use/configuration/basic/).

### Adicionando dispositivos

**TP-Link Kasa:** anote o IP do dispositivo no app Kasa (Configurações do dispositivo → Informações do dispositivo), depois no HA vá em **Configurações → Dispositivos e serviços → + Adicionar integração → TP-Link Kasa Smart** e informe o IP. Como o mDNS não funciona no Android, sempre adicione por IP.

**Tuya / Smart Life:** crie uma conta gratuita em [iot.tuya.com](https://iot.tuya.com) → **Cloud Project** (escolha o data center, adicione a API **Smart Home**) → **Devices → Link Tuya App Account** e escaneie o QR code com o app Smart Life. Depois, no HA, adicione a integração **Tuya** com seu Access ID e Secret.

### Por que estou em uma versão mais antiga do Home Assistant?

O `pip` instala a versão mais nova cujo `requires-python` é atendido pelo Python do seu container, e para aí. Não é uma instalação falhada:

| Python do container | Home Assistant mais novo que você pode rodar |
|---|---|
| 3.12 | 2025.1.x |
| 3.13.0 – 3.13.1 | 2025.5.x |
| 3.13.2+ | **2026.2.x** |
| 3.14.2+ | 2026.3 e mais recentes |

O `proot-distro install ubuntu` acompanha uma versão rolling do Ubuntu, então seu Python depende de quando você instalou. O `bash ~/upgrade-homeassistant.sh` mostra a versão do Python e avisa se você chegou ao limite.

<details>
<summary>Avançado: ultrapassar o limite com um Python mais novo</summary>

Não é automatizado, porque troca o interpretador embaixo de uma instalação funcionando. Faça backup de `~/hass-config` primeiro.

```bash
proot-distro login ubuntu

# 1. Baixe um CPython 3.14 standalone (sem PPA, sem compilar)
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv python install 3.14

# 2. Crie um venv novo nele, mantendo o antigo no lugar
uv venv --python 3.14 ~/hass-venv-314
~/hass-venv-314/bin/python -m pip install --upgrade pip wheel setuptools
uv pip install --python ~/hass-venv-314/bin/python homeassistant

# 3. Teste com sua configuração atual antes de trocar
~/hass-venv-314/bin/hass -c ~/hass-config
```

Se iniciar sem erros, aponte o `~/start-homeassistant.sh` para `hass-venv-314/bin/hass`. Se não, seu `~/hass-venv` antigo continua intacto.

O Home Assistant Core (método Python/venv) foi [descontinuado pelo projeto em 2025](https://www.home-assistant.io/blog/2025/05/22/deprecating-core-and-supervised-installation-methods-and-32-bit-systems/). Ele ainda funciona e ainda recebe versões; só não é mais oficialmente suportado. Em um celular, é a única opção realista, já que o HA OS e o HA Container precisam de Docker ou hardware dedicado.
</details>

---

## Problemas comuns

**Travado no passo 9 ("Creating startup scripts") / "No valid command specified"**
Um bug das versões do final de outubro a dezembro de 2026: um comentário dentro do template do launcher executava `termux-x11` enquanto o script o escrevia, e isso nunca retorna. Já foi corrigido. Pressione `Ctrl+C`, baixe uma cópia nova e rode de novo. Tudo que já foi instalado é pulado:

```bash
curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/termux-linux-setup.sh | bash
```

**A instalação parece travada em outro passo**
Pacotes grandes (KDE Plasma, Firefox, Wine) têm centenas de MB e podem levar mais de 10 minutos. Se a linha ao lado do cronômetro continua mudando, está funcionando. Se nada se mover por 5 minutos, o script avisa. Então:

- Mantenha o Termux em primeiro plano com a tela ligada e confirme que o `termux-wake-lock` está ativo.
- Acompanhe o log ao vivo em uma segunda sessão do Termux (deslize da borda esquerda → New session): `tail -f ~/termux-setup.log`
- `Ctrl+C` e rode de novo. Pacotes instalados são pulados.
- Espelho lento? Escolha outro com `termux-change-repo`.

**Termux fecha com "[Process completed (signal 9)]" (Android 12+)**
O "phantom process killer" do Android mata processos iniciados pelo Termux. No **Android 14+**: *Opções do desenvolvedor → Desativar restrições de processos filhos*. No **Android 12–13**, rode isto uma vez, de um PC com [ADB](https://developer.android.com/tools/adb) ou [do próprio Termux](#adb-no-próprio-celular-sem-pc):

```bash
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent; /system/bin/device_config put activity_manager max_phantom_processes 2147483647"
```

**O script sai no meio sem um erro claro**
Veja `~/termux-setup.log`. O resultado de cada pacote é registrado; as últimas linhas indicam qual falhou.

**"library not found" / "cannot link executable" durante a instalação**
É o crash do libpcre. Feche o Termux completamente, abra de novo, rode `pkg upgrade -y` e rode o script outra vez.

**O desktop não aparece depois de `start-linux.sh`**
Abra o app Termux:X11. O desktop é renderizado lá, não no terminal do Termux.

**Tela preta no Termux:X11**
Rode `bash ~/stop-linux.sh` e depois `bash ~/start-linux.sh`. O KDE Plasma leva 20–30 segundos a mais que os outros no primeiro boot.

**"Unable to contact settings server" / "Failed to connect to socket .../dbus-XXXX: Connection refused"**
Falta o barramento de sessão do D-Bus, ou há um socket morto de uma sessão encerrada à força. O `start-linux.sh` atual limpa o estado antigo e inicia um barramento novo. Em uma instalação antiga, rode o `termux-linux-setup.sh` de novo para regenerar os launchers, ou faça à mão:

```bash
pkg install dbus
pkill -9 -f dbus-daemon
rm -rf ~/.dbus "$PREFIX"/tmp/dbus-*
mkdir -p "$PREFIX/var/run/dbus"
export DBUS_SESSION_BUS_ADDRESS="unix:path=$PREFIX/var/run/dbus/session_bus_socket"
dbus-daemon --session --address="$DBUS_SESSION_BUS_ADDRESS" --nopidfile --fork
```

**Erros de Vulkan / Mesa: "Conflicts: vulkan-loader-android" ou "trying to overwrite libvulkan_freedreno.so"**
Corrigido no script atual, que instala `vulkan-loader-generic` e mantém uma única pilha Mesa. Em uma instalação antiga a aceleração de GPU provavelmente ainda funcionava; esses erros eram barulhentos, mas não fatais. Rodar o script de novo limpa isso.

**"unmet dependencies" ou "Conflicts" em algum outro pacote**
Abra uma issue com o log, o modelo do aparelho e a versão do Android.

**Áudio não funciona**
Espere 5–10 segundos depois que o desktop aparecer; o PulseAudio leva um momento na primeira vez.

**SSH "connection refused"**
Confirme que o `sshd` está rodando (`pgrep sshd`) e que você está usando a porta 8022.

**Wine não abre**
O Wine precisa do desktop rodando. Inicie o desktop primeiro e depois rode `winecfg` em um terminal dentro dele.

**Home Assistant: `pip install homeassistant` falha com erros de compilação**
Falta uma dependência de build. Rode `proot-distro login ubuntu`, confira se `python3-dev`, `libffi-dev`, `libssl-dev` e `cargo` estão instalados, depois `~/hass-venv/bin/pip install homeassistant`.

**Home Assistant: painel não carrega na porta 8123**
O primeiro start leva 5–10 minutos. Rode `bash ~/start-homeassistant.sh` em primeiro plano e acompanhe a saída. Celular e navegador precisam estar no mesmo Wi-Fi.

**Home Assistant: "address already in use"**
Há outra instância rodando. Rode `bash ~/stop-homeassistant.sh` primeiro.

**Home Assistant: dispositivos não são descobertos automaticamente**
Esperado no Android 10+ (sem mDNS). Adicione os dispositivos por IP ou por uma integração de nuvem.

---

## Perguntas frequentes (FAQ)

**Preciso de root?** Não. Nenhum dos scripts usa root.

**Funciona em Samsung / Pixel / Xiaomi / tablets?** Qualquer aparelho Android 7+ arm64 com 3 GB+ de RAM deve funcionar. Snapdragon ganha aceleração de hardware; os outros usam renderização por software. Veja [aparelhos testados](#aparelhos-testados).

**Posso usar o Termux da Play Store?** Não. Ele está desatualizado há anos. Use o F-Droid ou os [releases do GitHub](https://github.com/termux/termux-app/releases).

**Teclado, mouse, monitor externo?** Sim. Teclados e mouses Bluetooth ou USB funcionam no Termux:X11, e celulares com DisplayPort via USB-C (ou Samsung DeX) podem colocar o desktop em um monitor.

**Posso rodar Ubuntu / Debian / Arch em vez disso?** O script do desktop usa pacotes nativos do Termux de propósito, porque é isso que faz a aceleração de GPU funcionar. Se você precisa especificamente de uma distro glibc, o `proot-distro` é o caminho, mas espere renderização por software.

**Como desinstalar?** `bash ~/stop-linux.sh`, depois `pkg uninstall <nome>`, ou limpe os dados do app Termux para começar do zero. Para o Home Assistant: `proot-distro remove ubuntu` e apague `~/hass-config`.

**O que dá para fazer com isso?** Aprender Linux sem comprar um PC, rodar projetos Python, usar o celular como servidor SSH de desenvolvimento, servir arquivos na rede ou rodar Home Assistant 24/7 no carregador. Há uma pequena demo Flask em [`examples/`](examples/).

---

## Notas avançadas

<details>
<summary>Personalizar as flags da GPU</summary>

`~/.config/linux-gpu.sh` é carregado a cada início do desktop. Ajustes comuns:

```bash
export GALLIUM_DRIVER=llvmpipe        # força renderização por software (depuração)
export MESA_DEBUG=1                   # saída de depuração do Mesa
export MESA_GL_VERSION_OVERRIDE=3.3   # muda a versão de OpenGL reportada
```
</details>

<details>
<summary>Iniciar o desktop automaticamente quando o Termux abrir</summary>

```bash
echo 'bash ~/start-linux.sh' >> ~/.bashrc
```
</details>

<details>
<summary>Como funciona o instalador à prova de conflitos</summary>

O Termux tem pacotes que conflitam de forma dura (`vulkan-loader-android` e `vulkan-loader-generic` declaram `Conflicts` mútuo). O `apt-get` normal falha nisso e encerraria o script no meio. O `safe_install_pkg` lê os metadados de cada pacote antes:

1. **Já instalado ou já fornecido** → pula. `vulkan-loader-generic` *fornece* `vulkan-loader-android`.
2. **Restrições de versão são respeitadas.** `Conflicts: ndk-sysroot (<< 23b-6)` só vale abaixo de `23b-6`, verificado com `dpkg --compare-versions`.
3. **Substituições passam.** Um pacote que `Replaces:`/`Provides:` o que conflita é uma troca suportada; o apt resolve.
4. **Conflitos reais são pulados** com um aviso, e o script continua.
</details>

<details>
<summary>Caminhos personalizados do Termux</summary>

Nada fixa `/data/data/com.termux/...`; os scripts usam `$PREFIX` e `$HOME`. Então também funcionam em instalações não padrão, como o Termux em um perfil secundário de usuário do Android.
</details>

---

## Contribuindo

PRs e issues são bem-vindos no projeto original. O mais útil de tudo são relatos de hardware que o autor não tem. [Adicione seu aparelho](https://github.com/mayukh4/linux-android/issues/new?template=device_report.yml) ou [abra um bug](https://github.com/mayukh4/linux-android/issues/new?template=bug_report.yml) com `~/termux-setup.log` anexado. Veja [CONTRIBUTING.md](CONTRIBUTING.md) e o [changelog](CHANGELOG.md).

**Traduções:** [English](README.en.md), [中文](README.zh.md). Outras são bem-vindas.

## Apoie o projeto

Se isso te poupou de comprar um Raspberry Pi, você pode [apoiar o autor original no GitHub](https://github.com/sponsors/mayukh4). Dar uma estrela no repositório também ajuda, pois é o que coloca o projeto na frente da próxima pessoa tentando fazer isso.

## Licença

MIT. Use e modifique livremente.
