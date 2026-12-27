---
title: "Rodar o CommaView em uma AI box Android"
description: "Leve o Live View à tela de CarPlay ou Android Auto do seu carro com uma AI box Android: conecte, instale o CommaView, coloque na rede do comma, emparelhe e ajuste."
topic: screens
order: 4
kind: walkthrough
lede: "Se o seu carro tem CarPlay ou Android Auto **com fio** de fábrica, uma **AI box Android** pode levar o Live View do CommaView à própria tela do carro, sem trocar o som e sem fiação. A AI box é um pequeno computador Android que se conecta à porta USB onde você conectaria o celular. O CommaView roda na AI box, então seu celular fica livre para ligações e mapas."
parked: true
updated: 2026-12-26
needs:
  - title: "CarPlay ou Android Auto com fio"
    text: "CarPlay com fio ou Android Auto com fio de fábrica, por uma porta USB que transmita dados. Confira se a AI box aceita o que seu carro tem."
  - title: "Uma AI box com Android de verdade"
    text: "Android 8 ou posterior com Google Play. Confira se você consegue entrar com a conta do Google indicada em my.commaview.com. [Qual AI box comprar](/blog/android-ai-box-commaview)."
  - title: "O CommaView no seu celular"
    text: "Configure seu comma pelo celular primeiro e depois emparelhe a AI box. [Configurar o CommaView](/pt-br/guides/setup)."
howItWorks:
  - title: "Seu comma"
    text: "Envia o Live View para a AI box por uma rede local."
    edge: "Wi-Fi"
  - title: "AI box"
    text: "Roda o CommaView, como qualquer dispositivo Android."
    edge: "USB"
  - title: "Tela do carro"
    text: "Mostra a tela da AI box, do mesmo jeito que mostra o CarPlay."
