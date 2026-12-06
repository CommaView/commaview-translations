---
title: "Confira seu download do CommaView"
description: "Confirme que o app CommaView que você baixou é exatamente o que lançamos: compare a soma de verificação SHA-256 dele com a do my.commaview.com, no computador ou no celular."
topic: account
order: 4
kind: reference
lede: "O my.commaview.com mostra uma soma de verificação SHA-256 ao lado de cada download: uma impressão digital do arquivo. Se o arquivo que você baixou tem a mesma impressão digital, ele é exatamente o arquivo que lançamos, e nada mudou no caminho. É opcional e leva um minuto."
updated: 2026-11-28
needs:
  - title: "A soma de verificação do my.commaview.com"
    text: "Fica abaixo do botão de download no my.commaview.com, depois de **SHA-256**: 64 letras e dígitos."
  - title: "O arquivo que você baixou"
    text: "Normalmente em **Downloads**, com um nome como `CommaView-1.2.3.apk` (uma versão de desenvolvimento: `CommaView-Car-Test-…apk`)."
check: "O comando mostra **OK** (Mac, Linux) ou **True** (Windows), ou as duas somas de verificação são iguais, caractere por caractere. Depois, instale: [Configurar o CommaView](/guides/setup)."
fixes:
  - q: "Elas não batem"
    a: "Não instale esse arquivo. Apague-o, baixe de novo pelo [my.commaview.com](https://my.commaview.com) e confira outra vez. Confira se a versão no nome do arquivo é a mostrada na página. Se ainda não bater, escreva para nós pelo **Feedback** no my.commaview.com."
  - q: "“No such file” ou “cannot find path”"
    a: "O arquivo não está onde o comando procura, ou tem outro nome (um segundo download pode se chamar `CommaView-1.2.3 (1).apk`). Use o nome exato do arquivo, ou arraste o arquivo para a janela do terminal para digitar o caminho dele."
  - q: "Eu preciso fazer isso?"
    a: "Não. O Android só instala por cima de um CommaView anterior apps assinados com a nossa chave, e o app confere a soma de verificação de cada atualização que ele mesmo baixa antes de oferecer a instalação. Conferir o primeiro download à mão é para quem quer ter certeza."
related: [releases, setup]
---

## No Mac

Abra o **Terminal** (em Aplicativos › Utilitários). Digite isto, com o nome do seu arquivo e a soma de verificação do my.commaview.com, e pressione Return:

```sh
cd ~/Downloads
shasum -a 256 CommaView-1.2.3.apk
```

Ele mostra a soma de verificação e o nome do arquivo. Compare com a do my.commaview.com. Ou deixe o Mac comparar: coloque a soma de verificação do my.commaview.com no lugar de `<soma>`, e ele mostra `CommaView-1.2.3.apk: OK` quando elas batem.

```sh
echo "<soma>  CommaView-1.2.3.apk" | shasum -a 256 -c
```

## No Linux

Em um terminal:

```sh
cd ~/Downloads
sha256sum CommaView-1.2.3.apk
```

Ou, para ele comparar por você (mostra `OK`):

```sh
echo "<soma>  CommaView-1.2.3.apk" | sha256sum -c
```

## No Windows

Abra o **PowerShell** (pesquise por ele no Iniciar). Depois:

```powershell
Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk"
```

Ele mostra a soma de verificação em maiúsculas: tudo bem, maiúsculas não fazem diferença. Ou, para ele comparar por você (mostra `True`):

```powershell
(Get-FileHash "$HOME\Downloads\CommaView-1.2.3.apk").Hash -eq "<soma>"
```

## No celular Android

O Android não tem uma ferramenta própria de soma de verificação. Um app de soma de verificação do Google Play (pesquise “hash checker” ou “checksum”) resolve: abra o APK nele, escolha **SHA-256** e cole a soma de verificação do my.commaview.com para comparar.

No celular, você pode pular isso: o app confere cada atualização sozinho, e [Como funcionam as versões do CommaView](/guides/releases#signed-and-matched) explica como as versões são assinadas.
