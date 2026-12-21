# Jardim Vivo 🌻

Uma experiência botânica interativa em 3D, feita para abrir no navegador em computadores, tablets e celulares.

## Experimente

- Margarida: pétalas delicadas que balançam com a brisa.
- Girassol: inclina a cabeça para acompanhar a posição do sol.
- Tulipa: abre com a luz e recolhe as pétalas no entardecer.
- Rosa: desabrocha em camadas, pétala por pétala.
- Clique na flor para abrir ou recolher as pétalas.
- Arraste a cena para girar a câmera e use o scroll para aproximar.
- Regue o jardim, crie vento, chame uma borboleta e espalhe brilhos.
- As frases do jardim são sorteadas novamente a cada visita ou recarga.

## Música e efeitos sonoros

A trilha lo-fi é sintetizada no próprio navegador com Web Audio API, acompanhada de sons originais para pétalas, seleção de flores, água, vento, borboletas, brilhos e movimento do sol.

Por segurança, os navegadores exigem uma interação do visitante antes de reproduzir áudio. A música e os efeitos começam no primeiro toque/clique em uma área do jardim ou pelo botão **Ativar som**. O mesmo botão desliga todo o áudio.

## Publicação

Site estático publicado pelo GitHub Pages a partir da branch `main`, pasta `/`.

Endereço: https://caiotdb.github.io/jardim-vivo/

## Requisito técnico

O site usa Three.js r160, carregado de um CDN público. É necessária conexão à internet para baixar a biblioteca 3D e WebGL habilitado no navegador. O áudio é sintetizado localmente, sem arquivos de música externos.

## Arquivos

- `index.html` — aplicação completa.
- `favicon.svg` — ícone do site.
- `THIRD-PARTY-NOTICES.txt` — aviso de licença do Three.js.
