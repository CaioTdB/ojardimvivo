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
Um cenário 3D mais vivo para criar uma composição diversa.

- Plante até 100 flores clicando ou tocando no solo.
- Misture as oito espécies no mesmo jardim.
- O cenário vem com ilhas de flores silvestres, canteiros laterais e gramado com variação.
- Caminho sinuoso de pedras, arco de madeira, árvores ornamentais, arbustos, banco e pequenos cogumelos.
- Lago ornamental com folhas flutuantes e ondulações animadas.
- Borboletas voam entre os canteiros e vaga-lumes piscam pelo jardim.
- Arraste para girar a câmera e aproxime/afaste com scroll ou gesto de pinça.
- Mova o sol para ver girassóis, tulipas e lírios reagirem.
- **Desfazer** remove a última flor que você plantou; **Limpar tudo** remove só as flores criadas pelo visitante. Os elementos decorativos permanecem.
- O jardim é salvo automaticamente no armazenamento local do navegador/dispositivo e continua lá após atualizar a página.
- O jardim salvo é específico daquele navegador/dispositivo; não sincroniza automaticamente entre aparelhos.

## Música e efeitos sonoros

A trilha lo-fi original é sintetizada no navegador com Web Audio API.

Há sons próprios para flores, pétalas, água ao regar, vento, borboletas, brilhos e plantio. As borboletas têm pequenos sons de asas durante a visita.

Por segurança, o navegador exige uma interação antes de reproduzir áudio. O som começa no primeiro toque/clique no jardim ou pelo botão **Ativar som**; o mesmo botão desliga música e efeitos.

## Visual e compatibilidade

A identidade visual usa degradês suaves em rosa, lavanda, pêssego e verde, com flores e estrelas discretas nas bordas. A decoração se adapta a desktop e celular.

- Navegador moderno com WebGL.
- Internet para carregar o Three.js r160 do CDN público.
- Não requer servidor próprio, instalação nem computador ligado para abrir o link.


## Visitantes e flores do jardim principal

- Ao escolher uma espécie, as 14 flores pequenas ao redor da flor principal mudam para a mesma família de cores e formato.
- Há 20 flores menores, em três escalas visuais; acompanham a espécie escolhida, continuam menores que a flor central e podem ser tocadas para florescer e soltar partículas de pólen.
- Abelha, beija-flor e borboleta são visitantes opcionais, cada um com seu próprio botão; começam ocultos e podem ser ativados ou recolhidos independentemente.
- Quando ativados, visitam a flor principal e as flores menores, com movimentos de aproximação e partículas de pólen.
- Os três visitantes aparecem juntos, sem precisar ativar ferramentas separadas.
