---
title: "Atualizar o runtime do seu comma"
description: "Atualize o runtime pelo Início ou pelas configurações do dispositivo. Mantenha o comma ligado até o fim."
topic: account
order: 1
kind: walkthrough
lede: "Atualize o runtime pelo Início ou pelas configurações do dispositivo. Mantenha o comma ligado até o fim."
updated: 2026-12-26
needs:
  - title: "O celular e o comma juntos"
    text: "No mesmo Wi-Fi que o comma, ou no ponto de acesso dele."
  - title: "O carro ligado"
    text: "Mantenha o carro ligado, em P. Sem um chicote de alimentação, desligá-lo também desliga o comma."
howItWorks:
  - title: "CommaView"
    text: "Mostra a versão instalada do runtime e a versão disponível."
  - title: "Seu comma"
    text: "Pare, coloque em P e desative o openpilot. Aguarde 10 segundos em P."
    edge: "reinício"
  - title: "Live View"
    text: "Volta a funcionar depois que o comma reinicia."
steps:
  - id: app-first
    title: "Atualize primeiro o CommaView"
    body: |
      [Atualize o app](/pt-br/guides/releases#step-app-update) antes de aceitar a atualização do runtime.
    note: "Atualize o CommaView em todos os celulares, tablets e telas do carro que assistem a este comma antes de atualizar o runtime dele."
  - id: open
    title: "Abra a atualização do runtime"
    tabs:
      - label: "Pelo Início"
        body: "Compare **Instalado** e **Disponível**. Em **Atualização do runtime pronta**, toque em **Atualizar runtime** para enviar a solicitação imediatamente. O comma aguarda se necessário. Se o Início indicar que o runtime é antigo demais, toque em **Revisar atualização** se essa opção aparecer. Confira o estado do carro. Toque em **Atualizar runtime** se estiver pronto ou em **Colocar na fila** para aguardar."
        screen: home-runtime-update-review
      - label: "Pelas Configurações do dispositivo"
        body: "Abra as **Configurações do dispositivo** do comma e depois **Runtime** (ele mostra **Atualizar** quando há uma pronta). A página mostra o runtime instalado e o disponível. Toque em **Atualizar agora**."
        screen: device-runtime
        pins:
          - target: update-now
            text: "**Atualizar agora**."
  - id: install
    title: "Instalar atualização / Colocar na fila"
    body: |
      **Pelas Configurações do dispositivo** · Toque em **Instalar atualização** se estiver tudo pronto ou em **Colocar na fila** se o carro estiver em movimento ou com estado desconhecido.

      Pare, coloque em P e desative o openpilot. Aguarde 10 segundos em P. Nos indicadores ao vivo, confira **Marcha** → **Em P** e openpilot → **Desativado**. O comma verifica os sinais a cada segundo. Se perder algum, a contagem recomeça. Com a ignição desligada, aguarde cerca de um minuto. Se o comma confirmar que não há carro conectado, não há espera.

      Antes do envio, as verificações são atualizadas a cada dois segundos. Durante a espera, acompanhe a barra e os segundos indicados pelo comma.
  - id: queued
    title: "Executar em segundo plano"
    body: |
      Use **Executar em segundo plano** durante a espera ou **Dispensar** durante a pausa. Toque no cartão do Início para reabrir. Após dois minutos, o Início assume o acompanhamento se você fechou a janela das configurações. O pedido continua na fila.

      **Atualização pausada** — O sinal do carro caiu. O comma continua verificando. Fique em Park para a nova contagem.

      **Reconectando…** — Reconecte-se ao comma e confira o Início antes de tentar de novo. A instalação pode estar em andamento.
    screen: runtime-safe-update-countdown
  - id: progress
    title: "Deixe rodar"
    body: |
      **Baixando** → **Instalando** → **Reiniciar o comma**

      O comma baixa a versão, verifica se ela está completa e inalterada, instala e reinicia o CommaView, e o app mostra cada passo. No Android, você pode trocar de app ou bloquear o celular: a atualização continua, e a notificação mostra o progresso. No iPhone e no iPad, o iOS só mantém por um tempo um app que saiu da tela, então deixe o CommaView aberto; se a atualização terminar com ele fora da tela, uma notificação avisa.

      Até o comma começar a instalar, **Cancelar atualização** a interrompe, e nada muda no seu comma.
    screen: runtime-update-progress
  - id: reboot
    title: "Reinicie o comma para concluir"
    body: |
      Depois de uma atualização do runtime, o comma precisa reiniciar antes de o CommaView voltar a transmitir dele: o openpilot só carrega o novo código de tela do CommaView quando o comma reinicia. O app nunca o reinicia sozinho.

      Toque em **Reiniciar comma** no cartão do Início, ou em **Reiniciar comma agora** na caixa de diálogo, com o carro desligado ou em P. O openpilot para por cerca de um minuto. Você também pode reiniciar pelo próprio comma: **Configurações → Dispositivo → Reiniciar**.
check: "**Atualizado** · Depois do reinício, o Live View roda com a sobreposição."
fixes:
  - q: "“O runtime deste comma é mais novo do que este app instala”"
    a: "Atualize o CommaView e tente de novo. Nada foi alterado no comma."
  - q: "“Atualização necessária”"
    a: "Este app e o runtime deste comma não são novos o bastante um para o outro. Atualize primeiro o CommaView e depois o runtime."
  - q: "“O comma não instalou …: ele usa …, que o CommaView não lista”"
    a: "O runtime anterior continua instalado. Confira as [opções para forks fora da lista](/pt-br/guides/forks#step-unlisted). [Escolha seu comma na configuração](/pt-br/guides/setup#step-choose-comma) e toque em **Reinstalar ou reparar com SSH** se essa opção aparecer."
  - q: "“O carro voltou a andar toda vez que começou, então o comma parou de tentar”"
    a: "Se sair com o carro interromper o início da instalação cinco vezes, estacione e toque em **Tentar de novo**."
  - q: "“Atualização do runtime revertida”"
    a: "O comma voltou ao runtime que tinha. Tente de novo e, se falhar outra vez, [envie um pacote de suporte](/pt-br/guides/support-bundle)."
  - q: "“O CommaView já está atualizando ou desinstalando um runtime”"
    a: "Só uma tarefa de runtime roda por vez. Tente de novo quando ela terminar."
  - q: "Sem sobreposições nem telemetria depois da atualização"
    a: "O comma ainda não reiniciou. Reinicie com o carro desligado ou em P."
related: [releases, uninstall, another-phone]
---
