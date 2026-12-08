---
title: "CommaView 0.1.0: Google Play, TestFlight para iPhone e iPad, e as configurações do seu fork"
description: "O CommaView 0.1.0 leva os membros ao Google Play e ao TestFlight no iPhone e iPad, abre as configurações do seu fork a todos e corrige gravações que nunca eram processadas."
date: 2026-12-06
slug: commaview-0-1-0-google-play-testflight
tags:
  - google play
  - fork settings
  - iphone
  - recordings
  - runtime
heroLabel: "Notas de versão"
draft: false
---

O CommaView 0.1.0 já está disponível para todos no beta. Os membros agora obtêm o CommaView pelo **Google Play** no Android e pelo **TestFlight no iPhone e iPad**, e as lojas o mantêm atualizado. **As configurações do seu fork** estão em Configurações do dispositivo para todos, e mudam com o carro ligado, como a própria tela do seu fork permite. Ele corrige as **gravações que nunca eram processadas** (“invalid source snapshot clock”), e o runtime dele espera os codificadores de vídeo do openpilot se estabilizarem na inicialização.

Ele vem com o runtime `v0.0.64-beta`. Atualize antes o CommaView, depois o runtime pelo app quando ele oferecer, e reinicie o comma quando o app pedir. Ele inclui tudo do 0.0.167 e do alfa do 0.0.168.

A versão pula do 0.0.168 para o 0.1.0 com a ida para as lojas. Daqui em diante, um patch (0.1.1, 0.1.2) traz correções, e a próxima versão menor (0.2.0) traz recursos novos.

## Google Play e TestFlight

