---
title: "Navegar com o CommaView"
description: "Calcule rotas com sua própria chave do Stadia Maps ou do Mapbox, siga a próxima manobra, a voz e as setas na sua faixa no Live View, e envie o lugar à navegação do seu comma."
topic: navigation
order: 1
kind: walkthrough
lede: "A **Navegação** guia você até um lugar no Live View. Busque o lugar no Início com **Para onde?**, ou compartilhe do Google Maps ou do Apple Maps, escolha uma rota e toque em **Iniciar**. Depois siga a próxima manobra, a orientação por voz no seu idioma e as setas que o CommaView pinta na sua faixa, com o mapa ao lado do vídeo ou no canto dele. As rotas vêm do Stadia Maps, ou do Mapbox com trânsito ao vivo, com a sua própria chave, protegida no seu celular. **Enviar ao comma** passa o lugar para a própria navegação do seu fork. A orientação é só visual e nunca controla o carro."
appVersion: "0.0.167"
parked: true
updated: 2026-12-13
needs:
  - title: "Conta conectada"
    text: "CommaView 0.0.167 ou posterior, com a conta da beta conectada. A navegação não aparece fora da conta."
  - title: "Uma chave do Stadia Maps ou um token do Mapbox"
    text: "Da sua própria conta do Stadia Maps ou do Mapbox. As rotas são pedidas na sua conta e sob os termos dela. O plano gratuito do Mapbox cobre cerca de 100.000 rotas por mês."
  - title: "Localização do veículo ativada"
    text: "A orientação segue o GPS do seu comma. Ative **Localização do veículo** para o seu comma no Início."
  - title: "Internet no celular"
    text: "Para buscas e rotas. Elas usam os dados móveis quando o Wi-Fi do comma não tem internet."
howItWorks:
  - title: "Para onde?"
    text: "A busca padrão usa o Photon perto do seu comma. Com **Navegação Mapbox**, as buscas vão para o Mapbox Search Box."
    edge: "sua chave"
  - title: "Stadia Maps ou Mapbox"
    text: "Planeja as rotas, pedidas pelo seu celular com a sua chave: as do Mapbox com trânsito ao vivo. Nada passa pelo CommaView."
  - title: "Live View"
    text: "Guia você a partir da posição do seu comma: a próxima manobra, as setas na sua faixa, o mapa e a orientação por voz."
