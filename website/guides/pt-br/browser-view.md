---
title: "Mostre o Live View no navegador do seu carro"
description: "Browser View · O celular envia o Live View pela rede Wi-Fi local ao navegador compatível do carro. Não é preciso instalar nada no carro."
topic: screens
order: 2
kind: walkthrough
lede: "O celular envia o Live View pela rede Wi-Fi local ao navegador compatível do carro. Não é preciso instalar nada no carro."
parked: true
updated: 2026-12-26
needs:
  - title: "O Live View funciona"
    text: "O CommaView no seu celular Android, iPhone ou iPad, emparelhado com seu comma. Ainda não? [Configurar o CommaView](/pt-br/guides/setup)."
  - title: "Um navegador no carro"
    text: "Um Tesla, outro carro com navegador, ou um tablet ou notebook no carro."
  - title: "Uma só rede"
    text: "O carro e seu comma no ponto de acesso do seu celular, ou em qualquer rede que os três compartilhem."
howItWorks:
  - title: "Seu comma"
    text: "Envia o Live View para o seu celular, como sempre."
  - title: "Seu celular"
    text: "Serve a imagem como uma página web, protegida por um código de oito dígitos."
    edge: "ponto de acesso"
  - title: "O navegador do carro"
    text: "Abre a página: 20 quadros por segundo, 720p ou 1080p, até quatro navegadores."
