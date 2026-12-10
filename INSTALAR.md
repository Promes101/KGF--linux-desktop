# KGF Linux Desktop — guia de instalação em português

Transforme um celular ou tablet Android antigo em um **desktop Linux completo**
(XFCE, LXQt, MATE ou KDE Plasma) ou em um **servidor Home Assistant 24 horas**,
usando o **Termux** — **sem root, sem PC e sem nuvem**.

Este repositório é uma cópia do projeto original
**[mayukh4/linux-android](https://github.com/mayukh4/linux-android)**, mantida por
**[Promes101](https://github.com/Promes101)**. Todo o crédito ao autor original,
Mayukh Bagchi. Licença **MIT** (veja [LICENSE](LICENSE)).

> **Resumo em 3 passos:** instale o Termux (F-Droid) e o Termux:X11; rode o
> instalador; abra o Termux:X11. O resto deste guia explica cada passo.

---

## Índice

- [O que você vai precisar](#o-que-você-vai-precisar)
- [1) Instalar os dois apps](#1-instalar-os-dois-apps)
- [2) Preparar o Termux](#2-preparar-o-termux)
- [3) Rodar o instalador](#3-rodar-o-instalador)
- [4) Escolher o desktop](#4-escolher-o-desktop)
- [5) Iniciar o desktop](#5-iniciar-o-desktop)
- [6) Conferir a aceleração da GPU](#6-conferir-a-aceleração-da-gpu)
- [Extras: SSH, Wine, visual macOS, ADB](#extras-ssh-wine-visual-macos-adb)
- [Home Assistant (servidor de casa inteligente)](#home-assistant-servidor-de-casa-inteligente)
- [Atualizar, reinstalar e desinstalar](#atualizar-reinstalar-e-desinstalar)
- [Problemas comuns](#problemas-comuns)
- [Dicas de uso e segurança](#dicas-de-uso-e-segurança)
- [Créditos e licença](#créditos-e-licença)

---

## O que você vai precisar

| Item | Recomendado |
|---|---|
| Celular/tablet | Android **7 ou superior**, **arm64** (64 bits) |
| Memória RAM | **3 GB+** (4 GB+ para KDE Plasma) |
| Espaço livre | **5–10 GB** (mais com Wine) |
| Rede | Wi-Fi para baixar os pacotes |
| Bateria | Deixe no carregador durante a instalação |

Quase todo aparelho dos últimos ~8 anos serve. Para saber o tipo de GPU, abra o
Termux e rode:

```bash
getprop ro.hardware.egl
```

- Se aparecer **`adreno`** (Qualcomm Snapdragon): aceleração de hardware com
  **Turnip + Zink**, bem rápido.
- Se aparecer outra coisa (Mali, PowerVR…): funciona com renderização por
  software. Nesse caso prefira **XFCE4** ou **LXQt**.

> ⚠️ **Não use o Termux da Play Store.** Ele está desatualizado há anos e não
> instala os pacotes atuais. Use o **F-Droid** (link abaixo).

---

## 1) Instalar os dois apps

| App | De onde baixar |
|---|---|
| **Termux** | [F-Droid](https://f-droid.org/en/packages/com.termux/) ou [releases do GitHub](https://github.com/termux/termux-app/releases) — **nunca** da Play Store |
| **Termux:X11** | [releases do Termux:X11](https://github.com/termux/termux-x11/releases) — pegue o APK mais recente |

1. Baixe e instale o **Termux**.
2. Baixe e instale o **Termux:X11**.
3. Se o Android pedir, permita **instalar apps desconhecidos** para o navegador
   ou gerenciador de arquivos usado no download.
4. Abra os dois apps uma vez e aceite as permissões solicitadas.

> O Termux:X11 é o “monitor” onde o desktop aparece. O Termux é o terminal onde
> você roda os comandos.

---

## 2) Preparar o Termux

Abra o **Termux** e cole os comandos abaixo, um bloco por vez:

```bash
termux-wake-lock
pkg upgrade -y
```

- **`termux-wake-lock`** impede o Android de suspender o Termux quando a tela
  apaga durante a instalação.
- **`pkg upgrade -y`** atualiza a base do Termux. Se aparecer uma pergunta sobre
  arquivos de configuração, pressione **Enter** para manter o padrão.

Mantenha o Termux **aberto e com a tela ligada** durante a instalação. Se quiser,
ative “Sem restrições” de bateria para o Termux nas configurações do Android.

---

## 3) Rodar o instalador

Ainda no Termux, rode:

```bash
curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/termux-linux-setup.sh | bash
```

O instalador pergunta **duas coisas**:

1. **Qual desktop** você quer (Enter = XFCE4).
2. Se quer **Wine** (suporte a apps Windows) — o padrão é **não**.

O resto é automático. A instalação leva de **10 a 30 minutos** e mostra o
progresso de cada pacote. Tudo fica registrado em `~/termux-setup.log`.

> **Prefere ler o script antes de executar?** Boa prática:
>
> ```bash
> curl -O https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/termux-linux-setup.sh
> less termux-linux-setup.sh
> bash termux-linux-setup.sh
> ```

### Instalação sem perguntas (opcional)

```bash
curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/termux-linux-setup.sh | bash -s -- --de xfce --no-wine -y
```

| Opção | O que faz |
|---|---|
| `--de xfce\|lxqt\|mate\|kde` | escolhe o desktop (padrão `xfce`) |
| `--wine` / `--no-wine` | instala ou não o suporte a apps Windows |
| `-y` / `--yes` | não faz perguntas |
| `-h` / `--help` | mostra todas as opções |

> O script pode ser rodado de novo quantas vezes quiser: o que já está instalado
> é pulado e os atalhos são recriados. É a forma mais fácil de consertar uma
> instalação interrompida.

### O que é instalado

| Componente | Para quê |
|---|---|
| Termux:X11 | servidor gráfico que mostra o desktop |
| XFCE4 / LXQt / MATE / KDE | ambiente de desktop |
| Mesa + Zink | OpenGL sobre Vulkan (gráficos acelerados) |
| Turnip | driver Vulkan para Adreno (quando detectado) |
| D-Bus | necessário para os ajustes do desktop |
| PulseAudio | áudio |
| Firefox e VLC | navegador e player de mídia |
| Git, wget, curl, Python 3 + pip | ferramentas de desenvolvimento |
| OpenSSH | servidor e cliente SSH |
| Wine (opcional) | apps Windows x86 via Hangover + Box64 |

---

## 4) Escolher o desktop

| Desktop | Indicado para | Consumo |
|---|---|---|
| **XFCE4** (padrão) | maioria das pessoas; rápido e personalizável | baixo–médio |
| **LXQt** | celulares antigos ou com 2–3 GB de RAM | muito baixo |
| **MATE** | quem gosta do visual clássico | médio |
| **KDE Plasma** | celulares potentes; visual estilo Windows 11 | alto |

**Na dúvida, escolha XFCE4.**

---

## 5) Iniciar o desktop

No Termux:

```bash
bash ~/start-linux.sh
```

Depois **abra o app Termux:X11**. É nele que o desktop aparece — não no terminal
do Termux.

Para parar:

```bash
bash ~/stop-linux.sh
```

- Na primeira vez pode demorar um pouco (o KDE leva 20–30 segundos a mais).
- Se a tela ficar preta, rode `bash ~/stop-linux.sh` e depois
  `bash ~/start-linux.sh` de novo.
- Para iniciar automaticamente quando o Termux abrir:

```bash
echo 'bash ~/start-linux.sh' >> ~/.bashrc
```

---

## 6) Conferir a aceleração da GPU

Abra um terminal **dentro do desktop** e rode:

```bash
vulkaninfo --summary | head -30
glxinfo -B | grep -i "renderer\|opengl version"
```

O renderizador deve mostrar **`zink`**. As configurações de GPU ficam em
`~/.config/linux-gpu.sh` e são carregadas a cada `start-linux.sh`.

Se quiser forçar renderização por software (para testar):

```bash
export GALLIUM_DRIVER=llvmpipe
```

---

## Extras: SSH, Wine, visual macOS, ADB

### SSH: acessar o celular pelo PC

O OpenSSH já vem instalado. **No Termux** (fora do desktop):

```bash
sshd
passwd
whoami
ip addr show wlan0 | grep 'inet '
```

No PC:

```bash
ssh SEU_USUARIO@IP_DO_CELULAR -p 8022
```

> O Termux usa a porta **8022** (portas abaixo de 1024 precisam de root).

Para facilitar, crie `~/.ssh/config` no PC:

```
Host meu-celular
    HostName 192.168.1.42
    User u0_a123
    Port 8022
```

E use `ssh meu-celular`. Para copiar arquivos, use `scp -P 8022 ...` ou qualquer
cliente SFTP no mesmo IP e porta.

Para o `sshd` subir junto com o Termux:

```bash
echo 'sshd 2>/dev/null' >> ~/.bashrc
```

### Wine (apps Windows)

Se marcou Wine na instalação, rode `winecfg` em um terminal **dentro do
desktop** (ou use o atalho “Wine Config”). Utilitários simples costumam
funcionar; jogos e programas pesados geralmente não.

### Visual parecido com macOS (XFCE)

Dentro do desktop:

```bash
pkg install papirus-icon-theme
mkdir -p ~/.themes ~/.local/share/plank/themes
curl -fsSL https://raw.githubusercontent.com/vinceliuice/WhiteSur-gtk-theme/master/release/WhiteSur-Dark.tar.xz | tar -xJ -C ~/.themes
cp -r ~/.themes/WhiteSur-Dark/plank ~/.local/share/plank/themes/WhiteSur-Dark

xfconf-query -c xsettings -p /Net/ThemeName     -s WhiteSur-Dark
xfconf-query -c xfwm4     -p /general/theme     -s WhiteSur-Dark
xfconf-query -c xsettings -p /Net/IconThemeName -s Papirus-Dark
```

No dock (Plank): **Ctrl + clique direito → Preferences → Theme →
WhiteSur-Dark**.

### ADB no próprio celular (sem PC)

Útil para corrigir o “phantom process killer” e testar permissões.

```bash
pkg install android-tools
```

1. Ative **Opções do desenvolvedor → Depuração sem fio** (o celular precisa
   estar no Wi-Fi).
2. Toque em **Parear dispositivo com código**. Use tela dividida para ver o
   código e o Termux ao mesmo tempo.
3. No Termux:

```bash
adb pair localhost:PORTA_DE_PAREAMENTO CODIGO
adb connect localhost:PORTA_MOSTRADA
adb shell
```

---

## Home Assistant (servidor de casa inteligente)

A segunda opção transforma o celular em um **hub Home Assistant** para luzes,
tomadas e sensores Wi-Fi, acessível pelo navegador de qualquer aparelho da casa.
O HA roda em um container Ubuntu (proot-distro); **não precisa de root**.

### Instalar

```bash
termux-wake-lock; pkg upgrade -y && curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/setup-homeassistant.sh | bash
```

Sem perguntas (com HACS):

```bash
curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/setup-homeassistant.sh | bash -s -- --hacs -y
```

Leva de **15 a 45 minutos** (a parte lenta é compilar as dependências Python do
HA).

### Iniciar, parar e atualizar

```bash
bash ~/start-homeassistant.sh
bash ~/stop-homeassistant.sh
bash ~/upgrade-homeassistant.sh
```

Depois abra **`http://IP_DO_CELULAR:8123`** em qualquer navegador da mesma rede.
O primeiro acesso leva **5–10 minutos** e você cria a conta de administrador ali.

Para descobrir o IP:

```bash
ip addr show wlan0 | grep 'inet '
```

### Deixar 24 horas no ar

```bash
termux-wake-lock
nohup bash ~/start-homeassistant.sh > ~/hass.log 2>&1 &
```

Ou automatize ao abrir o Termux:

```bash
echo 'termux-wake-lock && nohup bash ~/start-homeassistant.sh > ~/hass.log 2>&1 &' >> ~/.bashrc
```

Deixe no carregador e coloque o Termux como **“Sem restrições”** de bateria.

### Limitações no Android

- **Sem Bluetooth direto** — use um **ESP32 com ESPHome Bluetooth Proxy**.
- **Sem dongle USB** (Zigbee/Z-Wave) — use um coordenador de rede.
- **Sem descoberta automática (mDNS)** no Android 10+ — adicione os aparelhos
  pelo IP ou por integração de nuvem.
- **Sem add-ons do HA OS** (Docker) — mas as integrações nativas e o HACS
  funcionam.

### HACS (loja da comunidade)

O instalador oferece instalar o HACS. Se quiser depois:

```bash
proot-distro login ubuntu -- sh -c "cd ~/hass-config && wget -O - https://get.hacs.xyz | bash -"
```

Reinicie o HA e vá em **Configurações → Dispositivos e serviços → + Adicionar
integração → HACS**.

> **Instale o HACS antes de qualquer integração personalizada.** Se já existir
> algo em `custom_components/`, remova antes.

### Versão do Home Assistant

O `pip` instala a versão mais nova compatível com o Python do container. Se
aparecer uma versão mais antiga, não é falha: é o limite do Python disponível.
O `upgrade-homeassistant.sh` mostra a versão e explica.

---

## Atualizar, reinstalar e desinstalar

**Atualizar o desktop:** rode o instalador de novo. O que já existe é pulado e
os atalhos são recriados:

```bash
curl -fsSL https://raw.githubusercontent.com/Promes101/KGF--linux-desktop/main/termux-linux-setup.sh | bash
```

**Atualizar o Termux e os pacotes:**

```bash
pkg update && pkg upgrade -y
```

**Desinstalar o desktop:**

```bash
bash ~/stop-linux.sh
pkg uninstall NOME_DO_PACOTE
```

Ou limpe os dados do app Termux para começar do zero (**isso apaga tudo**).

**Desinstalar o Home Assistant:**

```bash
bash ~/stop-homeassistant.sh
proot-distro remove ubuntu
rm -rf ~/hass-config
```

> Antes de remover o HA, faça backup da pasta `~/hass-config`.

---

## Problemas comuns

| Problema | Solução |
|---|---|
| **“command not found: curl”** | `pkg install curl` e rode de novo |
| **Instalação parece travada** | Pacotes grandes (KDE, Firefox, Wine) demoram. Veja o log em outra sessão do Termux: `tail -f ~/termux-setup.log`. Se nada mudar por 5 min, `Ctrl+C` e rode de novo |
| **Termux fecha com “signal 9” (Android 12+)** | É o *phantom process killer*. No **Android 14+**: Opções do desenvolvedor → **Desativar restrições de processos filhos**. No **Android 12–13**, use ADB (veja acima) e rode: `adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent; /system/bin/device_config put activity_manager max_phantom_processes 2147483647"` |
| **Instalei o Termux da Play Store** | Desinstale e instale o do **F-Droid**; a versão da Play Store não instala os pacotes atuais |
| **“library not found” / “cannot link executable”** | Feche o Termux completamente, abra de novo, `pkg upgrade -y` e rode o instalador |
| **Desktop não aparece** | Abra o app **Termux:X11**; o desktop não aparece no terminal do Termux |
| **Tela preta no Termux:X11** | `bash ~/stop-linux.sh` e `bash ~/start-linux.sh`; no KDE espere mais |
| **“Unable to contact settings server” / erro de D-Bus** | Rode o instalador de novo para recriar os atalhos; ou reinstale `dbus` e limpe `~/.dbus` |
| **Sem áudio** | Espere 5–10 segundos depois de abrir o desktop (PulseAudio inicia devagar) |
| **SSH “connection refused”** | Confira `pgrep sshd` e use a porta **8022** |
| **Wine não abre** | O desktop precisa estar rodando; abra `winecfg` por um terminal dentro dele |
| **HA: erro ao compilar `pip install homeassistant`** | `proot-distro login ubuntu` e confira `python3-dev`, `libffi-dev`, `libssl-dev` e `cargo` |
| **HA: página 8123 não carrega** | O primeiro start leva 5–10 min; veja o log em `~/hass.log` e confirme o mesmo Wi-Fi |
| **HA: “address already in use”** | Já existe outra instância: `bash ~/stop-homeassistant.sh` antes |
| **HA: aparelhos não aparecem sozinhos** | Normal no Android 10+ (sem mDNS). Adicione pelo IP ou nuvem |
| **“Conflicts” / “unmet dependencies”** | Rode o instalador atualizado; ele trata conflitos conhecidos |

> **Sempre rode os scripts no Termux “de fora”**, não dentro de uma distro
> Linux/proot, senão o Termux:X11 e o áudio não são encontrados.

---

## Dicas de uso e segurança

- Sem root: nada aqui modifica o sistema Android.
- Use o celular no carregador para desktop/HA de uso contínuo.
- Coloque Termux e Termux:X11 como **“Sem restrições”** de bateria.
- Para acessar de fora de casa, prefira **Tailscale** ou túnel SSH; não exponha
  portas no roteador.
- Teclado e mouse Bluetooth/USB funcionam no Termux:X11. Celulares com saída
  DisplayPort/USB-C (ou Samsung DeX) podem usar monitor externo.

> **Dica:** quer controlar esse desktop de **outro celular**, como touchpad e
> teclado? Use o **KGF Remote**:
> https://github.com/Promes101/KGF-Remote

---

## Créditos e licença

- Projeto original: **[mayukh4/linux-android](https://github.com/mayukh4/linux-android)**,
  por **Mayukh Bagchi**.
- Esta cópia: **[Promes101/KGF--linux-desktop](https://github.com/Promes101/KGF--linux-desktop)**.
- Licença **MIT** — o aviso de copyright original está preservado em
  [LICENSE](LICENSE). Você pode usar, copiar, modificar e redistribuir, mantendo
  o aviso de licença.

Se este guia ajudar, deixe uma ⭐ no repositório original e neste. 🙂