steps:
  - id: open
    title: "Abra Mapas e navegação"
    body: |
      Toque em **Configurações** e depois em **Mapas e navegação**. Com a conta conectada, é a linha onde antes ficavam os mapas offline.
    screen: support-settings
    pins:
      - target: maps-row
        text: "**Mapas e navegação**."
  - id: get-key
    title: "Escolha o Stadia Maps ou o Mapbox e obtenha uma chave"
    body: |
      Use sua chave do Stadia Maps ou seu token do Mapbox. Se aparecer **Navegação Mapbox**, comece por essa opção para configurar o Mapbox. Caso contrário, escolha **Mapbox** em **Rotas de**.
    tabs:
      - label: "Stadia Maps"
        body: |
          Em **Sua chave do Stadia Maps**, **Chave de API** mostra **Não adicionada**. Toque em **Obter uma chave no Stadia Maps**: abre o cadastro do Stadia no navegador. Cadastre-se e copie sua chave de API do painel do Stadia Maps.
        screen: settings-maps-navigation
        pins:
          - target: own-key-panel
            text: "**Sua chave do Stadia Maps**: “As rotas precisam da sua própria chave do Stadia Maps…”"
          - target: get-key
            text: "**Obter uma chave no Stadia Maps** abre o cadastro do Stadia."
          - target: add-key
            text: "**Adicionar**, depois de copiar sua chave."
        note: "O site do Stadia não aparece na imagem: é deles. O painel mostra o uso, o plano e os limites da sua chave."
      - label: "Mapbox"
        body: |
          Copie um token público de account.mapbox.com. Um **Token público (pk.)** serve para as rotas daqui e para a navegação do openpilot e do carrot no seu comma. Só a navegação do StarPilot no seu comma precisa do token secreto opcional (sk.). Os escopos dele precisam incluir Directions.
        screen: settings-maps-navigation-mapbox
        pins:
          - target: get-token
            text: "**Obter um token do Mapbox**"
        note: "**Sua conta Mapbox** abre account.mapbox.com, para tokens, uso e cobrança."
  - id: add-key
    title: "Cole e toque em Verificar e salvar"
    body: |
      De volta ao CommaView, toque em **Adicionar**. Toque em **Colar** para pôr sua chave no campo e depois em **Verificar e salvar**. Para verificar a chave, o CommaView pede uma rota curta entre dois pontos fixos, nada seu. Depois de aceita, ela aparece mascarada, como **•••• e1f0**.
    tabs:
      - label: "Stadia Maps"
        body: |
          **Verificando com o Stadia Maps…** e depois **Chave de API** mostra sua chave mascarada.
        screen: stadia-key-dialog
        clip: stadia-key
        pins:
          - target: key-field
            text: "**Sua chave de API do Stadia Maps**, mascarada."
          - target: paste
            text: "**Colar** da área de transferência."
          - target: check-and-save
            text: "**Verificar e salvar**."
      - label: "Mapbox"
        body: |
          Toque em **Adicionar** ao lado de **Navegação Mapbox** ou de **Tokens do Mapbox** / **Token público (pk.)**. Toque em **Colar** para inserir o token público e depois em **Verificar e salvar**. Ao ativar essa opção, você envia buscas, localização aproximada, rotas e pedidos de mapas ao Mapbox pela sua conta. Se o botão aparecer e você concordar, ative **Navegação Mapbox** depois de salvar.
        screen: mapbox-token-dialog
        pins:
          - target: token-field
            text: "**Token público (pk.)**"
          - target: paste
            text: "**Colar**"
          - target: check-and-save
            text: "**Verificar e salvar**"
    note: "Suas chaves nunca vão em um pacote de suporte nem em um relatório de falhas, e nunca vão para o CommaView."
  - id: where-to
    title: "Toque em Para onde? no Início"
    body: |
      Estacionado, toque em **Para onde?** no Início, abaixo do cartão do seu comma. Digite um lugar ou endereço, ou toque no microfone para falar, no idioma do app: “me leve ao trabalho” funciona, e “take me to work” também. Depois de salvos, **Casa** e **Trabalho** ficam a um toque no cartão.

      Já encontrou no Google Maps ou no Apple Maps? Compartilhe e escolha **Navegar com o CommaView** (**CommaView** no iPhone e no iPad): a prévia da rota abre no Início.
    screen: home-where-to
    clip: navigation-search
    pins:
      - target: search
        text: "**Para onde?** abre a busca."
      - target: voice
        text: "**Para onde? por voz**."
      - target: home-chip
        text: "**Casa**, depois de salva."
  - id: pick
    title: "Escolha o lugar"
    body: |
      Os resultados ficam perto do seu comma, cada um com endereço e distância, e depois vêm seus lugares salvos e recentes. Toque no que quiser.

      Ative **Navegação Mapbox** para ver os resultados no mapa e filtrar por **Aberto agora**. Só os termos da busca são salvos. Escolha um resultado a cada vez. Esses resultados não podem ser enviados ao comma.
    screen: navigation-search
    pins:
      - target: search-field
        text: "**Buscar lugares ou endereços**."
      - target: first-result
        text: "Um resultado, com o endereço e a distância até o seu comma."
    note: "A digitação fica desativada com o carro em movimento: “A digitação fica desativada com o carro em movimento. Use a voz ou um lugar salvo.”"
  - id: start
    title: "Escolha uma rota e toque em Iniciar"
    body: |
      A prévia da rota mostra a rota em um mapa, o tempo, a distância e a hora de chegada. Cada rota tem um chip: **Mais rápida**, **Rota 2** e assim por diante. Toque em **Iniciar**: a orientação começa e o Live View abre.

      Na busca padrão, **Salvar como Casa** e **Salvar como Trabalho** deixam o lugar a um toque no Início. Para resultados do Mapbox, esses botões só salvam os termos da busca. Escolha um resultado de novo na próxima vez.
    screen: navigation-route-preview
    pins:
      - target: routes
        text: "As rotas: **Mais rápida**, **Rota 2**…"
      - target: start
        text: "**Iniciar**."
      - target: save-home
        text: "**Salvar como Casa**, e **Salvar como Trabalho** ao lado."
  - id: follow
    title: "Siga no Live View"
    body: |
      A seta, a distância e a rua da próxima manobra aparecem no alto do mapa. Embaixo ficam a hora de chegada, o tempo e a distância restantes, junto aos botões redondos do alto-falante e de **Encerrar viagem**. Em painéis pequenos, a manobra ocupa uma linha e a distância restante é omitida. Um aviso por voz vem cerca de 20 segundos antes de cada manobra, outro logo antes, e um na chegada, no idioma do app e nas suas unidades de distância.

      Toque no mapa padrão para ver toda a rota azul. Um alfinete marca o destino quando ele está visível. Toque em **Centralizar** ou espere dez segundos para voltar a seguir o carro com contorno azul.

      No Mapbox, os trechos em âmbar indicam trânsito mais lento. Toque no atraso para ver os detalhes do trânsito e a estimativa mais recente. Mesmo sem dados, pode haver congestionamento.

      Perto do destino, toque em **Estacionamento** ou **Recarga** para ver locais numerados no mapa. Cada busca pode usar até sete solicitações da sua conta Mapbox. Compare o tempo de carro até cada local e a distância a pé de lá até o destino original. A distância em linha reta tem uma indicação própria. Confira a disponibilidade e a compatibilidade do conector.

      Escolha um local e confirme em **Rota para …** para mudar o destino no app. **Depois de estacionar** mostra o destino original. Toque em **Desfazer** durante a orientação para restaurá-lo. O app não salva o local temporário nem o envia ao seu comma.

      Na tela de condução do próprio CommaView, a rota é desenhada na própria via: setas pintadas na sua faixa e na saída da manobra, com o mapa mesclado no canto do vídeo.

      Se você perder uma manobra, uma nova rota chega em segundos. A viagem termina sozinha quando você chega e desliga o carro.
    tabs:
      - label: "Tela do CommaView"
        body: |
          Com **Tela de condução** na do próprio CommaView, as setas mostram o caminho na sua faixa e na saída, e com **Mapa do Live View** em **No canto**, o mapa fica no canto do vídeo, e a via mantém toda a largura.
        screen: car-live-view-navigation-corner
        pins:
          - target: chevrons
            text: "Setas na sua faixa e na saída da manobra."
          - target: map-corner
            text: "O mapa, mesclado no canto do vídeo."
          - target: turn-card
            text: "O cartão de manobras."
      - label: "Celular"
        body: |
          Na vertical, o mapa fica abaixo do vídeo, com a próxima manobra sobre o mapa.
        screen: phone-live-view-navigation
        pins:
          - target: turn-card
            text: "A próxima manobra."
          - target: end
            text: "**Encerrar viagem**"
          - target: mute
            text: "**Silenciar voz da orientação**."
          - target: map-button
            text: "**Mapa** esconde o mapa durante a viagem e o traz de volta."
      - label: "Tela do carro"
        body: |
          Se houver espaço, a central multimídia exibe o mapa em um painel ao lado do vídeo, com a próxima manobra sobre o mapa. Onde não há, a tela do CommaView mescla o mapa no canto do vídeo. Arraste o divisor para mudar a largura do painel.
        screen: car-live-view-navigation
        pins:
          - target: turn-card
            text: "A próxima manobra."
          - target: divider
            text: "O divisor, para mudar a largura do mapa."
          - target: map-button
            text: "**Mapa**."
    warn: "Prepare a viagem estacionado. Não mexa no CommaView enquanto dirige: a próxima manobra e a voz estão lá para você não precisar, e os alertas do openpilot e do seu carro vêm primeiro."
  - id: send
    title: "Envie o lugar ao seu comma, se o seu fork aceitar"
    body: |
      Abaixo de **Iniciar**, a prévia da rota tem **Enviar ao comma** para os forks cuja própria navegação aceita um destino: StarPilot, carrotpilot e a navegação (alfa) do openpilot, com a do sunnypilot baseada nela. Outros forks não mostram essa opção. Não é possível enviar resultados temporários do Mapbox, nem automaticamente.

      Toque nela. O CommaView pergunta antes e diz o que o fork faz na condução com as configurações atuais dele, como reduzir a velocidade nas curvas. Toque em **Enviar**: “Enviado ao seu comma. O StarPilot planeja a própria rota lá.” O fork calcula a rota com o próprio serviço, então ela pode ser diferente da do CommaView. **Apagar do comma** tira o destino de novo, e encerrar a viagem também o apaga.

      Quando o fork ainda não tem com o que calcular rotas, **Enviar sua chave do Mapbox** coloca seu próprio token do Mapbox no comma, onde o fork lê um: o token secreto (sk.) para o StarPilot, o público (pk.) para a navegação do openpilot e do carrot. Ele fica no comma até você apagá-lo. Quando a navegação (alfa) do openpilot está desligada, **Ligar a navegação (alfa)** a liga.
    screen: send-to-comma-dialog
    pins:
      - target: send
        text: "**Enviar**."
    note: "**Enviar cada viagem a este comma**, abaixo de Enviar ao comma, envia os destinos compatíveis quando você toca em Iniciar. Ele pausa sozinho se as configurações de condução do fork mudarem, até você concordar de novo."
