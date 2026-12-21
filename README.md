# Jardim Vivo 🌻

Uma experiência botânica interativa em 3D, feita para abrir no navegador em computadores, tablets e celulares.

Endereço público: https://caiotdb.github.io/ojardimvivo/

## Duas áreas para explorar

### Jardim original
A experiência inicial continua preservada: uma flor em destaque, luz do sol e pequenos cuidados.

- Margarida: solta uma nuvem de pólen dourado ao ser tocada.
- Girassol: inclina a cabeça para acompanhar a posição do sol.
- Tulipa: abre com a luz e recolhe as pétalas ao entardecer.
- Rosa: desabrocha gradualmente em camadas.
- Astromélia (também conhecida como lírio-dos-incas): pétalas coral e magenta com pequenas marcas pintadas.
- Rosa branca: abre em espiral, com pétalas marfim e brancas peroladas.
- Lírio oriental: seis pétalas em estrela e estames dourados.
- Peônia: muitas pétalas onduladas em tons de rosa e lilás.

### Meu jardim
Um segundo cenário 3D para criar uma composição diversa.

- Plante até 100 flores clicando ou tocando no solo.
- Misture as oito espécies no mesmo jardim.
- Gire a câmera arrastando e aproxime/afaste com scroll ou gesto de pinça.
- Mova o sol para observar os girassóis, tulipas e lírios reagirem.
- Use **Desfazer** para remover a última flor ou **Limpar tudo** para recomeçar.
- O jardim é salvo automaticamente no armazenamento local do navegador/dispositivo e continua lá após atualizar a página.
- O jardim salvo é específico daquele navegador/dispositivo; não sincroniza automaticamente entre aparelhos.

## Música e efeitos sonoros

A trilha lo-fi original é sintetizada no navegador com Web Audio API.

Há sons específicos para:
- Flores e pétalas.
- Água ao regar.
- Vento.
- Borboletas, com pequenos sons de asas enquanto visitam o jardim.
- Brilhos e partículas luminosas.
- Plantio e seleção das espécies.

Por segurança, o navegador exige uma interação antes de reproduzir áudio. O som começa no primeiro toque/clique no jardim ou pelo botão **Ativar som**; o mesmo botão desliga música e efeitos.

## Requisitos técnicos

- Navegador moderno com WebGL.
- Internet para carregar o Three.js r160 do CDN público.
- Não requer servidor próprio, instalação nem computador ligado para abrir o link.
