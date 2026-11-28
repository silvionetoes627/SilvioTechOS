# SilvioTechOS

**Sistema operacional da SilvioTech baseado no Android Open Source Project (AOSP).**



\


O **SilvioTechOS** é um projeto de sistema operacional desenvolvido pela SilvioTech, baseado no Android 17 (AOSP), com suporte planejado para computadores, placas e dispositivos de 64 bits.

## 1. Primeira versão

| Informação           | Descrição                 |
| -------------------- | ------------------------- |
| Sistema              | SilvioTechOS              |
| Primeira versão      | 1.0                       |
| Base                 | Android 17 AOSP           |
| Lançamento planejado | 30/06/2027                |
| Número da versão     | 1.0.20270630              |
| Arquiteturas         | x86_64, ARM64 e RISC-V 64 |
| Formato de imagem    | IMG                       |
| Fabricante           | SilvioTech                |

### Nome das imagens

```text
SilvioTechOS_1.0.20270630_x86_64.img
SilvioTechOS_1.0.20270630_arm64.img
SilvioTechOS_1.0.20270630_riscv64.img
```

Esses são os nomes planejados para as imagens finais distribuídas. O AOSP gera inicialmente imagens de partições, como `system.img`, `vendor.img` e outras. A imagem completa `.img` deverá ser montada com um processo de empacotamento específico para cada placa.

## 2. Arquiteturas suportadas

| Arquitetura | Identificação   | Bits    |
| ----------- | --------------- | ------- |
| Intel / AMD | x86_64          | 64 bits |
| ARM         | arm64 / AArch64 | 64 bits |
| RISC-V      | riscv64 / RV64  | 64 bits |

Cada arquitetura deverá possuir suas próprias configurações de compilação, kernel, bootloader, partições e drivers.

**Importante:** suporte à arquitetura não significa compatibilidade automática com todas as placas. Cada modelo precisa de uma árvore de dispositivo própria.

## 3. Estrutura de diretórios

A estrutura recomendada utiliza o nome do fabricante em letras minúsculas:

```text
SilvioTechOS/
├── Android.bp
├── AndroidProducts.mk
├── README.md
├── LICENSE
├── build/
├── device/
│   └── silviotech/
│       ├── <codename_x86_64>/
│       │   ├── AndroidProducts.mk
│       │   ├── SilvioTechOS_x86_64.mk
│       │   ├── BoardConfig.mk
│       │   ├── device.mk
│       │   ├── init/
│       │   ├── rootdir/
│       │   └── sepolicy/
│       │
│       ├── <codename_arm64>/
│       │   ├── AndroidProducts.mk
│       │   ├── SilvioTechOS_arm64.mk
│       │   ├── BoardConfig.mk
│       │   ├── device.mk
│       │   ├── init/
│       │   ├── rootdir/
│       │   └── sepolicy/
│       │
│       └── <codename_riscv64>/
│           ├── AndroidProducts.mk
│           ├── SilvioTechOS_riscv64.mk
│           ├── BoardConfig.mk
│           ├── device.mk
│           ├── init/
│           ├── rootdir/
│           └── sepolicy/
│
├── vendor/
│   └── silviotech/
│       ├── common/
│       ├── x86_64/
│       ├── arm64/
│       └── riscv64/
│
├── kernel/
│   ├── x86_64/
│   ├── arm64/
│   └── riscv64/
│
├── hardware/
├── packages/
├── frameworks/
├── system/
├── external/
└── out/
```

Os nomes entre sinais de menor e maior são exemplos: devem ser substituídos pelos codenames reais das placas.

## 4. Como descobrir o codename da placa

Antes de criar uma árvore de dispositivo, identifique o modelo exato da placa.

### Placas ARM64

Execute em um Linux iniciado na placa:

```bash
uname -m
cat /proc/device-tree/model
cat /proc/device-tree/compatible
lscpu
```

O resultado de `uname -m` deverá indicar `aarch64`.

### Placas x86_64

