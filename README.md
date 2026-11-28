# SilvioTechOS

**Sistema operacional baseado no Android Open Source Project (AOSP).**

- **Fabricante:** SilvioTech
- **Sistema:** SilvioTechOS
- **Versão inicial:** 1.0
- **Build:** 1.0.20270630
- **Compilação planejado:** 28 de Junho de 2027
- **Lançamento planejado:** 28 de Agosto de 2027
- **Fim do Suporte (End Of Life - EOL) da Versão 1.0:** 28 de Agosto de 2027
- **Base:** Android 17
- **Arquiteturas:** x86_64, ARM64 e RISC-V 64 bits (experimental)

## 1. Sobre o projeto

O SilvioTechOS é um sistema operacional desenvolvido pela SilvioTech, baseado no Android Open Source Project (AOSP).

O projeto tem como objetivo oferecer suporte às placas e aos dispositivos da marca SilvioTech, utilizando três arquiteturas:

| Arquitetura | Descrição                               |
| ----------- | --------------------------------------- |
| x86_64      | Computadores e placas de 64 bits        |
| ARM64       | Placas ARM de 64 bits (AArch64)         |
| RISC-V RV64 | Placas RISC-V de 64 bits (experimental) |

## 2. Organização das pastas

A pasta principal do projeto será `SilvioTechOS`.

```text
SilvioTechOS/
├── build/
├── device/
│   └── silviotech/
│       ├── x86_64/
│       ├── arm64/
│       └── riscv64/
├── hardware/
│   └── silviotech/
│       ├── common/
│       ├── x86_64/
│       ├── arm64/
│       └── riscv64/
├── kernel/
│   ├── x86_64/
│   ├── arm64/
│   └── riscv64/
├── packages/
│   └── apps/
│       └── SilvioTechSettings/
├── vendor/
│   └── silviotech/
│       ├── common/
│       ├── x86_64/
│       ├── arm64/
│       └── riscv64/
├── out/
└── README.md
```

**Padrão recomendado:** utilizar `silviotech` em letras minúsculas nos diretórios do fabricante.

Para placas reais, utilizar codenames individuais:

```text
device/silviotech/codename_da_placa/
```

Os diretórios por arquitetura são úteis para protótipos, mas não substituem a árvore específica de cada dispositivo.

## 3. Identificação das placas

Antes de criar as árvores de dispositivos, descobrir o modelo e o codename de cada placa.

### ARM64

```bash
adb shell getprop ro.product.device
adb shell getprop ro.board.platform
adb shell cat /proc/cpuinfo
```

### x86_64

```bash
lscpu
sudo dmidecode -t baseboard
sudo dmidecode -t processor
```

### RISC-V

```bash
uname -m
cat /proc/cpuinfo
```

O codename poderá ser definido pela SilvioTech quando não existir um nome oficial fornecido pelo fabricante.

## 4. Requisitos de compilação

Recomenda-se:

- Linux de 64 bits com GNU libc.
- Processador x86_64.
- 64 GB de RAM ou mais.
- Pelo menos 400 GB de espaço livre.
- Git, Repo, Python 3, Make, GCC e ferramentas de compilação.

## 5. Instalação das dependências

### Ubuntu / Debian / Linux Mint

```bash
sudo apt update

sudo apt install -y \
git git-core gnupg flex bison build-essential \
zip curl zlib1g-dev libc6-dev-i386 \
libx11-dev lib32z1-dev libgl1-mesa-dev \
libxml2-utils xsltproc unzip fontconfig \
python3 python-is-python3 \
libncurses-dev libssl-dev bc rsync lz4
```

### Fedora / RHEL

```bash
sudo dnf install -y \
git gnupg flex bison gcc gcc-c++ make \
zip curl zlib-devel glibc-devel.i686 \
libX11-devel mesa-libGL-devel \
libxml2 libxml2-utils xsltproc \
unzip fontconfig python3 \
ncurses-devel openssl-devel bc rsync lz4
```

### openSUSE

```bash
sudo zypper install -y \
git gnupg flex bison gcc gcc-c++ make \
zip curl zlib-devel glibc-devel \
libX11-devel Mesa-libGL-devel \
libxml2-tools xsltproc unzip \
fontconfig python3 ncurses-devel \
libopenssl-devel bc rsync lz4
```

### Arch Linux / Manjaro

