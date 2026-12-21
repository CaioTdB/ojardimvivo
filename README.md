# Jardim Vivo 🌻

Uma experiência botânica interativa em 3D, feita para abrir no navegador em computadores, tablets e celulares.

## Duas áreas para explorar

### Jardim original
A experiência inicial continua preservada: uma flor em destaque, luz do sol e pequenos cuidados.

- Girassol: inclina a cabeça para acompanhar a posição do sol.
- Tulipa: abre com a luz e recolhe as pétalas no entardecer.
- Rosa: desabrocha gradualmente em camadas.
- Margarida: ao ser tocada/aberta, espalha uma pequena nuvem de pólen dourado e dança com a brisa.
- Regar: chuva visual e efeito sonoro líquido com fluxo, gotas e bolhas.

### Meu jardim
Um segundo cenário 3D para criar uma composição diversa.

- Plante até 100 flores clicando ou tocando no solo.
- Misture margaridas, girassóis, tulipas e rosas no mesmo jardim.
- Gire a câmera arrastando e aproxime/afaste com o scroll ou gesto de pinça.
- Mova o sol para ver girassóis e tulipas reagirem.
- Use **Desfazer** para remover a última flor ou **Limpar tudo** para recomeçar.
- O jardim é salvo automaticamente no armazenamento local do navegador/dispositivo e continua lá após atualizar a página.
- O jardim salvo é específico daquele navegador/dispositivo; não sincroniza automaticamente entre aparelhos.

## Música e efeitos sonoros

A trilha lo-fi original é sintetizada no próprio navegador com Web Audio API. Há efeitos próprios para pétalas, seleção de flores, água, vento, borboleta, brilhos e plantio.

Por segurança, o navegador exige uma interação do visitante antes de reproduzir áudio. O som começa no primeiro toque/clique no jardim ou pelo botão **Ativar som**; o mesmo botão desliga música e efeitos.

## Publicação

Site estático publicado pelo GitHub Pages:

https://caiotdb.github.io/jardim-vivo/

## Requisitos técnicos

- Navegador moderno com WebGL.
- Internet para carregar o Three.js r160 do CDN público.
- Não requer servidor próprio, instalação nem computador ligado para abrir o link.
