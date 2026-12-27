---
title: "Remover o CommaView do seu comma"
description: "Desinstale o runtime do CommaView do seu comma nas Configurações do dispositivo, devolva os arquivos do seu fork como estavam e esqueça o comma no seu celular."
topic: account
order: 3
kind: walkthrough
lede: "**Desinstalar runtime** remove o CommaView do seu comma: ele desfaz os hooks do CommaView, para o runtime e remove `/data/commaview`. Outras opções · [Excluir a chave de emparelhamento deste celular](#step-forget) · [Revogar o acesso de outro celular](/pt-br/guides/another-phone#remover-um-celular)"
parked: true
updated: 2026-12-26
needs:
  - title: "O celular e o comma juntos"
    text: "No mesmo Wi-Fi que o comma, ou no ponto de acesso dele. As Configurações do dispositivo precisam do comma para gerenciar atualizações e remoção."
  - title: "O carro ligado, em P"
    text: "Se o carro estiver em movimento, o comma coloca a desinstalação na fila até ele estar em P com o openpilot desativado."
steps:
  - id: device-settings
    title: "Abra as Configurações do dispositivo do comma"
    body: |
      Pelo Início, abra as **Configurações do dispositivo** do seu comma e depois **Runtime** (“Atualizar ou remover”).
    screen: device-settings
    pins:
      - target: runtime-row
        text: "**Runtime**: atualizar ou remover o CommaView."
  - id: uninstall
    title: "Toque em Desinstalar runtime"
    body: |
      Abaixo da atualização do runtime, **Desinstalar runtime** remove o CommaView deste comma.
    screen: device-runtime
    pins:
      - target: uninstall
        text: "**Desinstalar runtime**."
  - id: confirm
    title: "Confirme"
    body: |
      **O CommaView será removido**: o CommaView desfaz os hooks do runtime, para e remove `/data/commaview` deste comma. O comma continua salvo no seu celular. Toque em **Desinstalar runtime** quando a contagem regressiva curta terminar.
    screen: runtime-uninstall-confirm
    pins:
      - target: removed
        text: "**O CommaView será removido**, e o que isso faz."
      - text: "**Desinstalar runtime**, depois da contagem regressiva. **Cancelar** mantém o CommaView."
    note: "Se o carro estiver em movimento, o comma coloca a desinstalação na fila: o CommaView é removido quando o carro estiver em P com o openpilot desativado, e continua rodando até lá."
  - id: verify
    title: "Como saber que funcionou"
    body: |
      A caixa de diálogo diz **Runtime desinstalado**, e as Configurações do dispositivo mostram o runtime como **Removido**.
    screen: runtime-uninstalled
    pins:
      - target: uninstalled
        text: "**Runtime desinstalado**"
  - id: forget
    title: "Esqueça o comma no seu celular, se quiser"
    body: |
      Para tirar o comma do seu celular também, toque em **Esquecer este comma** no fim das Configurações do dispositivo: o CommaView deixa de mostrar este comma e exclui a chave de emparelhamento dele. Para remover o próprio app, desinstale o CommaView do seu celular, como qualquer app.
    screen: device-settings-forget
    pins:
      - target: forget-row
        text: "**Esquecer este comma**."
fixes:
  - q: "“A desinstalação falhou por erro de permissão SSH”"
    a: "[Verificar as configurações de SSH](/pt-br/guides/setup#step-comma-ssh) → [Atualizar as chaves no comma](/pt-br/guides/setup-troubleshooting#fixes) → **Desinstalar de novo**."
  - q: "“O comma não conseguiu desinstalar o CommaView, então o deixou como estava”"
    a: "Nada foi removido. Tente de novo com o carro em P."
  - q: "“Desinstalação na fila até o carro estar em P”"
    a: "O carro está em movimento. Coloque-o em P com o openpilot desativado, mantenha-o ligado, e o comma remove o CommaView sozinho."
  - q: "O botão de desinstalar está acinzentado"
    a: "O CommaView já está atualizando ou desinstalando um runtime. Tente de novo quando terminar."
related: [setup, update-runtime, forks]
---

## O que a desinstalação devolve

- **Em um fork da lista**, ela desfaz o pequeno hook que o CommaView adiciona à interface de tela do fork.
- **Em um fork que o CommaView não lista** (sem garantia), ela devolve os arquivos do fork como estavam.
- **Só vídeo** não mudou nada nos arquivos do fork, e a desinstalação remove o runtime.

[Trocar de fork no SunnyPilot-TeslaHW1](/pt-br/guides/forks#sunnypilot-teslahw1)

## Configurar o CommaView de novo

Depois de uma desinstalação, o comma continua salvo no seu celular. Faça a [configuração guiada](/pt-br/guides/setup) para instalá-lo de novo como uma instalação nova.