check: "Em **Mapas e navegação**, sua chave aparece mascarada, e a prévia da rota diz **Rotas por Stadia Maps** ou **Rotas do Mapbox**, e depois **A orientação é só visual e nunca controla o carro.**"
fixes:
  - q: "“Adicione sua própria chave do Stadia Maps ou do Mapbox para obter rotas: Configurações › Mapas e navegação.”"
    a: "Ainda não há chave guardada. Toque em **Adicionar sua chave** na prévia da rota, ou siga [os passos 2 e 3](#step-get-key). Para onde?, a busca e os lugares funcionam sem ela."
  - q: "“O Stadia Maps não aceitou esta chave (401). Verifique se ela foi copiada inteira do seu painel.”"
    a: "Copie a chave de novo do painel do Stadia Maps, inteira, e cole mais uma vez."
  - q: "“Isso não é uma chave do Stadia Maps.”"
    a: "O que você colou não tem formato de chave de API, então nada foi enviado. Copie a chave de API do painel do Stadia Maps: letras, dígitos e hífens."
  - q: "“O Stadia Maps recusou esta chave (403): o plano dela pode não incluir rotas.”"
    a: "Confira seu plano no painel do Stadia Maps."
  - q: "“Sua chave do Stadia Maps está acima do limite (429)”"
    a: "Os créditos deste mês acabaram, ou ela fez pedidos demais agora há pouco. Verifique no painel do Stadia Maps. O app não a usa de novo por cinco minutos."
  - q: "“Não foi possível acessar o Stadia Maps para verificar a chave. Verifique a conexão com a internet deste celular e tente de novo.”"
    a: "Seu celular está sem internet agora. Tente de novo com dados móveis ou um Wi-Fi com internet."
  - q: "“O Mapbox não aceitou esta chave (401). Verifique se ela foi copiada inteira da sua conta Mapbox e se os escopos incluem Directions.”"
    a: "Copie o token de novo em account.mapbox.com, inteiro, e verifique se os escopos incluem Directions."
  - q: "“Isso não é um token de acesso do Mapbox.”"
    a: "Os tokens do Mapbox começam com pk. (público) ou sk. (secreto). Copie um da sua conta Mapbox."
  - q: "“Sua chave do Mapbox passou do limite (429)”"
    a: "Ela fez pedidos demais, ou o uso da conta acabou. Verifique em account.mapbox.com."
  - q: "“O StarPilot precisa de um token secreto do Mapbox (sk.).”"
    a: "Em Configurações › Mapas e navegação, toque em **Alterar** ao lado de **Tokens do Mapbox**. Adicione o token em **Token secreto (sk.), opcional**, toque em **Verificar e salvar** e depois em **Enviar sua chave do Mapbox** de novo."
  - q: "“Sua chave do Mapbox está no seu comma. Reinicie o comma para usá-la.”"
    a: "O fork lê a chave quando inicia. Reinicie o comma, estacionado, e envie o lugar de novo."
  - q: "Não há **Para onde?** no Início"
    a: "A navegação é para membros com a conta conectada a partir do CommaView 0.0.167. Fora da conta, ou com um passe que não é validado, ela não aparece. Ela não está disponível na China continental."
  - q: "O mapa diz “Localização do veículo desativada”"
    a: "A orientação precisa da posição do seu comma. Ative **Localização do veículo** para este comma no Início."
  - q: "O mapa diz “Aguardando GPS”"
    a: "A orientação começa com a primeira posição do seu comma. Dê um tempo a céu aberto."
  - q: "“Longe demais para uma viagem”"
    a: "A navegação planeja rotas para lugares a até 1.500 km (930 milhas). Escolha uma parada no caminho e continue de lá."
  - q: "**Enviar ao comma** não aparece"
    a: "Ele só aparece na prévia da rota, e só para um fork cuja navegação aceita um destino: StarPilot, carrotpilot, ou a navegação (alfa) do openpilot ou do sunnypilot. Não é possível enviar resultados temporários do Mapbox, nem automaticamente."
  - q: "“Não foi possível alcançar seu comma para enviar esta viagem.”"
    a: "Conecte este celular à mesma rede do seu comma e toque em **Tentar de novo**."
  - q: "“A navegação (alfa) do openpilot está desligada no seu comma.”"
    a: "Toque em **Ligar a navegação (alfa)**, estacionado. Nas versões de lançamento que a desligam toda vez que iniciam, ainda não dá para mantê-la ligada."