steps:
  - id: plug-in
    title: "Conecte a AI box e instale o CommaView"
    body: |
      Conecte a AI box à porta USB de CarPlay ou Android Auto do carro e deixe-a iniciar. Por enquanto, conecte-a a um Wi-Fi com internet.

      [Baixe o app e entre na conta](/pt-br/guides/setup#step-get-the-app)
    note: "Rode o CommaView no modo Android da AI box, não com o CarPlay do seu celular passando por ela."
  - id: network
    title: "Coloque a AI box e o comma na mesma rede"
    body: |
      A AI box, o celular e o comma precisam conseguir se comunicar entre si pela rede local. [Outras opções de conexão](/pt-br/guides/connect-in-the-car#step-network)

      AI boxes com chip SIM normalmente podem compartilhar um ponto de acesso. Ative-o e conecte o comma a ele em **Configurações › Rede** no comma.
    note: "A maioria das AI boxes também usa o Wi-Fi para conectar seu celular ao CarPlay sem fio, e algumas perdem a internet do Wi-Fi enquanto fazem isso. Desative qualquer VPN na AI box."
  - id: pair
    title: "Emparelhe a AI box com seu comma"
    body: |
      [Mostre o convite no celular já pareado](/pt-br/guides/another-phone#step-device-settings). Na AI box, escolha o comma e digite os 12 caracteres em três grupos de quatro. Não é preciso usar câmera.
  - id: edges
    title: "Afaste o app das bordas que o carro corta"
    body: |
      Alguns carros cortam as bordas do que a AI box envia, e o Android não tem como saber. Abra **Configurações › Tela › Bordas da tela**. Uma linha marca onde o app termina: mova cada borda para dentro com **−** e **+** até ver a linha em toda a volta, e toque em **Concluído**. **Redefinir** desativa.

      Depois confira se o Início, o Live View e as Configurações cabem dentro.
    screen: settings-screen-edges
    pins:
      - target: done
        text: "**−** e **+** movem cada borda para dentro; **Concluído** salva."
  - id: auto
    title: "Deixe abrir sozinho"
    body: |
      Em **Configurações › Tela**, em **Abrindo o Live View**:

      - **Abrir o CommaView quando este dispositivo iniciar**, para uma AI box que reinicia com o carro.
      - **Abrir o CommaView quando o Bluetooth conectar**, escolhendo seu celular, para uma AI box que entra em suspensão.
      - **Abrir o Live View ao conectar**, para ir direto ao Live View quando seu comma se conecta com o carro ligado.

      [Deixe abrir sozinho](/pt-br/guides/car-screens#step-auto)
  - id: check
    title: "Confira se o Live View roda e dirija"
    body: |
      Com o carro ligado, abra o Live View na AI box. Os controles ficam em uma barra do lado do motorista, compacta em uma tela baixa. Confira se a imagem roda e se nada está cortado antes de dirigir.
    screen: ai-box-live-view
    pins:
      - target: exit
        text: "Confira se o botão de baixo aparece por inteiro."
    note: "A tela da AI box chega ao carro como vídeo, então o Live View é codificado mais uma vez no caminho. Espere uma imagem um pouco mais suave e um pouco mais atrasada do que em um celular na mão."
check: "Confira se aparece **Ao vivo**, se o vídeo está rodando e se a barra de controles está inteira na tela."
fixes:
  - q: "A AI box não consegue instalar o CommaView"
    a: "O CommaView vem do Google Play, então a AI box precisa do Google Play, conectado com a Conta do Google que o my.commaview.com indica. Uma AI box sem Google Play, ou com sistema fechado e lista fixa de apps, não consegue instalá-lo por enquanto."
  - q: "A AI box não encontra o comma"
    a: "Confira se os dois estão na mesma rede e se a AI box não largou o Wi-Fi por causa do CarPlay sem fio. [Inserir o endereço IP do comma](/pt-br/guides/connect-in-the-car#step-address)"
  - q: "A imagem trava ou não roda"
    a: "O comma envia a câmera da via em HEVC (H.265) de 1928 × 1208, e os decodificadores das AI boxes mais baratas podem não dar conta. Se um decodificador falha, o CommaView tenta os outros da AI box sozinho. O Live View diz **Não é possível reproduzir o vídeo deste comma** quando nenhum consegue: envie um relatório de suporte pela AI box. [Abra Suporte e diagnóstico](/pt-br/guides/support-bundle#step-open)"
  - q: "“O Live View está aberto em outro dispositivo”"
    a: "Seu comma transmite para um celular ou central multimídia por vez. Volte ao Início no CommaView do seu celular, e o Live View começa sozinho na AI box. [Saia do Live View quando terminar](/pt-br/guides/live-view#step-leave)"
  - q: "Ainda posso usar o CarPlay do meu celular?"
    a: "Sim. A maioria das AI boxes passa o CarPlay ou Android Auto do seu celular sem fio, e você alterna entre isso e o Android da AI box. O CommaView roda no modo Android da AI box."
  - q: "A AI box precisa de chip SIM?"
    a: "Não para o Live View. Durante a beta, o CommaView precisa de internet de vez em quando para renovar o passe de acesso, o que o Wi-Fi de casa, o ponto de acesso do seu celular ou um chip na AI box fornece."
related: [car-screens, browser-view, another-phone, connect-in-the-car]
blogPost: android-ai-box-commaview
---

## Quatro tipos de “adaptador de CarPlay”

As lojas vendem quatro coisas bem diferentes com o mesmo nome. Só uma roda o CommaView.

| Tipo | O que faz | Roda o CommaView? |
| --- | --- | --- |
| **AI box Android** | Android completo na tela do carro, com apps instalados como em um celular | **Sim** |
| **Caixa fechada “de vídeo”** | Alguns apps de streaming integrados em um sistema bloqueado | Não |
| **Adaptador sem fio** | Deixa o CarPlay ou Android Auto com fio sem fio. Sem Android próprio | Não |
| **Tela portátil de CarPlay** | Uma tela separada para o CarPlay do seu celular, muitas vezes sem Android dentro | Não |

[As melhores AI boxes Android para o CommaView](/blog/android-ai-box-commaview) compara as que valem a compra. Um Tesla não tem CarPlay nem Android Auto: use o [Browser View](/pt-br/guides/browser-view).

Vai comprar uma caixa Carlinkit ou Ottocast? [A loja oficial da Carlinkit](https://carlinkitmall.com/?ref=Rhyno_Tech) e [a da Ottocast](https://www.ottocast.com/Rhyno_Tech) são nossos links de indicação: comprando lá, o CommaView ganha uma comissão, sem custo extra para você.

Quando atualizar o runtime do seu comma, atualize antes o CommaView na AI box, como em todos os dispositivos que assistem ao seu comma. [Atualize primeiro o CommaView](/pt-br/guides/update-runtime#step-app-first)

## Segurança

Configure a AI box estacionado e depois deixe-a em paz. Não mexa no CommaView enquanto dirige: mantenha os olhos na via e as mãos no volante, como o openpilot pede. Os alertas do seu comma e os instrumentos do seu carro vêm primeiro. O CommaView só mostra o que o comma vê.