Execute:

```bash
uname -m
lscpu
sudo dmidecode -t system
sudo dmidecode -t baseboard
```

O resultado deverá indicar `x86_64`.

### Placas RISC-V

Execute:

```bash
uname -m
lscpu
cat /proc/cpuinfo
cat /proc/device-tree/model
cat /proc/device-tree/compatible
```

O resultado esperado da arquitetura é `riscv64`.

### Escolhendo o codename

O codename será um nome curto, exclusivo e estável definido para cada modelo de placa.

Exemplos fictícios:

```text
SilvioTech ARM64: silvioarm01
SilvioTech x86_64: silviox8601
SilvioTech RISC-V: silviorv01
```

Não utilize esses exemplos como identificação real do hardware.

Registre também:

- Fabricante e modelo da placa.
- Processador e SoC.
- Arquitetura e variante da CPU.
- GPU.
- Quantidade de RAM.
- Armazenamento e tipo de memória.
- Controladores de rede, USB e áudio.
- Bootloader e firmware.
- Device Tree Blob (DTB), quando aplicável.

## 5. Instalação das dependências

A compilação deve ser realizada preferencialmente em uma distribuição Linux de 64 bits baseada em glibc.

### Ubuntu / Debian / Linux Mint

```bash
sudo apt update

sudo apt install -y \
git git-core gnupg flex bison \
build-essential zip curl unzip \
zlib1g-dev libc6-dev-i386 \
lib32z1-dev libgl1-mesa-dev \
libx11-dev libxml2-utils \
xsltproc fontconfig \
python3 python-is-python3 \
openjdk-17-jdk
```

### Fedora / RHEL

```bash
sudo dnf groupinstall -y "Development Tools"

sudo dnf install -y \
git gnupg flex bison \
make gcc gcc-c++ \
zip curl unzip \
zlib-devel glibc-devel \
libstdc++-static \
ncurses-compat-libs \
libX11-devel libxml2 \
libxml2-devel xsltproc \
fontconfig python3 \
java-17-openjdk-devel
```

### openSUSE

```bash
sudo zypper refresh

sudo zypper install -y \
git gnupg flex bison \
make gcc gcc-c++ \
zip curl unzip \
zlib-devel glibc-devel \
libX11-devel libxml2-devel \
libxslt-tools fontconfig \
python3 java-17-openjdk-devel
```

### Arch Linux / Manjaro

```bash
sudo pacman -Syu

sudo pacman -S --needed \
base-devel git gnupg flex bison \
zip curl unzip zlib \
lib32-glibc lib32-zlib \
lib32-ncurses lib32-readline \
libx11 libxml2 libxslt \
fontconfig python \
jdk17-openjdk
```

Habilite o repositório multilib quando necessário.

### Gentoo / Calculate Linux

```bash
sudo emerge --sync

sudo emerge --ask \
dev-vcs/git \
app-crypt/gnupg \
sys-devel/flex \
sys-devel/bison \
sys-devel/gcc \
sys-devel/make \
app-arch/zip \
app-arch/unzip \
net-misc/curl \
sys-libs/zlib \
dev-lang/python \
dev-java/openjdk
```

Confira a versão do Java disponível no perfil e nos pacotes da distribuição.

### Void Linux

```bash
sudo xbps-install -S

sudo xbps-install -y \
git gnupg flex bison \
base-devel zip curl unzip \
zlib-devel glibc-devel \
libX11-devel libxml2-devel \
libxslt-devel fontconfig \
python3 openjdk17
```

### Alpine Linux

**Atenção:** Alpine utiliza musl por padrão, enquanto o ambiente oficial de compilação AOSP exige glibc. Portanto, não é uma plataforma de compilação oficialmente suportada.

A alternativa recomendada é utilizar uma máquina virtual ou contêiner Ubuntu/Debian dentro do Alpine.

```bash
sudo apk update

sudo apk add \
git curl gnupg python3 \
bash coreutils findutils \
util-linux ca-certificates \
docker docker-cli-compose
```

