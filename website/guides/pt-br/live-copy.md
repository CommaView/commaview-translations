---
title: "Gravar uma cópia ao vivo do que o Live View mostra"
description: "Toque em Gravar no Live View para salvar a via e a tela de condução em MP4 no celular. Você pode assistir à cópia quando ela terminar de ser salva."
topic: recordings
order: 2
kind: walkthrough
lede: "Toque em **Gravar** no Live View para salvar a via e a tela de condução em MP4 no celular. Para guardar um trecho depois de estacionar, [crie um clipe em Viagens](/pt-br/guides/record#step-make-replay)."
parked: true
updated: 2026-12-26
needs:
  - title: "O Live View funciona"
    text: "O CommaView no seu celular, emparelhado com seu comma. Ainda não? [Configurar o CommaView](/pt-br/guides/setup)."
howItWorks:
  - title: "Live View"
    text: "Desenha a via e a tela de condução, como sempre."
    edge: "enquanto você dirige"
  - title: "Seu celular"
    text: "Codifica o que o Live View desenha em um MP4, a 20 quadros por segundo."
  - title: "Gravações"
    text: "Você pode assistir à cópia quando ela terminar de ser salva."
steps:
  - id: choose
    title: "Configurações › Gravações › Armazenamento"
    body: |
      Toque em **Configurações** e depois em **Gravações**. Cerca de 1,4 GB por hora em 720p, ou 2,3 GB por hora em 1080p. Uma cópia ao vivo sempre deixa 500 MB livres.
  - id: quality
    title: "Escolha a qualidade e o som"
    body: |
      **Qualidade da cópia ao vivo** é **720p** até você escolher **1080p**. **Som** fica desativado, a menos que você escolha um microfone: o do comma ou o deste celular. É o mesmo Som de Configurações › Transmissão ao vivo.

      O [Browser View](/pt-br/guides/browser-view#step-start) fica sem som. A primeira transmissão ou cópia ao vivo usa o som escolhido. Se começou sem áudio, pare a transmissão e a gravação sem som, escolha um microfone e recomece. Deixe o Browser View aberto.

      Ao transmitir com microfone, toque no cronômetro da transmissão para abrir [Controles da transmissão](/pt-br/guides/go-live#step-go). Toque em **Silenciar** para silenciar a transmissão e a cópia. Depois de uma chamada, toque em **Ativar som** para restaurar o som.
    note: "Uma cópia ao vivo mostra o que o Live View mostra, inclusive a miniatura da câmera do motorista enquanto **Câm. int.** está ativada. Desative Câm. int. no Live View para deixar a câmera do motorista de fora. [Escolha a câmera antes de gravar. Os controles ficam bloqueados no início da gravação.](/pt-br/guides/live-view#step-controls)"
  - id: record
    title: "Toque em Gravar no Live View"
    body: |
      Com o carro ligado e ainda em P, abra o **Live View** e toque em **Gravar**. O cronômetro começa a contar. Toque em Gravar de novo para parar.

      No Android, a gravação continua enquanto você troca de app ou bloqueia o celular, com uma notificação, **Gravando uma cópia ao vivo**, que tem o cronômetro e **Parar**. No iPhone e no iPad, ative antes **Continuar com a tela apagada** em Configurações › Gravações: o CommaView passa a usar a localização do celular enquanto você grava, e assim continua funcionando com a tela apagada ou com outro app na frente. Fechar o Live View a encerra.
    warn: "Comece a gravar antes de sair, ou deixe um passageiro cuidar disso. Não mexa no CommaView enquanto dirige."
    screen: phone-live-view-save-moment
  - id: find
    title: "Encontre em Gravações"
    body: |
      Abra **Gravações** e procure o dia da viagem. Aguarde a cópia ser salva e confira a duração e o tamanho do arquivo.
    screen: phone-recordings
  - id: watch
    title: "Assista, compartilhe ou exclua"
    body: |
      Toque na cópia para assistir. Os dados dela incluem **Versão** (**Cópia ao vivo**), **Qualidade** e **Som**. [Ações da gravação](/pt-br/guides/export-share#step-actions)
check: "A cópia roda em Gravações assim que é salva, e a **Versão** da tela de reprodução mostra **Cópia ao vivo**."
fixes:
  - q: "Espaço insuficiente para a cópia ao vivo"
    a: "Libere espaço no celular ou altere o local de armazenamento em **Configurações › Gravações › Armazenamento**."
  - q: "“Cópia ao vivo parada: este celular está quase cheio. Ela está salva em Gravações; sempre deixa 500 MB livres.”"
    a: "O que foi gravado fica guardado. Libere espaço antes da próxima viagem."
  - q: "“Cópia ao vivo parada: nenhum vídeo do comma por um minuto. O que foi gravado está salvo em Gravações.”"
    a: "O celular perdeu o comma por um minuto, então a cópia terminou. Confira se o celular continua no Wi-Fi ou ponto de acesso do comma. Veja [O CommaView não encontra seu comma](/pt-br/guides/comma-not-found)."
  - q: "“Esta cópia ao vivo atingiu 3,5 GB, o máximo de um arquivo: ela continua em uma nova em Gravações.”"
    a: "Nada se perde: a viagem continua em uma segunda cópia ao vivo, em uma linha própria em Gravações."
  - q: "A linha mostra “Requer 1,2 GB livres para salvar”"
    a: "Libere o espaço indicado na linha. O CommaView mantém as partes e as junta automaticamente quando há espaço."
  - q: "O dado **Salva** mostra “Recuperada depois que o app fechou: o último minuto pode estar faltando”"
    a: "O app fechou durante a gravação, então a cópia foi montada com o que foi gravado: tudo, menos até o último minuto."
  - q: "“O CommaView só consegue continuar transmitindo e gravando enquanto está na tela: o Android não permitiu que ele rodasse em segundo plano.”"
    a: "Esta mensagem é do Android: o Android impediu o CommaView de rodar em segundo plano. Mantenha o Live View na tela enquanto grava."
related: [record, export-share, go-live]
---

## Enquanto você está ao vivo

Uma cópia ao vivo e [Transmitir](/pt-br/guides/go-live#guarde-uma-cópia-de-cada-transmissão) compartilham um mesmo codificador. Uma cópia iniciada durante a transmissão tem a qualidade da transmissão. **Salvar cada transmissão ao vivo**, em Configurações › Gravações, guarda um MP4 de cada transmissão, como foi enviada, sem Gravar. Silenciar a transmissão também silencia a cópia. Mesmo após a transmissão, a cópia pode ficar sem som até o fim da gravação. A escolha do microfone fica salva.

## Privacidade

O CommaView não envia a cópia para a nuvem nem a compartilha com outros celulares pareados. **Enviar ao CommaView** envia os dados do próprio comma de uma viagem, nunca uma cópia ao vivo. O som só entra em uma cópia quando você escolheu um microfone, e a câmera do motorista só enquanto Câm. int. está ativada.

## Segurança

Escolha as configurações e inicie Gravar estacionado. Não mexa no CommaView enquanto dirige: mantenha os olhos na via e as mãos no volante, como o openpilot pede.
