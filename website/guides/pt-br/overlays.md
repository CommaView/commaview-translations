---
title: "Escolher a tela de condução e adicionar pacotes de sobreposição"
description: "Escolha como o Live View desenha a via: a tela do comma four, a do comma 3X ou a do próprio CommaView. Depois adicione um pacote de sobreposição com o que seu fork desenha na própria tela."
topic: screens
order: 6
kind: walkthrough
lede: "[Escolher uma tela](/pt-br/guides/overlays#step-switch) · [Adicionar um pacote opcional](/pt-br/guides/overlays#step-store)"
parked: true
updated: 2026-12-26
needs:
  - title: "O Live View funciona"
    text: "O CommaView no seu celular, emparelhado com seu comma. Ainda não? [Configurar o CommaView](/pt-br/guides/setup)."
  - title: "Conta conectada, para a loja"
    text: "Membros navegam pelos pacotes do CommaView. Sem entrar na conta, você ainda pode adicionar um pacote a partir de um arquivo ou link."
steps:
  - id: switch
    title: "Troque de tela no Live View"
    body: |
      No Live View, toque no botão com o nome da tela atual até chegar ao design desejado.
    note: "Onde não cabe ao lado dos outros controles, ele fica em **Mais**, como **Tela de condução**. Enquanto uma gravação está em andamento, ele fica esmaecido: uma gravação mantém a tela com que começou."
  - id: display
    title: "Ou escolha em Configurações › Tela"
    body: |
      Abra **Configurações › Tela**. **Tela de condução** mostra seis segundos de uma viagem sem som. Pause ou reproduza para comparar as telas. Com movimento reduzido, o vídeo começa pausado. Se não puder ser reproduzido, aparece uma foto da estrada.

      **Seus designs** → **Novo design** → **Nome** → **Começar de** → **Criar**

      Escolha um modelo, comece do zero ou copie um design. Você pode personalizar cada widget.
  - id: pick
    title: "Escolha uma tela"
    body: |
      Toque em **Tela de condução** para abrir a lista.

      - **comma four**: MÁX acima da via quando muda, o volante e a confiança ao lado.
      - **comma 3X**: uma borda de status, a caixa MÁX, uma velocidade grande e alertas embaixo.
      - **CommaView**: um caminho fluido, uma mira no veículo à frente e a velocidade, o status e os alertas do próprio CommaView.

      Escolher uma salva a escolha e muda a prévia, as opções e o Live View. Qualquer tela funciona nos dois commas.
    note: "Alertas, avisos e o status do monitoramento do motorista sempre usam as cores do próprio comma, qualquer que seja a tela escolhida."
  - id: store
    title: "Abra a loja de pacotes de sobreposição"
    body: |
      Abra **Configurações › Pacotes de sobreposição**. Se já tiver um pacote, **Seus pacotes** abre primeiro. Toque em **Explorar** para procurar outro. Sem pacotes, **Explorar** abre primeiro.
    tabs:
      - label: "Conta conectada"
        body: |
          A loja lista primeiro os pacotes **Oficiais** do CommaView e depois os da **Comunidade**, todos revisados pelo CommaView. **Para seu comma** oferece o pacote oficial do fork que seu comma roda. Busque, ou filtre a lista com **Todos**, **Oficiais**, **Comunidade** e **Para meus commas**.
      - label: "De um arquivo ou link"
        body: |
          Alguém compartilhou um arquivo `.cvpack` ou um link (GitHub, um gist, um anexo do Discord)? Abra **Seus pacotes** e, em **Adicionar um pacote você mesmo**, toque em **Instalar de um arquivo** ou **Colar um link**. O CommaView não revisou um pacote adicionado assim, e a caixa de diálogo de instalação avisa isso.
  - id: install
    title: "Instale um pacote"
    body: |
      Toque em um pacote para ver a prévia, os forks em que ele funciona (**Funciona em**) e o que ele acrescenta ao Live View. Toque em **Instalar** e depois em **Instalar** de novo na caixa de diálogo. O pacote vai para este celular e para os seus commas emparelhados.
    note: "Um pacote oficial só roda nos forks para os quais foi feito. Se nenhum dos seus commas emparelhados roda um deles, a caixa de diálogo avisa; ele instala mesmo assim, mas não aparece no Live View até algum rodar."
  - id: drive
    title: "Veja na próxima viagem"
    body: |
      Conecte o celular ao comma para transferir o pacote. Desligue o carro para o pacote iniciar. Ao ligar o carro de novo, confira o Live View ainda estacionado.

      Para desativar um pacote, abra **Seus pacotes**: cada pacote tem um único botão, para este celular e todos os commas emparelhados juntos.