Entre em [my.commaview.com](https://my.commaview.com): **Get the app** mostra os seus links para as lojas, o teste do Google Play no Android e o TestFlight no iPhone e no iPad, com o que fazer em cada um. Nosso site não oferece mais o app para baixar.

- **No Android**, o Google Play instala o CommaView e o atualiza. O aviso de atualização do app continua, e abre o Google Play. O Google Play convida testadores pela Conta do Google, então uma conta sem endereço do Google recebe antes **Adicionar uma conta do Google**.
- **Já instalou pelo nosso site?** O seu app oferece uma última atualização pelo site, que mostra **O CommaView está indo para o Google Play**. É o mesmo app: o Play o atualiza no lugar, e seus commas, configurações e gravações ficam.
- **No iPhone e no iPad**, o TestFlight instala o CommaView. É o mesmo app, a partir de um código compartilhado, e é mais novo que o do Android: conte o que está faltando ou errado no [Discord](https://discord.gg/UuMhz9K8ft) ou em Relatar um problema.
- **Teste nos dois.** Um membro numa plataforma pode pedir a outra pela página da conta.
- **Entre** com Google, Apple ou um código por e-mail em todas as plataformas. Entre do mesmo jeito em cada celular: um login com a Apple que oculta o seu e-mail, ou um Apple ID cujo e-mail não é o da sua Conta do Google, cria uma conta separada.

A [política de privacidade](/privacy) diz o que o Google e a Apple recebem para deixar você entrar.

## As configurações do seu fork

As configurações do seu software de condução estão em Configurações do dispositivo, com o nome dele: **Configurações do sunnypilot**, **Configurações do StarPilot** e assim por diante. Elas começaram com os testadores e agora estão ativadas para todos. O CommaView as mostra como o fork as descreve, e o comma confere cada mudança.

- **Com o carro ligado.** Com o runtime `v0.0.64-beta`, uma configuração não fica mais bloqueada com o carro ligado: cada uma segue a própria tela do fork, marcada “Só com o carro desligado” ou “Só com o openpilot desligado” onde o fork a bloqueia, e as demais mudam na hora.
- **Mudanças que esperam.** Uma mudança que o carro ainda não aceita espera no comma e é feita assim que o carro permite, por exemplo quando você estaciona. Um cartão mostra o que está esperando, com Desfazer.
- **Mudanças que perguntam antes.** Uma mudança de condução ou de privacidade abre uma folha que diz o que ela faz antes de você confirmar.
- **Backups.** Faça backup das configurações do seu fork e restaure, guardado só no seu celular.
- **Telas grandes.** Num tablet ou na tela do carro, o menu fica à esquerda, ao lado da página que você abre.

Todo fork que o CommaView lista tem as configurações organizadas assim. Conte no [Discord](https://discord.gg/UuMhz9K8ft) se algum dos seus se comporta diferente da própria tela do fork.

## Gravações que não eram processadas

Uma gravação podia parar em “Baixando” toda vez com “invalid source snapshot clock”, quase sempre uma feita na primeira viagem depois de o comma reiniciar. O comma salvava nela os dados do carro sem horário, e o app recusava a gravação inteira. O CommaView agora processa essas gravações, inclusive as que já estão no seu comma, e o runtime `v0.0.64-beta` para de salvá-las assim.

## Um runtime mais robusto

- **Vídeo depois de uma inicialização.** Em algumas inicializações, o codificador de vídeo do openpilot atrasava alguns segundos depois de começar e parava pelo resto da inicialização, então o Live View e as gravações do próprio openpilot ficavam sem vídeo até reiniciar. Isso foi visto mais na primeira inicialização depois de uma atualização do runtime. O runtime agora espera, na inicialização, até os codificadores rodarem de forma estável (ou o openpilot estar parado, ou passarem 2 minutos) antes de começar. Achamos que isso resolve; se o Live View ficar preto depois de uma inicialização, envie um relato em Configurações › Suporte e diagnóstico.
- **Serviços mais robustos.** Uma porta de transmissão que não pode ser aberta não derruba mais a ponte de vídeo, uma conexão de telemetria que falha se fecha sozinha em vez de levar todos os espectadores junto, e a rotação de logs não perde mais o que é escrito enquanto ela roda.
- **Remover o último celular.** Quando o último celular do comma não pode ser removido, o CommaView agora fica sabendo, em vez de mostrá-lo como removido.
- **O staging mais recente do openpilot.** Os builds de staging do openpilot tiraram de propósito a configuração do modo experimental, então o CommaView a esconde ali.

## Também no 0.1.0

- **Android 16.** O app tem como alvo o Android 16, como o Google Play exige.
- **Exportar reprodução.** Um celular sem codificador HEVC exporta em H.264, e um celular cheio diz “Espaço livre insuficiente”.
- **Os relatos dizem qual build os enviou**, e de qual sistema, para podermos distinguir um build do TestFlight de outro.

## Acesso antecipado

As rotas pela sua própria conta do Mapbox, Transmitir para X, Twitch, Kick e Facebook, Só vídeo para FrogPilot e KisaPilot, a criação de pacotes de sobreposição e o Surround continuam ativados por conta, para um grupo limitado de testadores. Se quiser ajudar a testar, fale com a gente no nosso [Discord](https://discord.gg/UuMhz9K8ft) e esteja pronto para contar como eles se saem nas suas viagens.

## Como atualizar

O CommaView está num beta só para convidados. Se você está dentro, entre em [my.commaview.com](https://my.commaview.com) e siga **Get the app** para o seu celular; um app instalado pelo nosso site oferece a última atualização sozinho e diz para onde ir. Depois atualize o runtime do seu comma pelo app, e reinicie o comma quando ele pedir.

## Leia também

- [Como funcionam as versões do CommaView](/pt-br/guides/releases)
- [Quais forks do openpilot funcionam com o CommaView](/pt-br/forks)
- [Novidades](/pt-br/whats-new) de cada versão

O CommaView não é oficial nem afiliado à comma.ai, ao Google, à Apple ou aos forks citados. É um software beta e não é um sistema de segurança: nunca deixe que ele tire sua atenção da direção.

Google Play e o logotipo do Google Play são marcas comerciais da Google LLC. TestFlight, iPhone e iPad são marcas comerciais da Apple Inc.
