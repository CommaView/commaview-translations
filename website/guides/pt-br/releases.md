---
title: "Como funcionam as versões do CommaView"
description: "Como o app CommaView e o runtime do seu comma são lançados: versões alfa, depois uma beta, atualizações pelo Google Play e TestFlight, runtimes compatíveis e atualizações que esperam o carro em P."
topic: account
order: 2
kind: reference
lede: "Atualize o CommaView primeiro. Só atualize o runtime do seu comma se o app oferecer uma atualização."
updated: 2026-12-26
steps:
  - id: version
    title: "Veja qual versão você tem"
    body: |
      Abra Configurações › **Sobre** para ver a versão instalada. No Android, logo abaixo aparece **Atualizado** ou a atualização disponível.
    screen: support-about
    pins:
      - target: version
        text: "A versão do app."
      - target: up-to-date
        text: "**Atualizado**, ou a versão pronta para você."
  - id: app-update
    title: "Atualize o app pela loja dele"
    body: |
      No Android, toque em **Atualizar** quando essa opção aparecer no topo do Início ou em **Sobre**. Siga as instruções do Google Play. No iPhone ou iPad, abra o TestFlight e instale a versão mais recente do CommaView disponível para você. Em telas estreitas, pode aparecer só o ícone de atualização.

      Se uma versão antiga para Android instalada pelo nosso site oferecer uma última atualização, siga as instruções para migrar para o Google Play. Seus commas, configurações e gravações serão mantidos.
  - id: runtime
    title: "Verifique se há uma atualização no Início"
    body: |
      Se aparecer **Atualização do runtime pronta** no Início, confira os [pré-requisitos](/pt-br/guides/update-runtime) e [revise a atualização](/pt-br/guides/update-runtime#step-open).
related: [update-runtime, uninstall, setup]
---

## Alfa, depois beta

- Cada versão sai primeiro como uma série de alfas para alguns testadores.
- Quando uma alfa se mostra estável, ela vira a beta dessa versão e vai para todos os convidados.
- O Google Play e o TestFlight entregam a versão certa para você: [my.commaview.com](https://my.commaview.com) mostra onde obtê-la. [Instalar o CommaView pela primeira vez](/pt-br/guides/setup#step-get-the-app)

## Assinadas e compatíveis

- Cada app do Google Play ou do TestFlight é uma versão de lançamento assinada, nunca uma versão de depuração.
- Cada versão do app indica o runtime com que foi testada, e o app instala exatamente esse no seu comma.
- Um app mais antigo nunca recebe a oferta de um runtime com que não foi testado. Um comma cujo runtime é mais novo do que o app instala avisa: atualize o CommaView e tente de novo.

## Atualizar seu comma com segurança

- [Atualizações na fila](/pt-br/guides/update-runtime#step-queued) · [Reiniciar o comma](/pt-br/guides/update-runtime#step-reboot)
- Você pode remover o runtime pelas Configurações do dispositivo a qualquer momento: [Remover o CommaView](/pt-br/guides/uninstall).

## Onde você fica sabendo

- O app avisa quando uma nova versão está pronta.
- [Novidades](/whats-new) lista cada mudança.
- Mandamos e-mail sobre mudanças importantes, e você pode enviar comentários pelo app a qualquer momento (Configurações › **Suporte e diagnóstico**).