check: |
  Abra o Live View de novo e confira se a tela escolhida foi mantida.

  Nos [Detalhes](/pt-br/guides/live-view#step-details) do Live View, a linha **Pacotes de sobreposição** mostra o nome do pacote e diz que ele está **rodando**.
fixes:
  - q: "O seletor de tela de condução está esmaecido"
    a: "Há uma gravação em andamento. Pare a gravação, ou espere terminar, e depois troque."
  - q: "Os Detalhes dizem que o pacote “não é para este fork”"
    a: "O pacote foi feito para a tela de outro fork e não desenha nada na sua. Os pacotes oficiais dizem para quais forks são em **Funciona em**. [Identifique seu fork](/pt-br/guides/forks#step-details)"
  - q: "O pacote ainda não aparece no Live View"
    a: "Ele chega ao seu comma quando seu celular se conecta a ele, e começa a rodar lá quando o carro está desligado. Desligue e ligue o carro de novo com o celular na rede do comma e depois abra o Live View."
  - q: "“Entre para ver os pacotes do CommaView”"
    a: "A loja lista os pacotes do CommaView para membros com a conta conectada. Toque em **Entrar**. Os pacotes que já estão no celular continuam funcionando enquanto você está fora da conta."
  - q: "“Não é possível acessar my.commaview.com”"
    a: "Verifique a conexão com a internet deste celular e toque em **Tentar de novo**. **Seus pacotes** continua listando tudo o que está no celular."
related: [live-view, record, forks]
blogPost: commaview-0-0-166-languages-browser-view
---

## As opções de cada tela

Abaixo da prévia, **Configurações › Tela** mostra as opções da tela escolhida:

- **Opções de comma four**: **Enquadramento da prévia** (igualar exatamente o enquadramento do comma four, mostrar mais da câmera ou cortá-la para preencher esta tela) e **Painel de confiança compacto** (um painel e uma bola menores, para mais vídeo).
- **Opções de CommaView**: **Enquadramento da câmera** (**Preencher tela** corta a câmera para preencher uma tela na horizontal; **Câmera inteira** mostra tudo, com faixas pretas onde for preciso) e **Reduzir movimento**, que deixa parados o caminho, a velocidade e a mira do CommaView.
- **comma 3X**: nenhuma. Ela é desenhada como o comma a desenha.

Depois, **Em todas as telas**: **Posição do motorista**, que espelha os controles, **Tema**, **Contraste diurno** para sol e reflexos, e **Bordas da tela** para uma tela do carro que corta as bordas da imagem ([telas do carro](/pt-br/guides/ai-box#step-edges)).

## De onde vem uma sobreposição

O CommaView não adivinha o que desenhar. O runtime no seu comma envia, ao lado do vídeo, os mesmos dados de condução que a própria tela do openpilot lê (o caminho, as faixas, o carro à frente, as velocidades, os alertas, o monitoramento do motorista), e o app os desenha no seu celular, alinhados com a câmera que está mostrando. Quando esses dados chegam atrasados, faltam ou são para outra câmera, o CommaView deixa essa parte de fora em vez de desenhar algo que pode estar errado.

## Segurança

Escolha a tela e instale pacotes estacionado. Não mexa no CommaView enquanto dirige: mantenha os olhos na via e as mãos no volante, como o openpilot pede. Uma sobreposição é algo para olhar, não uma ajuda à direção: os alertas do seu comma e os instrumentos do seu carro vêm primeiro. O ícone de monitoramento do motorista não prova atenção.