Depois, utilize um contêiner Ubuntu ou Debian com as dependências da seção correspondente.

## 6. Instalação do Repo

O AOSP utiliza a ferramenta Repo para administrar seus vários repositórios Git.

```bash
mkdir -p ~/bin

curl https://storage.googleapis.com/git-repo-downloads/repo \
-o ~/bin/repo

chmod a+x ~/bin/repo

echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc

source ~/.bashrc

repo version
```

## 7. Download do Android 17 AOSP

Crie a pasta raiz do projeto:

```bash
mkdir -p ~/SilvioTechOS

cd ~/SilvioTechOS
```

Inicialize o AOSP utilizando a branch Android 17:

```bash
repo init \
-u https://android.googlesource.com/platform/manifest \
-b android17-release \
--depth=1
```

Baixe os repositórios:

```bash
repo sync -c -j$(nproc)
```

A opção `--depth=1` reduz o histórico Git baixado. Ela não garante que o download completo do AOSP será pequeno: o código-fonte ainda exige bastante espaço em disco.

## 8. Criando as árvores de dispositivos

Depois de identificar os codenames:

```bash
mkdir -p device/silviotech/<codename_x86_64>
mkdir -p device/silviotech/<codename_arm64>
mkdir -p device/silviotech/<codename_riscv64>
```

Crie também as pastas de suporte:

```bash
mkdir -p vendor/silviotech/common
mkdir -p vendor/silviotech/x86_64
mkdir -p vendor/silviotech/arm64
mkdir -p vendor/silviotech/riscv64
```

Cada árvore deverá conter os arquivos necessários ao funcionamento da placa.

## 9. Arquivos AndroidProducts.mk

O arquivo `AndroidProducts.mk` registra os produtos disponíveis para o sistema de compilação.

### x86_64

Local:

`device/silviotech/<codename_x86_64>/AndroidProducts.mk`

```makefile
PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/SilvioTechOS_x86_64.mk
```

### ARM64

Local:

`device/silviotech/<codename_arm64>/AndroidProducts.mk`

```makefile
PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/SilvioTechOS_arm64.mk
```

### RISC-V 64 bits

Local:

`device/silviotech/<codename_riscv64>/AndroidProducts.mk`

```makefile
PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/SilvioTechOS_riscv64.mk
```

## 10. Arquivos de produtos

Os arquivos abaixo são modelos iniciais. Devem ser complementados com as configurações reais de cada placa.

### SilvioTechOS_x86_64.mk

```makefile
$(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit_only.mk)

$(call inherit-product, device/silviotech/$(SILVIOTECH_DEVICE)/device.mk)

PRODUCT_NAME := silviotechos_x86_64
PRODUCT_DEVICE := $(SILVIOTECH_DEVICE)
PRODUCT_BRAND := SilvioTech
PRODUCT_MODEL := SilvioTechOS x86_64
PRODUCT_MANUFACTURER := SilvioTech
```

### SilvioTechOS_arm64.mk

```makefile
$(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit_only.mk)

$(call inherit-product, device/silviotech/$(SILVIOTECH_DEVICE)/device.mk)

PRODUCT_NAME := silviotechos_arm64
PRODUCT_DEVICE := $(SILVIOTECH_DEVICE)
PRODUCT_BRAND := SilvioTech
PRODUCT_MODEL := SilvioTechOS ARM64
PRODUCT_MANUFACTURER := SilvioTech
```

### SilvioTechOS_riscv64.mk

```makefile
$(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit_only.mk)

$(call inherit-product, device/silviotech/$(SILVIOTECH_DEVICE)/device.mk)

PRODUCT_NAME := silviotechos_riscv64
PRODUCT_DEVICE := $(SILVIOTECH_DEVICE)
PRODUCT_BRAND := SilvioTech
PRODUCT_MODEL := SilvioTechOS RISC-V 64
PRODUCT_MANUFACTURER := SilvioTech
```

