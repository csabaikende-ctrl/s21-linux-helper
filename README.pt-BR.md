# S21 Linux Helper

Um app Android que instala e inicia o Linux mainline nativamente no Samsung
Galaxy S21 (SM-G991B, codinome o1s), ao lado do Android. É o app companheiro
do [o1s-mainline](https://github.com/csabaikende-ctrl/o1s-mainline), que
compila o kernel Linux e a imagem do sistema.

[English](README.md)

> Só para o Galaxy S21 (o1s). O app se recusa a rodar em qualquer outro aparelho.

## O que ele faz

O Linux fica num único arquivo, `rootfs.img`, dentro da partição de dados do
Android. O kernel Linux vai no slot do recovery. Ligar o aparelho
normalmente ainda inicia o Android; iniciar o recovery inicia o Linux.

| Botão | O que acontece |
| --- | --- |
| Install Linux | Copia o `rootfs.img` escolhido para `/data/o1s-linux`, confere que é uma imagem ext4 e aumenta ela para o tamanho escolhido. Guarda o seu PIN, que o Linux define na primeira inicialização. |
| Flash Linux kernel | Faz backup do recovery original uma vez (com conferência SHA-256), grava a imagem de recovery do Linux, depois lê de volta e compara. Recusa imagens sem a marca de boot nativo. |
| Quickboot to Linux | Reinicia no recovery, que agora é o Linux. |
| Restore original recovery | Grava o backup salvo de volta, conferido do mesmo jeito. |
| Remove Linux | Apaga o `rootfs.img`. |

A parte com privilégios é o script [`helper/o1s-linux-helper`](helper/o1s-linux-helper).
Ele só grava a partição de recovery e arquivos em `/data/o1s-linux`.

## Requisitos

- Um Galaxy S21 (SM-G991B) com o bootloader desbloqueado
- Uma ROM compilada **sem criptografia de metadados**: o kernel Linux precisa
  montar a partição de dados do Android para achar o `rootfs.img`
- Root para o helper, de um destes jeitos:
  - **ROM com o helper embutido** (por exemplo a Miku-Picked UI para o o1s):
    o helper roda como serviço do sistema, sem app de root. Para colocar
    numa ROM, use `rom/` (veja abaixo).
  - **Qualquer outra ROM:** root pelo `su` (por exemplo Magisk ou KernelSU).
    O app então roda o mesmo script com as mesmas conferências.
- Cerca do dobro do tamanho da imagem livre durante a instalação; a cópia em
  Download pode ser apagada depois que a instalação terminar

## Instalação

1. Baixe o `S21LinuxHelper.apk` nos
   [releases](https://github.com/csabaikende-ctrl/s21-linux-helper/releases)
   e instale.
2. Compile o `rootfs.img` e o `recovery-o1s-native.img` com o o1s-mainline
   (`tools/setup.sh`, escolha *native*) e copie os dois para o aparelho, por
   exemplo `adb push rootfs.img recovery-o1s-native.img /sdcard/Download/`.
3. No app: **Install Linux**, depois **Flash Linux kernel**, depois
   **Quickboot to Linux**.

Sem root você ainda pode gravar o recovery nativo com o
[Brokkr](https://github.com/Gabriel2392/Brokkr) (só no slot AP), mas o app
não consegue instalar o `rootfs.img`.

## Compilar

O `build-apk.sh` usa o JDK e as ferramentas do SDK que já vêm no código-fonte
de uma ROM Android (sem Gradle nem Android Studio):

```bash
ROM=~/rom ./build-apk.sh
```

O APK é assinado com uma chave local em `keys/`, criada na primeira vez e
nunca enviada ao git. A compilação da ROM assina a própria cópia com a chave
da plataforma.

## Colocar numa ROM

O `sync-to-rom.sh` copia o app, o script do helper, o serviço de init e a
política SELinux para uma árvore de dispositivo do o1s e adiciona os ganchos
nos makefiles uma vez:

```bash
DEV=~/rom/device/samsung/o1s ./sync-to-rom.sh
```

## Licença

GPL-2.0, veja [LICENSE](LICENSE).