related: [live-view, car-screens, overlays]
---

## O mapa no Live View

**Configurações › Mapas e navegação › Mapa do Live View** escolhe onde ele fica:

- **Layout**: **Automático** (ao lado do vídeo onde há espaço, senão no canto), **Ao lado do vídeo** ou **No canto**. As telas comma 3X, comma four, StarPilot e Surround sempre mostram o mapa ao lado do vídeo.
- **Largura ao lado do vídeo** é ajustada arrastando o divisor no Live View. **Redefinir** volta ao padrão.
- **No canto**, na tela de condução do próprio CommaView, mescla o mapa no canto do vídeo, ao lado das setas na sua faixa.
- **Tema do mapa**: **Igual ao app** (o padrão: claro enquanto o CommaView está claro, escuro enquanto está escuro), **Auto** (claro do nascer ao pôr do sol onde seu comma está), **Igual ao celular**, **Claro** ou **Escuro**. Vale para todos os mapas: o do Live View, o cartão de localização do Início, **Localização do veículo** e a prévia da rota.

## Orientação por voz e seus lugares

- **Orientação por voz** liga e desliga os avisos falados. O alto-falante ao lado do mapa, **Silenciar voz da orientação**, é a mesma configuração.
- **No seu idioma**: a próxima manobra e a voz seguem o idioma do app, em alemão, espanhol, francês, japonês, coreano, português, turco, ucraniano ou chinês simplificado. Os serviços de rotas ainda não têm tailandês nem chinês tradicional, então nesses idiomas a orientação fica em inglês. Um celular sem voz de conversão de texto em voz para o idioma fala com a voz em inglês; a página explica como adicionar uma.
- **Seus lugares**: **Casa** e **Trabalho**, e **Lugares recentes**, guardados neste celular. **Limpar** apaga os recentes.