```bash
sudo pacman -Syu --needed \
git gnupg flex bison base-devel \
zip curl zlib lib32-glibc \
libx11 lib32-libx11 mesa lib32-mesa \
libxml2 libxslt unzip fontconfig \
python ncurses openssl bc rsync lz4
```

### Gentoo / Calculate Linux

```bash
sudo emerge --ask \
dev-vcs/git app-crypt/gnupg \
dev-lang/python sys-devel/gcc \
sys-devel/make sys-devel/bison \
sys-devel/flex app-arch/zip \
net-misc/curl sys-libs/zlib \
media-libs/fontconfig dev-libs/libxml2 \
dev-libs/openssl sys-devel/bc net-misc/rsync
```

Configure o suporte multilib e as dependências de compatibilidade necessárias.

### Void Linux

```bash
sudo xbps-install -S

sudo xbps-install -y \
git gnupg flex bison base-devel \
curl zip unzip zlib-devel \
libX11-devel libxml2-devel \
libxslt-devel fontconfig-devel \
python3 ncurses-devel openssl-devel \
bc rsync lz4
```

### Alpine Linux

```bash
sudo apk update

sudo apk add \
git gnupg flex bison build-base \
zip curl zlib-dev linux-headers \
libx11-dev mesa-dev libxml2-dev \
libxslt-dev unzip fontconfig-dev \
python3 ncurses-dev openssl-dev \
bc rsync lz4
```

**Observação:** Alpine utiliza musl e não atende diretamente ao ambiente glibc recomendado para compilação AOSP. Os pacotes acima não garantem compatibilidade.

## 6. Instalar o Repo

```bash
mkdir -p ~/bin

curl https://storage.googleapis.com/git-repo-downloads/repo \
-o ~/bin/repo

chmod +x ~/bin/repo

export PATH="$HOME/bin:$PATH"
```

## 7. Baixar o AOSP Android 17

Criar a pasta do projeto:

```bash
mkdir -p ~/SilvioTechOS
cd ~/SilvioTechOS
```

Inicializar:

```bash
repo init \
-u https://android.googlesource.com/platform/manifest \
-b android17-release \
--depth=1
```

Sincronizar:

```bash
repo sync -c --depth=1 -j$(nproc)
```

A flag `--depth=1` solicita um histórico Git superficial. O código-fonte e os arquivos necessários à compilação ainda serão baixados.

Branch de referência: `android17-release`.

## 8. Arquivos de configuração

Cada árvore de dispositivo deverá possuir:

```text
AndroidProducts.mk
SilvioTechOS_<arquitetura>.mk
BoardConfig.mk
device.mk
Android.bp
init/
rootdir/
sepolicy/
```

### x86_64

`AndroidProducts.mk`:

```makefile
PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/SilvioTechOS_x86_64.mk

COMMON_LUNCH_CHOICES := \
    silviotechos_x86_64-userdebug
```

`SilvioTechOS_x86_64.mk`:

```makefile
$(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit.mk)

PRODUCT_NAME := silviotechos_x86_64
PRODUCT_DEVICE := x86_64
PRODUCT_BRAND := SilvioTech
PRODUCT_MODEL := SilvioTechOS x86_64
PRODUCT_MANUFACTURER := SilvioTech
```

`BoardConfig.mk`:

```makefile
TARGET_ARCH := x86_64
TARGET_ARCH_VARIANT := x86_64
TARGET_CPU_ABI := x86_64
TARGET_CPU_VARIANT := generic
```

### ARM64

`AndroidProducts.mk`:

```makefile
PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/SilvioTechOS_arm64.mk

COMMON_LUNCH_CHOICES := \
    silviotechos_arm64-userdebug
```

`SilvioTechOS_arm64.mk`:

```makefile
$(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit.mk)

PRODUCT_NAME := silviotechos_arm64
PRODUCT_DEVICE := arm64
PRODUCT_BRAND := SilvioTech
PRODUCT_MODEL := SilvioTechOS ARM64
PRODUCT_MANUFACTURER := SilvioTech
```

`BoardConfig.mk`:

```makefile
TARGET_ARCH := arm64
TARGET_ARCH_VARIANT := armv8-a
TARGET_CPU_ABI := arm64-v8a
TARGET_CPU_VARIANT := generic
```

### RISC-V 64 bits

`AndroidProducts.mk`:

```makefile
PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/SilvioTechOS_riscv64.mk

COMMON_LUNCH_CHOICES := \
    silviotechos_riscv64-userdebug
```

