# Blocos 3D

Jogo de blocos 3D para celular, instalável como app, com multiplayer entre amigos.

## Publicar no GitHub Pages

1. No GitHub, crie um repositório novo (por exemplo `blocos3d`), público.
2. Envie todos os arquivos desta pasta para a raiz do repositório (botão **Add file > Upload files**).
3. Vá em **Settings > Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em 1 a 2 minutos o jogo estará em `https://SEU-USUARIO.github.io/blocos3d/`.

## Instalar como app

- **Android (Chrome):** menu ⋮ > **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** botão Compartilhar > **Adicionar à Tela de Início**.

Depois de aberto uma vez, o jogo funciona offline (menos o multiplayer).

## Jogar com amigos

1. Uma pessoa toca em **Criar mundo** (com ou sem seed). Ela é o **anfitrião**.
2. O código do mundo aparece no topo (por exemplo `OURO42.K7P2`). Toque nele para ver de novo.
3. Os amigos abrem o app, digitam o código em **Entrar com código** e caem no mesmo mundo.

Detalhes importantes:

- O anfitrião precisa manter o jogo aberto. Se ele sair, os amigos continuam sozinhos no mundo que já carregaram.
- O mundo do anfitrião é salvo no aparelho dele. Para continuar depois, ele toca em **Continuar** no menu, e o código continua o mesmo.
- A conexão é direta entre os aparelhos (WebRTC, via PeerJS). Funciona bem no mesmo Wi-Fi e na maioria das redes. Algumas redes móveis ou corporativas bloqueiam esse tipo de conexão. Se não conectar, tente outro Wi-Fi ou outro anfitrião.
- A página pública do PeerJS (`0.peerjs.com`) só ajuda a apresentar os aparelhos uns aos outros. Os blocos e posições não passam por ela.

## Atualizar o jogo

Ao trocar arquivos no repositório, mude também `const V = 'blocos3d-v1'` em `sw.js` (por exemplo para `v2`), para os celulares baixarem a versão nova.

## Arquivos

- `index.html`: o jogo inteiro.
- `three.min.js` (three.js r128) e `peerjs.min.js` (PeerJS 1.5.4): bibliotecas, incluídas para funcionar offline.
- `manifest.webmanifest`, `sw.js` e `icon-*.png`: parte do app instalável.
