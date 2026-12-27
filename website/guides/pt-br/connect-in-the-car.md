---
title: "Conectar no carro sem o Wi-Fi de casa"
description: "Coloque seu celular e seu comma em uma mesma rede no carro: o ponto de acesso do celular, o do comma ou o de uma tela do carro, e o que fazer quando o CommaView não alcança o comma."
topic: start
order: 3
kind: walkthrough
lede: "O Live View vai direto do comma para o seu celular por uma rede local, não pela internet. Para o CommaView tanto faz de quem é a rede: seu celular e o comma só precisam estar na mesma. No carro, normalmente é um ponto de acesso."
parked: true
updated: 2026-12-26
needs:
  - title: "CommaView configurado"
    text: "Seu comma emparelhado com este celular. Ainda não? [Configurar o CommaView](/pt-br/guides/setup)."
  - title: "O carro ligado"
    text: "O comma dorme quando o carro está desligado. Ligue o carro, em P."
howItWorks:
  - title: "Seu comma"
    text: "Oferece o Live View e as gravações na rede em que está."
    edge: "um ponto de acesso"
  - title: "Seu celular"
    text: "O emparelhamento é mantido ao trocar de rede."
steps:
  - id: network
    title: "Coloque o celular e o comma em uma mesma rede"
    body: |
      Escolha a que combina com seu carro: a que liga sozinha quando o carro liga costuma dar menos trabalho. Você conecta o comma a uma rede pela própria tela dele, em **Configurações › Rede**.
    tabs:
      - label: "O ponto de acesso do seu celular"
        body: "Ative o ponto de acesso do seu celular e conecte o comma a ele. O CommaView no mesmo celular alcança o comma por ele, e o comma também recebe internet por ele."
      - label: "O ponto de acesso do comma"
        body: "Ative o ponto de acesso do comma (o openpilot chama de tethering: em um comma four, **Configurações › Rede › enable tethering**; em um comma 3X, **Configurações › Rede › Avançado › Enable Tethering**) e conecte-se a ele pelas configurações de Wi-Fi do celular. O ponto de acesso do comma não tem internet."
      - label: "O ponto de acesso de uma tela do carro"
        body: "Se uma AI box ou central multimídia pode compartilhar um ponto de acesso (muitas com chip SIM podem), ative-o e conecte o comma a ele, e seu celular, se você usar um. [Telas do carro](/pt-br/guides/car-screens) tem mais detalhes."
  - id: home
    title: "Abra o CommaView"
    body: |
      O Início mostra seu comma **Conectado** assim que ele responde na nova rede: o CommaView o encontra sozinho, mesmo em um endereço novo.

      Ainda offline? [Confira a conexão](/pt-br/guides/comma-not-found#step-home). Se outra VPN bloquear o acesso local, pause a VPN e tente de novo.
  - id: live-view
    title: "Abra o Live View"
    body: |
      Toque em **Abrir o Live View** no Início.

      [Controles do Live View](/pt-br/guides/live-view#step-open) · [Sem imagem?](/pt-br/guides/comma-not-found#step-live-view) · [Outras mensagens](/pt-br/guides/comma-not-found#fixes)
    screen: phone-home
    pins:
      - target: open-live-view
        text: "**Abrir o Live View**, o botão principal do Início."
  - id: address
    title: "Se ainda não encontrar, digite o endereço"
    body: |
      Se a rede bloquear a detecção automática, [digite o endereço IP do comma](/pt-br/guides/comma-not-found#step-address). Se o ponto de acesso impedir a comunicação entre os dispositivos, use outro.
check: "O Início mostra seu comma **Conectado**, e o Live View mostra a via com o caminho desenhado por cima."
fixes:
  - q: "O CommaView diz que precisa de internet para renovar"
    a: "Durante a beta, o CommaView renova o passe de acesso de vez em quando, e o ponto de acesso do comma não conta como internet. Dê ao celular dados móveis ou um Wi-Fi com internet por um momento."
related: [comma-not-found, car-screens, browser-view, setup-troubleshooting]
---