**Observação:** os nomes dos produtos devem ser exclusivos por placa quando houver vários modelos da mesma arquitetura. O arquivo `device.mk` e o `BoardConfig.mk` precisam ser implementados antes de considerar esses exemplos produtos compiláveis.

## 11. Configurando o ambiente

Entre na raiz do AOSP:

```bash
cd ~/SilvioTechOS

source build/envsetup.sh
```

Para compilar um produto específico, selecione seu alvo com `lunch`.

Exemplo de identificação de produtos:

```text
silviotechos_x86_64-userdebug
silviotechos_arm64-userdebug
silviotechos_riscv64-userdebug
```

Os nomes acima pressupõem que os produtos tenham sido devidamente registrados e que suas árvores estejam completas.

## 12. Compilando o SilvioTechOS

Depois de selecionar o produto:

```bash
m -j$(nproc)
```

A compilação inicial poderá demorar várias horas.

Os resultados serão armazenados no diretório:

```text
out/target/product/<codename>/
```

Entre os resultados podem estar:

```text
system.img
vendor.img
product.img
userdata.img
boot.img
vendor_boot.img
```

A disponibilidade dos arquivos depende da configuração da placa.

## 13. Criando as imagens IMG finais

O nome de distribuição planejado para cada arquitetura será:

```text
SilvioTechOS_1.0.20270630_x86_64.img
SilvioTechOS_1.0.20270630_arm64.img
SilvioTechOS_1.0.20270630_riscv64.img
```

A imagem final deve ser montada de acordo com o layout de armazenamento de cada placa.

Não basta renomear `system.img`: uma imagem de instalação completa pode precisar de tabela de partições, bootloader, firmware, kernel, DTB, imagens de boot e partições dinâmicas.

O processo de empacotamento será específico para cada modelo de hardware.

## 14. Requisitos recomendados para compilação

| Componente         | Recomendação            |
| ------------------ | ----------------------- |
| Processador        | x86_64 moderno          |
| Memória RAM        | 64 GB ou mais           |
| Armazenamento      | SSD NVMe                |
| Espaço livre       | 400 GB ou mais          |
| Sistema hospedeiro | Linux 64 bits com glibc |
| Conexão            | Internet de banda larga |

## 15. Próximas etapas

- [ ] Baixar o Android 17 AOSP.
- [ ] Criar a identidade visual SilvioTechOS.
- [ ] Identificar todas as placas SilvioTech.
- [ ] Descobrir o codename de cada placa.
- [ ] Criar as árvores de dispositivos.
- [ ] Configurar os kernels das arquiteturas.
- [ ] Configurar bootloader e firmware.
- [ ] Implementar os drivers necessários.
- [ ] Configurar os produtos Android.
- [ ] Compilar x86_64.
- [ ] Compilar ARM64.
- [ ] Compilar RISC-V 64.
- [ ] Testar as imagens em cada placa.
- [ ] Preparar o lançamento da versão 1.0.

## 16. Documentação oficial

- AOSP: [https://source.android.com/](https://source.android.com/)
- Requisitos de compilação: [https://source.android.com/docs/setup/start/requirements](https://source.android.com/docs/setup/start/requirements)
- Download do código-fonte: [https://source.android.com/docs/setup/download](https://source.android.com/docs/setup/download)
- Compilação Android: [https://source.android.com/docs/setup/build/building](https://source.android.com/docs/setup/build/building)
- Código-fonte AOSP: [https://android.googlesource.com/](https://android.googlesource.com/)
- Android RISC-V: [https://github.com/google/android-riscv64](https://github.com/google/android-riscv64)

---

**SilvioTechOS — Tecnologia, inovação e liberdade para todas as arquiteturas.**

Desenvolvido pela SilvioTech.

Copyright © 2027 SilvioTech. Todos os direitos reservados.

O Android Open Source Project é disponibilizado sob suas respectivas licenças. Consulte as licenças de cada componente antes de distribuir o sistema operacional.