## Um lugar de outro app

No Google Maps ou no Apple Maps, compartilhe um lugar e escolha **Navegar com o CommaView** (**CommaView** no iPhone e no iPad). A prévia da rota abre no Início, no cartão do seu comma; um endereço sem posição abre a busca com ele já digitado. Links curtos (maps.app.goo.gl) são seguidos até o lugar primeiro.

## Mapbox

**Navegação Mapbox** planeja rotas com trânsito ao vivo na sua própria conta Mapbox. Seus tokens ficam protegidos no seu celular e vão só para o Mapbox e para a navegação do seu próprio comma, nunca para o CommaView. O uso deles conta na sua conta Mapbox, sob os termos do Mapbox. **Limpar** remove os dois tokens do celular. Um token que você enviou ao seu comma fica lá até você apagá-lo do comma.

## Privacidade

Sua chave do Stadia Maps e seus tokens do Mapbox ficam neste celular, protegidos, e nunca são registrados em logs nem vão em um pacote de suporte. As rotas vão do seu celular ao Stadia Maps ou ao Mapbox com eles; nada vai para o serviço de contas do CommaView. A busca padrão usa o Photon perto do seu comma. Com **Navegação Mapbox**, as buscas vão para o Mapbox Search Box. O Mapbox recebe os termos da busca e a localização próxima para o Search Box, além das solicitações de mapa. Para **Estacionamento** e **Recarga**, recebe a categoria e as coordenadas do destino original. A rota de carro usa a posição atual e o local sugerido, e a rota a pé usa esse local e o destino original. Apagar sua chave, ou sair da conta, a remove do celular.

## Segurança

Prepare a viagem estacionado e deixe a próxima manobra e a voz guiarem você. A navegação no celular não controla a direção nem os freios. Se você enviar um destino ao comma, o fork poderá reduzir a velocidade antes das curvas. Não mexa no CommaView enquanto dirige: mantenha os olhos na via e as mãos no volante, como o openpilot pede.
