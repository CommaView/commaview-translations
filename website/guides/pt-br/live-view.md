---
title: "Assista ao seu comma no Live View"
description: "Abra o Live View para ver no celular a câmera da via do seu comma e a tela de condução dele, e conheça os controles, os Detalhes e o que ele diz quando algo dá errado."
topic: screens
order: 1
kind: walkthrough
lede: "O **Live View** mostra ao vivo a câmera da via do seu comma, com a tela de condução desenhada por cima: a do comma four, a do comma 3X ou a do próprio CommaView. Ela vem direto do comma pela sua própria rede, não pela internet."
parked: true
updated: 2026-12-26
needs:
  - title: "O CommaView está configurado"
    text: "O CommaView no seu celular, emparelhado com seu comma. Ainda não? [Configurar o CommaView](/pt-br/guides/setup)."
  - title: "O carro está ligado"
    text: "O openpilot só envia vídeo em movimento. Com o carro desligado, o Live View espera e começa sozinho quando o carro liga."
  - title: "Uma só rede"
    text: "Seu celular e seu comma no mesmo Wi-Fi ou ponto de acesso. No carro, veja [Conectar no carro](/pt-br/guides/connect-in-the-car)."
steps:
  - id: open
    title: "Abra o Live View pelo Início"
    body: |
      No **Início**, com seu comma conectado e o carro ligado, toque em **Abrir o Live View**. A via aparece em poucos segundos, com a pílula da transmissão mostrando **Ao vivo**.
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**Abrir o Live View**, o botão principal do Início."
    note: "Com o carro desligado, o Live View diz **Seu comma está online, mas parado**. Ele começa sozinho quando o carro liga, ou na hora com **Atualizar**."
  - id: controls
    title: "Conheça os controles abaixo da imagem"
    body: |
      Na vertical, o vídeo ocupa toda a largura disponível e os controles ficam abaixo dele.

      - [**Gravar**](/pt-br/guides/live-copy#step-record) salva a Live View em Gravações no celular.
      - [**Salvar**](/pt-br/guides/record#step-recording) marca um momento na viagem para criar um clipe depois. Toque duas vezes no vídeo para salvar um momento. Personalizar controles, em Detalhes com o carro estacionado, traz de volta o botão Salvar.
      - [Escolher a tela de condução](/pt-br/guides/overlays#step-switch)
      - **Transmitir** transmite o que o Live View mostra, depois de configurado. Veja [Transmitir ao vivo](/pt-br/guides/go-live#step-go). Durante a transmissão, toque no cronômetro ao lado do microfone para abrir os controles da transmissão.
      - **Câm. int.** mostra a câmera do motorista em um canto da imagem. Quem assiste pode ver essa imagem, que também pode aparecer nas cópias ao vivo.
      - **Detalhes** abre os dados do Live View.
      - Em modelos compatíveis de iPhone e iPad, toque em **Flutuar** para ver o Live View sobre outros apps no modo PiP.

      O que não couber na largura e no tamanho de texto do seu celular vai para **Mais**. Nada é encolhido ou cortado.
    note: "Enquanto uma gravação está em andamento, o seletor de tela de condução e **Câm. int.** ficam esmaecidos: escolha antes de tocar em **Gravar**."
    screen: phone-live-view-save-moment
  - id: details
    title: "Abra os Detalhes"
    body: |
      Toque em **Detalhes**, ou puxe a folha da parte de baixo da tela. Ela mostra como está a transmissão, o vídeo, o runtime, o software do seu comma e o endereço dele e se você está transmitindo. Toque na linha [**Browser View**](/pt-br/guides/browser-view#step-start) para abrir o painel correspondente. Os links abrem **Gravações** e as **Configurações do dispositivo** do seu comma.

      Para ver as fontes, toque em ⓘ no mapa do canto. Se não houver espaço para o ícone, abra **Detalhes › Créditos do mapa**.
    screen: phone-live-view-details
  - id: turn
    title: "Gire o celular ou use uma tela maior"
    body: |
      Vire o celular de lado e o vídeo ocupa a tela, com os controles em uma barra do lado do motorista. **Detalhes** abre ao lado da imagem, e **Sair** fecha o Live View. A barra tem os mesmos controles. Em uma tela baixa, ela fica compacta. [Usar o CommaView em uma tela do carro](/pt-br/guides/car-screens#step-live-view)
    screen: phone-live-view-landscape
  - id: auto
    title: "Deixe o Live View abrir sozinho"
    body: |
      Para um celular ou central multimídia que só está ali para mostrar o Live View, abra **Configurações › Tela** e ative **Abrir o Live View ao conectar**, em **Abrindo o Live View**. O Live View então abre sozinho quando seu comma se conecta com o carro ligado. Se você o fechar, ele fica fechado até a próxima vez.

      **Manter a barra de status**, logo abaixo, mostra o relógio do sistema acima do Live View em vez de usar a tela inteira.
    screen: settings-display-opening-live-view
    pins:
      - target: open-live-view-when-connected
        text: "**Abrir o Live View ao conectar**."
  - id: leave
    title: "Saia do Live View quando terminar"
    body: |
      Toque em **Sair**, ou em voltar, depois de estacionar. Sair do Live View também encerra Transmitir, o Browser View e as [cópias ao vivo](/pt-br/guides/live-copy#step-choose). O Live View fica aberto em um celular ou central multimídia por vez, então feche em um antes de abrir em outro.
check: "A pílula da transmissão mostra **Ao vivo**, a via se move e a saúde da transmissão nos Detalhes diz **Boa**."
fixes:
  - q: "“Seu comma está online, mas parado”"
    a: "O carro está desligado ou o openpilot não iniciou. O Live View volta sozinho até 30 segundos depois de o carro ligar, ou toque em **Atualizar**."
  - q: "“Não é possível alcançar este comma”"
    a: "Seu celular precisa estar no mesmo Wi-Fi que o comma, ou no ponto de acesso dele. O Live View se reconecta quando o comma responde, ou toque em **Tentar de novo**. Ainda nada? Veja [O CommaView não encontra seu comma](/pt-br/guides/comma-not-found#step-network)."
  - q: "“O Live View está aberto em outro dispositivo”"
    a: "Seu comma transmite para um celular ou central multimídia por vez. Volte ao Início no CommaView do outro dispositivo, e o Live View começa aqui sozinho."
  - q: "“Os dados do carro não estão chegando”"
    a: "O vídeo chega, mas a velocidade, as setas e os alertas do carro não. Reinicie o comma para resolver."
  - q: "“Vídeo com atraso”"
    a: "Nenhum quadro novo chegou em um segundo. O Live View avisa ao lado da imagem e se reconecta sozinho se o vídeo não voltar."
  - q: "“Não é possível reproduzir o vídeo deste comma”"
    a: "Nenhum dos decodificadores de vídeo do celular conseguiu reproduzi-lo. O CommaView continua tentando. Envie um relatório de suporte pelas Configurações para o CommaView investigar: veja [Enviar um relatório de suporte](/pt-br/guides/support-bundle)."
related: [navigation, overlays, record, browser-view, car-screens]
---

## Navegação no Live View

[Navegar com o CommaView](/pt-br/guides/navigation#step-where-to)

## Segurança

Abra o Live View estacionado e depois deixe-o em paz. Não mexa no CommaView enquanto dirige: mantenha os olhos na via e as mãos no volante, como o openpilot pede. Os alertas do seu comma e os instrumentos do seu carro vêm primeiro. O CommaView só mostra o que o comma vê.
