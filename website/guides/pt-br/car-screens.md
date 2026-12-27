---
title: "Usar o CommaView em um tablet ou tela do carro"
description: "Leve o Live View a uma tela maior: uma central multimídia Android, uma AI box Android na tela do carro ou um tablet em um suporte. Instalação, rede, emparelhamento e layout."
topic: screens
order: 3
kind: walkthrough
lede: "As telas do comma 3X e do comma four são pequenas. O CommaView mostra o Live View do seu comma em uma maior: uma central multimídia Android, uma AI box Android na própria tela do carro, ou um celular ou tablet em um suporte. A tela do carro roda a própria cópia do CommaView, emparelhada com seu comma."
parked: true
updated: 2026-12-26
needs:
  - title: "Android 8 ou posterior, ou um iPad"
    text: "Uma central multimídia, AI box, celular ou tablet com Android 8 ou posterior que permita instalar um app. Um iPad ou iPhone em um suporte também serve."
  - title: "Seu convite"
    text: "O e-mail que recebeu seu convite do CommaView, para entrar em my.commaview.com e no app."
  - title: "O CommaView no seu celular"
    text: "O mais fácil: configure seu comma pelo celular primeiro e depois emparelhe a tela do carro. [Configurar o CommaView](/pt-br/guides/setup)."
howItWorks:
  - title: "Seu comma"
    text: "Envia o Live View por uma rede local, não pela internet."
    edge: "ponto de acesso ou Wi-Fi"
  - title: "A tela do carro"
    text: "Roda o próprio CommaView, emparelhado com seu comma."