steps:
  - id: hotspot
    title: "Uma só rede"
    body: |
      Confira nos ajustes de Wi-Fi do carro se ele está na mesma rede do celular e do comma. [Conectar no carro sem o Wi-Fi de casa](/pt-br/guides/connect-in-the-car#step-network)
  - id: start
    title: "Inicie o Browser View pelos Detalhes do Live View"
    body: |
      [Live View](/pt-br/guides/live-view#step-details) → **Detalhes** → **Browser View**

      Em **Detalhes**, toque em **Browser View**. Leia o cartão no painel que se abre e toque em **Iniciar** na parte inferior.
    screen: live-view-browser-view
  - id: vpn
    title: "Aguarde o link curto"
    body: |
      Aguarde a configuração do certificado HTTPS local no celular. Abra **Detalhes** para ver os endereços diretos e o estado da conexão.
    screen: live-view-browser-view-on
  - id: open
    title: "Digite o link curto no navegador do carro"
    body: |
      O cartão mostra um link curto com seu código de oito dígitos, como `commaview.app/48291374`. Digite-o no navegador do carro e toque em **Abrir**. Com o carro online e o CommaView com a conta conectada, a página encontra seu celular e abre o Live View por uma conexão segura.
    warn: "**Sem internet no carro?** O link curto precisa dela. Use o endereço do próprio celular: veja [Sem internet no carro](#sem-internet-no-carro)."
    screen: live-view-browser-view-row
  - id: bookmark
    title: "Salve a página nos favoritos"
    body: |
      O endereço da página não muda, então na próxima vez, com o carro online, abra o favorito em vez de digitar o link curto. Um novo código invalida o favorito anterior.
check: "Confira se a imagem se move e veja o número de navegadores e a taxa de quadros em **Detalhes**. `Chrome · H.264 over HTTPS via the LAN name · 20 fps`. **Parar** encerra o Browser View."
fixes:
  - q: "“Aguardando o navegador do carro” e nada abre"
    a: "Confira nos ajustes de Wi-Fi do carro se ele está na mesma rede do celular e do comma. [Conectar no carro sem o Wi-Fi de casa](/pt-br/guides/connect-in-the-car#step-network)"
  - q: "“Ative o ponto de acesso deste celular”"
    a: "O celular não está nem em um Wi-Fi nem em um ponto de acesso que o carro possa compartilhar. O endereço aparece até 5 segundos depois de um dos dois ser ativado."
  - q: "Um aviso que não deixa passar"
    a: "Use o link curto com o carro online, ou a imagem básica ([Sem internet no carro](#sem-internet-no-carro))."
  - q: "A imagem para em D"
    a: "O carro pode interromper a exibição (`0 fps · hidden`). Informe o modelo e a versão do software no relatório. [Enviar um pacote de suporte](/pt-br/guides/support-bundle#step-keep-diagnostics)"
related: [car-screens, ai-box, go-live]
blogPost: commaview-0-0-166-languages-browser-view
---

## Sem internet no carro

**Browser View** → **Detalhes**

Use apenas endereços exibidos no celular. O HTTPS pode mostrar um alerta de certificado. O HTTP oferece imagem básica sem criptografia. Use apenas em rede confiável.

## Opções do cartão

- **Imagem do Browser View: 720p ou 1080p.** 1080p é mais nítida e exige mais do celular e do ponto de acesso. 720p até você escolher.
- **Iniciar com o Live View.** O Browser View inicia toda vez que o Live View abre. Se você parar, ele fica parado até o Live View abrir de novo.
- **Novo código.** Cria um novo código de oito dígitos, para que um endereço que outra pessoa viu pare de funcionar. Abra o novo endereço no carro.
- **Controles no carro.** Arraste o menu do canto inferior direito. Fit mostra a imagem inteira e Fill pode cortar as bordas. Oculte ou restaure os controles e use a tela cheia se disponível. Com os controles ativos, toque duas vezes na imagem para salvar um momento. [Gravar uma viagem pelo Live View](/pt-br/guides/record#step-recording)
- **A câmera do motorista** também aparece no carro enquanto **Câm. int.** está ativada no Live View.

## Enquanto roda

- **No Android, o Browser View continua com o celular bloqueado** ou em outro app. A notificação diz “Mostrando o Live View no Browser View”, e o **Parar** dela o encerra.
- **No iPhone e no iPad, o Browser View funciona enquanto o CommaView está na tela.** Para ele continuar com o celular bloqueado ou em outro app, ative **Continuar com a tela apagada** em Configurações › Transmissão ao vivo: o CommaView passa a usar a localização do celular enquanto o Browser View funciona.
- **Sair do Live View o encerra**, como encerra Transmitir e as cópias ao vivo.
- O Browser View fica sem som. Uma nova transmissão ou cópia ao vivo pode usar o [microfone](/pt-br/guides/go-live#step-choices) escolhido. [Se faltar som](/pt-br/guides/go-live#fixes), reinicie essa transmissão ou cópia com áudio sem fechar o Browser View.

## Privacidade e segurança

- A imagem vai só para navegadores no ponto de acesso ou no Wi-Fi do seu celular que tenham o código. Nunca pelos dados móveis, e nunca pelos servidores do CommaView.
- Dez códigos errados em um minuto de um mesmo dispositivo o bloqueiam por um minuto, e um dispositivo que já está assistindo continua.
- Enquanto o Browser View roda, seu celular envia ao serviço de contas do CommaView o código, as portas e o endereço privado do ponto de acesso ou do Wi-Fi, para que o link curto encontre seu celular. Quem tiver o código pode vê-los, junto com o nome `commaview.app` do seu celular, enquanto o Browser View roda e por até 2 horas depois de ele parar inesperadamente; nenhum deles abre nada sem o ponto de acesso ou o Wi-Fi do seu celular. Eles são excluídos 30 dias depois da última vez que o Browser View rodou. O nome `commaview.app` do seu celular e a data do último certificado dele ficam enquanto sua conta existir. Certificados são públicos, então esse nome fica nos registros de Certificate Transparency; ele não diz nada sobre você, seu carro ou seu comma. [A política de privacidade](/privacy) tem os detalhes.

## Perguntas

**Preciso de uma AI box ou de uma central multimídia nova?** Não. O Browser View usa o navegador que seu carro já tem. Se o seu carro tem CarPlay ou Android Auto, uma [AI box Android](/blog/android-ai-box-commaview) pode rodar o CommaView na própria tela do carro. [Rodar o CommaView em uma AI box Android](/pt-br/guides/ai-box)

**Ele usa meus dados móveis?** A imagem não: ela vai do celular para o carro pelo ponto de acesso. A página do link curto e o uso que o próprio carro faz do ponto de acesso, sim.

## Segurança

Configure o Browser View estacionado e depois deixe-o em paz. Não mexa no CommaView enquanto dirige: mantenha os olhos na via e as mãos no volante, como o openpilot pede. Os alertas do seu comma e os instrumentos do seu carro vêm primeiro. O CommaView só mostra o que o comma vê.
