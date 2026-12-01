# Mapa de Autoavaliação Sistêmica (Método LEGADO)

O mapa original é o `index.html` desta raiz. Ele é a fonte: para mudar o mapa, mude este arquivo.

Desde 30/11/2026 o mapa está no ar em **https://www.dragloriarabello.com/roda-legado/** (quem digita `dragloriarabello.com/roda-legado/` chega lá). Desde 01/12/2026 o mesmo mapa responde também em **https://www.dragloriarabello.com/mapadeautoavaliacaosistemica/**. Quem publica é o repositório `rafa-guzzo/dragloriarabello-site` (Cloudflare Pages), que copia o `index.html` daqui, sem mudança, a cada publicação.

## Como atualizar o mapa

1. Mudar o `index.html` desta raiz e fazer push na `main`.
2. Rodar o workflow `Publicar` do `rafa-guzzo/dragloriarabello-site` (botão "Run workflow" em Actions, ou `gh workflow run Publicar -R rafa-guzzo/dragloriarabello-site`). Ele traz o mapa daqui, publica e confere byte a byte o que ficou no ar.

## O endereço antigo

O GitHub Pages deste repositório publica só a pasta `docs/`, cujo `index.html` leva quem abre https://rafa-guzzo.github.io/roda-legado/ para o endereço novo. O mapa da raiz não é mais servido pelo GitHub Pages.

As respostas do mapa ficam guardadas no navegador de quem preenche, separadas por endereço: quem começou no endereço antigo recomeça do zero no novo.