steps:
  - id: install
    title: "Escolha a tela"
    body: |
      - **Uma central multimídia Android.** Uma central multimídia de reposição com Android 8 ou posterior: o CommaView instala nela como em um celular e roda na tela do carro enquanto você dirige.
      - **Uma “AI box” Android.** Um pequeno computador Android que se conecta à porta de CarPlay ou Android Auto com fio do carro e desenha ali a própria tela Android. O CommaView roda na AI box, não no seu celular. Veja [Rodar o CommaView em uma AI box Android](/pt-br/guides/ai-box).
      - **Um celular ou tablet em um suporte.** Qualquer celular ou tablet Android, um iPhone ou um iPad, em um suporte de painel ou de saída de ar que não atrapalhe a visão. O caminho mais simples, e o que a maioria das pessoas usa.
      - [Mostrar o Live View no navegador do seu carro](/pt-br/guides/browser-view)

      **O que não funciona, e por quê**

      - **CarPlay e Android Auto pelo seu celular.** O CommaView não é um app de CarPlay nem de Android Auto. Essas plataformas não deixam apps do celular mostrar vídeo com o carro em movimento.
      - **Espelhar o celular no carro.** Adaptadores que espelham a tela de um celular pelo CarPlay ou Android Auto não são compatíveis. Use uma AI box ou central multimídia Android que rode o próprio CommaView.
      - **Google integrado (Android Automotive).** Esses carros só instalam apps da própria Play Store, onde o CommaView não está.

      [Baixe o app e entre na conta](/pt-br/guides/setup#step-get-the-app)

      No Android, você precisa do Google Play. Se já configurou o comma, pare depois de entrar na sua conta.

      Durante a beta ele precisa de internet de vez em quando para renovar o passe de acesso, então dê a ele um Wi-Fi com internet pelo menos de vez em quando.
  - id: network
    title: "Coloque-a na mesma rede que o comma"
    body: |
      O Live View vai direto do comma para a tela do carro por uma rede local. Eles só precisam estar na mesma, e no carro normalmente é um ponto de acesso. Escolha a que liga sozinha quando o carro liga: costuma dar menos trabalho.
    note: "Desative qualquer VPN na tela do carro. Alguns pontos de acesso isolam os dispositivos conectados: se a tela do carro não encontrar o comma em um, tente outro. Mais em [Conectar no carro](/pt-br/guides/connect-in-the-car#step-network)."
  - id: pair
    title: "Emparelhe com seu comma"
    body: |
      Se seu comma já roda o CommaView a partir do seu celular, emparelhe a tela do carro em vez de configurar de novo. Ela recebe uma chave própria.

      [No seu celular, abra Emparelhar outro celular](/pt-br/guides/another-phone#step-device-settings)

      Sem câmera, digite o IP do comma e os 12 caracteres do **Código de convite**. Os hifens são opcionais.
  - id: fit
    title: "Ajuste à sua tela"
    body: |
      Em uma tela larga, o CommaView se organiza como um painel, com a navegação em uma barra lateral. Deixe o tamanho de texto do aparelho em um que você leia num relance: o CommaView se organiza conforme o espaço que tem nesse tamanho.

      Os controles do Live View ficam do lado do motorista. Em **Auto**, o CommaView segue o lado que seu comma informa; para escolher você mesmo, vá em **Configurações › Tela › Posição do motorista**: **Auto**, **Volante à esquerda** ou **Volante à direita**. Isso espelha os controles em todas as telas.
    tabs:
      - label: "Tablet"
        body: "Por padrão, se houver espaço, dois widgets dividem a primeira linha. Abaixo deles, o pódio ocupa toda a largura."
      - label: "Central multimídia"
        body: "Quando há espaço, a tela inicial mostra a distância de cada dia abaixo dos totais da semana."
        screen: car-home
        pins:
          - target: home-tab
            text: "**Início**"
          - target: open-live-view
            text: "**Abrir o Live View**."
      - label: "Por uma AI box"
        body: |
          [Afaste o app das bordas que o carro corta](/pt-br/guides/ai-box#step-edges)
  - id: live-view
    title: "Abra o Live View e confira se ele roda"
    body: |
      Toque em **Abrir o Live View**, com o carro ligado. Os controles ficam em uma barra ao lado da via, do lado do motorista, compacta em uma tela baixa.
    tabs:
      - label: "Tablet"
        body: "**Detalhes** abre em um painel ao lado do vídeo."
        screen: tablet-live-view
        pins:
          - target: details-pane
            text: "Detalhes, ao lado do vídeo."
          - target: record-button
            text: "**Gravar**."
          - target: go-live-button
            text: "**Transmitir**."
      - label: "Central multimídia"
        body: "A barra tem Gravar, o seletor de tela de condução, Câm. int., Detalhes e Sair."
        screen: car-live-view
        pins:
          - target: record-button
            text: "**Gravar**."
          - target: onroad-screen-button
            text: "O seletor de tela de condução."
          - target: driver-cam-button
            text: "**Câm. int.**"
          - target: details
            text: "**Detalhes**, abaixo de Câm. int."
          - target: exit
            text: "**Sair**."
  - id: auto
    title: "Deixe abrir sozinho"
    body: |
      Em **Configurações › Tela**, em **Abrindo o Live View**:

      - [Abrir o Live View ao conectar](/pt-br/guides/live-view#step-auto) abre o Live View sozinho quando seu comma se conecta com o carro ligado.
      - **Abrir o CommaView quando este dispositivo iniciar**, para uma central multimídia que reinicia com o carro. Uma que entra em suspensão pode ter a própria lista de apps para iniciar.
      - **Abrir o CommaView quando o Bluetooth conectar**: quando o dispositivo que você escolher se conectar, seu carro ou, em uma central multimídia, seu celular.

      Com **Sobrepor a outros apps** permitido, o CommaView abre sozinho. Sem isso, uma notificação oferece abri-lo.

      As duas últimas são só do Android: o iOS não deixa um app abrir sozinho. Um iPad ou iPhone tem ali, no lugar delas, **Abrir o Live View com Atalhos** e **Avisar ao conectar**.
    screen: settings-display-opening-live-view
    pins:
      - target: opening-live-view
        text: "Abrir o CommaView quando este dispositivo iniciar · Abrir o CommaView quando o Bluetooth conectar"
check: "Com o carro ligado, a tela do carro abre o Live View, a pílula da transmissão mostra **Ao vivo** e todos os controles ficam dentro das bordas da tela."
fixes:
  - q: "Posso usar uma tela do carro e meu celular com o mesmo comma?"
    a: "Sim: emparelhe cada um com o comma. Só um deles tem o Live View por vez, então feche o Live View no outro primeiro. O Live View diz **O Live View está aberto em outro dispositivo** e começa sozinho quando você volta ao Início no outro."
  - q: "A tela do carro não encontra o comma"
    a: "[Encontrar o endereço IP do comma](/pt-br/guides/comma-not-found#step-address)"
  - q: "A tela do carro parou de receber vídeo depois de uma atualização do runtime"
    a: "[Atualize primeiro o CommaView](/pt-br/guides/update-runtime#step-app-first) · O prazo de transição vale apenas para dispositivos já emparelhados e pode terminar antes. [Celulares com um CommaView mais antigo](/pt-br/guides/another-phone#celulares-com-um-commaview-mais-antigo)"
related: [ai-box, browser-view, another-phone, connect-in-the-car]
---

## Hardware testado

Telas do carro com que a equipe do CommaView já dirigiu. O CommaView deve rodar em qualquer dispositivo com Android 8 ou posterior, mas estes são os que verificamos:

| Dispositivo | Tipo | O que verificamos |
| --- | --- | --- |
| **Central multimídia Doro** (Qualcomm QCM6125, Android 13, 1280 × 720) | Central multimídia | Live View em trajetos urbanos (outubro de 2026). |
| **Central multimídia Dasaita de 10,2″** (1280 × 720, em um Toyota RAV4 2013–2018; [saiba mais](/blog/android-head-unit-commaview)) | Central multimídia | Live View dirigindo; envio de gravações, estacionado. |

**Ajude a testar.** Cada tela do carro é diferente. Se você roda o CommaView em uma central multimídia ou AI box, [conte como foi](#conte-sobre-a-sua-tela-do-carro), e vamos incluí-la aqui depois de verificar.

## Conte sobre a sua tela do carro

Envie pela própria tela do carro, para que o relatório leve o modelo e o tamanho da tela:

1. No CommaView da central multimídia ou da AI box, abra **Configurações › Suporte e diagnóstico** e toque em **Relatar um problema ou enviar uma ideia**.
2. Escolha **Ideia** e ative **Este dispositivo: diagnóstico** (uma ideia deixa desativado): ele nos diz a marca, o modelo e o tamanho da tela.
3. Na nota, diga qual é o seu carro, a central multimídia ou AI box (marca e modelo), como está conectada (o ponto de acesso de quem, ou Wi-Fi) e o que funcionou e o que não funcionou. Depois toque em **Enviar**.

Você encontra o que enviou, e nossas respostas, em Your feedback em [my.commaview.com](https://my.commaview.com/feedback). Ainda não está na beta, ou o app não abre? Conte no [Discord do CommaView](https://discord.gg/UuMhz9K8ft).

## Segurança

- Instale, emparelhe e ajuste o layout estacionado. Confira se o Live View roda antes de dirigir.
- Não mexa no CommaView enquanto dirige. Mantenha os olhos na via e as mãos no volante, como o openpilot pede.
- Os alertas do seu comma e os instrumentos do seu carro vêm primeiro. O CommaView só mostra o que o comma vê.
- Instale o celular ou tablet onde ele não atrapalhe a visão nem um airbag, e siga as regras locais sobre telas em carros.
