---
title: "CommaView 0.0.167: navegação para todos os membros, a foto do seu carro e um tema claro"
description: "O CommaView 0.0.167 abre a navegação a todos os membros, com Enviar ao comma e lugares compartilhados de apps de mapas, guarda a foto do seu carro no comma e traz um tema claro."
date: 2026-11-28
slug: commaview-0-0-167-navigation-car-photo-light-theme
tags:
  - navigation
  - light theme
  - languages
  - openpilot
heroLabel: "Notas de versão"
draft: false
---

O CommaView 0.0.167 já está disponível para todos no beta. A **navegação** sai do acesso antecipado para todos os membros, com **Enviar ao comma** para os forks que navegam por conta própria e lugares compartilhados do Google Maps ou do Apple Maps. **A foto do seu carro** fica guardada no comma para todos os celulares emparelhados, o CommaView ganhou um **tema claro**, e o Live View acompanha a nova tela do comma four no openpilot 0.11.3 e a mais recente do sunnypilot.

Ele vem com o runtime `v0.0.63-beta`. Atualize antes o CommaView, depois o runtime pelo app quando ele oferecer, e reinicie o comma quando o app pedir. Ele inclui tudo do 0.0.166.

## Navegação para todos os membros

A navegação não é mais ativada por conta: todo membro conectado tem Para onde?, a busca, a prévia da rota e a orientação curva a curva no Live View.

**As rotas precisam da sua própria chave do Stadia Maps**, adicionada em Configurações › Mapas e navegação (**Obter uma chave no Stadia Maps** abre o cadastro deles). O CommaView não calcula mais rotas com uma chave própria. Sem a sua, Para onde?, a busca, os lugares e o Enviar ao comma continuam funcionando, e a prévia da rota pede para você adicionar uma, com **Adicionar sua chave**. Sua chave fica criptografada no seu celular, fora dos backups, e vai só para o Stadia Maps.

- **Um lugar compartilhado de um app de mapas.** Compartilhe um lugar do Google Maps ou do Apple Maps com o CommaView, e o Início abre a prévia da rota no cartão do comma. Um endereço sem posição abre a busca com ele já digitado, e os links curtos são seguidos até o lugar primeiro.
- **Enviar ao comma.** Abaixo de Iniciar na prévia da rota, quando o fork do seu comma tem uma navegação própria que aceita um destino: StarPilot, carrotpilot e a navegação do openpilot (alfa). Ele pergunta antes, dizendo o que o fork faz com a condução quando tem uma rota, com as configurações atuais (o StarPilot pode reduzir nas curvas; o carrotpilot pode virar sozinho), depois envia o lugar, e o fork planeja a própria rota. Onde a navegação do openpilot (alfa) está desligada, **Ligar a navegação (alfa)** a liga; onde o fork não tem com o que calcular a rota, **Enviar sua chave do Mapbox** coloca a sua própria chave onde o fork a lê. Encerrar a viagem apaga o destino do comma.
- **Enviar cada viagem a este comma.** Uma chave abaixo de Enviar ao comma, para cada comma: depois que você concorda com o que o fork faz com a condução, cada viagem que você inicia é enviada a ele e apagada quando termina. Se mais tarde as configurações do fork fizerem mais com a condução, o envio pausa até você concordar de novo.
- **Orientação no seu idioma.** O cartão de curva e a voz falam alemão, espanhol, francês, japonês, coreano, português, turco, ucraniano ou chinês simplificado, nas suas unidades de distância. Os serviços de rota não têm tailandês nem chinês tradicional, então ali a orientação continua em inglês, e Configurações › Mapas e navegação avisa isso. Para onde? por voz escuta no idioma do app.
- **Um só Tema do mapa para todos os mapas.** Configurações › Mapas e navegação › Tema do mapa agora define todos os mapas que o app desenha. A nova opção, **Igual ao app**, é o padrão.

Enviar um destino ao comma precisa do runtime `v0.0.63-beta`. O Enviar ao comma ainda não foi testado dirigindo em todos os forks que ele suporta; conte como ele se sai no seu.

## A foto do seu carro

Em Configurações do dispositivo, o lápis na imagem do carro escolhe uma foto do seu próprio carro. Ela fica salva no comma, então todos os celulares emparelhados com ele mostram a mesma imagem, e cada celular guarda uma cópia para quando o comma não está por perto. **Usar a imagem do CommaView** volta à nossa.