`SilvioTechOS_riscv64.mk`:

```makefile
$(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit.mk)

PRODUCT_NAME := silviotechos_riscv64
PRODUCT_DEVICE := riscv64
PRODUCT_BRAND := SilvioTech
PRODUCT_MODEL := SilvioTechOS RISC-V 64
PRODUCT_MANUFACTURER := SilvioTech
```

**Atenção:** os arquivos RV64 são somente um esqueleto de portabilidade. O AOSP Android 17 não deve ser considerado compatível com RV64 apenas pela criação desses arquivos. É necessário desenvolver e integrar o suporte de arquitetura, toolchain, ABI, Bionic, ART, kernel e demais componentes.

## 9. Diretórios de inicialização

```text
init/
├── init.silviotech.rc
└── init.silviotech.usb.rc

rootdir/
├── init.rc
├── fstab.silviotech
└── ueventd.rc

sepolicy/
├── file_contexts
├── property_contexts
├── service_contexts
└── private/
```

Os arquivos devem ser adaptados aos dispositivos e às políticas de segurança do Android.

## 10. Vendor, kernel, hardware e packages

```text
vendor/silviotech/
├── common/
├── x86_64/
├── arm64/
└── riscv64/

kernel/
├── x86_64/
├── arm64/
└── riscv64/

hardware/silviotech/
├── common/
├── x86_64/
├── arm64/
└── riscv64/

packages/
└── apps/
    └── SilvioTechSettings/
```

Esses diretórios receberão os componentes próprios, drivers, kernels, HALs, firmwares, configurações e aplicativos da SilvioTech.

## 11. Compilação

```bash
cd ~/SilvioTechOS

source build/envsetup.sh
```

Para x86_64:

```bash
lunch silviotechos_x86_64-userdebug
m -j$(nproc)
```

Para ARM64:

```bash
lunch silviotechos_arm64-userdebug
m -j$(nproc)
```

Para RV64, somente depois de implementar o suporte completo:

```bash
lunch silviotechos_riscv64-userdebug
m -j$(nproc)
```

Os produtos precisam estar devidamente registrados e configurados antes da compilação.

## 12. Imagens de lançamento

Nomes planejados:

```text
SilvioTechOS_1.0.20270630_x86_64.img
SilvioTechOS_1.0.20270630_arm64.img
SilvioTechOS_1.0.20270630_riscv64.img
```

As imagens finais deverão ser geradas conforme o esquema de partições e o bootloader de cada placa. Não basta renomear `system.img` para produzir uma imagem de disco inicializável.

## 13. Versionamento

| Versão       | Descrição                |
| ------------ | ------------------------ |
| 1.0          | Primeira versão          |
| 1.0.20270630 | Build inicial            |
| 1.1          | Atualização futura       |
| 2.0          | Segunda versão principal |

**Primeira versão oficial planejada: SilvioTechOS 1.0.**

## 14. Checklist

- [ ] Identificar as placas SilvioTech.
- [ ] Descobrir os codenames.
- [ ] Criar as árvores de dispositivos.
- [ ] Preparar os arquivos AndroidProducts.mk.
- [ ] Criar os arquivos de produto.
- [ ] Configurar BoardConfig.mk.
- [ ] Configurar device.mk.
- [ ] Preparar init, rootdir e sepolicy.
- [ ] Integrar kernel e drivers.
- [ ] Preparar vendor e hardware.
- [ ] Integrar aplicativos.
- [ ] Compilar o AOSP.
- [ ] Testar as placas.
- [ ] Gerar imagens IMG.
- [ ] Publicar a primeira versão.

## 15. Referências

- [https://source.android.com/](https://source.android.com/)
- [https://source.android.com/docs/setup/download](https://source.android.com/docs/setup/download)
- [https://source.android.com/docs/setup/start/requirements](https://source.android.com/docs/setup/start/requirements)
- [https://source.android.com/docs/setup/create/new-device](https://source.android.com/docs/setup/create/new-device)
- [https://android.googlesource.com/platform/manifest/+/refs/heads/android17-release/](https://android.googlesource.com/platform/manifest/+/refs/heads/android17-release/)
- [https://github.com/google/android-riscv64](https://github.com/google/android-riscv64)

---

**SilvioTechOS — Desenvolvido pela SilvioTech.**

Sistema operacional baseado no Android Open Source Project.