- Trocá-la precisa do comma conectado e do runtime `v0.0.63-beta`. Longe do comma, o lápis avisa.
- Uma foto na horizontal, de lado ou de três quartos pela frente, com o carro inteiro no enquadramento, é a que melhor cabe no cartão. O menu avisa isso.
- A foto é salva sem a localização nem outros dados da câmera. O comma a reconhece por um hash do carro, então seu VIN nunca chega até ele. Ele guarda fotos de até 8 carros, e recusa uma nova enquanto estiver com pouco espaço para as viagens.
- Esquecer um comma num celular apaga a cópia desse celular.

## Um tema claro

Configurações › Tela › **Tema**: **Auto**, o padrão, é claro do nascer ao pôr do sol onde o seu comma está e escuro à noite. **Igual ao celular**, **Claro** e **Escuro** fazem o que dizem. O que é desenhado sobre o vídeo e os mapas continua escuro em qualquer tema.

## openpilot 0.11.3 e sunnypilot 2026.003

- **openpilot 0.11.3 no comma four.** O openpilot 0.11.3 redesenhou a tela do comma four: um painel lateral preto à esquerda com o ícone do motorista, o indicador longitudinal e o volante, e a câmera à direita. O Live View agora acompanha a versão que o seu comma roda, então um comma no 0.11.3 mostra o visual novo e as versões anteriores mantêm o antigo.
- **sunnypilot 2026.003.** Na versão mais recente do sunnypilot, baseada no openpilot 0.11.3, o comma 3X não tem o botão do modo experimental, como a própria tela do sunnypilot também não tem mais. As versões anteriores do sunnypilot e os forks com a tela anterior dele continuam como antes.

Nenhum dos dois foi testado dirigindo com o CommaView ainda. O runtime é compilado e verificado com o novo layout do openpilot 0.11.3.

## Também no 0.0.167

- **Manter a barra de status.** Configurações › Tela › Manter a barra de status mostra o relógio do celular acima do Live View em vez de usar a tela inteira.
- **A atualização do runtime primeiro.** Quando o seu comma tem uma atualização do runtime, o cartão dela no Início vem antes de Para onde?.
- **Recursos novos sem Atualizar acesso.** O app pega sozinho o que está ativado para a sua conta, na primeira vez que abre depois de uma atualização e no máximo a cada 10 minutos depois disso.
- **Emparelhar pela tela do comma.** Num comma com o fork do sunnypilot do CommaView, Configurações › CommaView no comma mostra um código de uso único: escaneie no CommaView, ou digite com o endereço do comma. Ele funciona uma vez, por 10 minutos. Com o runtime `v0.0.63-beta`, o fork do sunnypilot do CommaView é instalado como sunnypilot.
- **Números como o seu idioma escreve**: “1,2 GB” e “1,2 km” em alemão, francês, espanhol, português, turco e ucraniano. Restam menos palavras em inglês, e as traduções ficaram melhores.
- **Imagens de carros** para 16 carros mais novos, e duas redesenhadas.
- **Os pacotes de sobreposição** podem desenhar a marcha, usar fontes próprias, seguir o tema do app e desenhar a curva da trajetória. O estúdio de pacotes funciona no celular.

## Acesso antecipado

As rotas pela sua própria conta do Mapbox (com trânsito ao vivo), Transmitir para X, Twitch, Kick e Facebook, Só vídeo para FrogPilot e KisaPilot, as configurações do fork, a criação de pacotes de sobreposição e o Surround continuam ativados por conta, para um grupo limitado de testadores. Se quiser ajudar a testar, fale com a gente no nosso [Discord](https://discord.gg/UuMhz9K8ft) e esteja pronto para contar como eles se saem nas suas viagens.

## Como atualizar

O CommaView está num beta só para convidados. Se você está dentro, o app oferece o 0.0.167 sozinho. Atualize o CommaView, depois o runtime do seu comma pelo app, e reinicie o comma quando ele pedir.

## Leia também

- [Navegação](/pt-br/guides/navigation)
- [Quais forks do openpilot funcionam com o CommaView](/pt-br/forks)
- [Novidades](/pt-br/whats-new) de cada versão

O CommaView não é oficial nem afiliado à comma.ai, ao sunnypilot, ao StarPilot, ao carrotpilot ou aos outros forks citados. É um software beta e não é um sistema de segurança: nunca deixe que ele tire sua atenção da direção.
