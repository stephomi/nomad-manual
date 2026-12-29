# ![](/icons/operation.webp) Operação {#operation}

Este menu aplica uma operação a toda a superfície dos objetos selecionados de uma só vez: suavizar, relaxar, polir, inflar, ajustar as cores, desfocar ou aumentar a nitidez da pintura e da máscara.

![](/images/operation_overview.webp)

## Visão geral {#overview}

Enquanto um pincel age onde você passa o traço, uma operação age em todos os vértices dos objetos selecionados de uma vez. O título mostra o nome do objeto, ou o número de objetos quando vários estão selecionados.

Cada operação é um controle deslizante: arraste para a direita para aplicar mais, e para a esquerda para aplicar menos (ou a operação oposta, nos controles com uma seta dos dois lados). O controle volta a zero quando você solta, e cada arraste é um único passo no [Histórico](history.md), então você pode aplicar uma operação várias vezes em pequenas doses.

::: tip
As operações são um jeito rápido de limpar uma malha inteira depois de um remalhamento por voxels ou de uma booleana: um pouco de `Relaxar` uniformiza os triângulos, um pouco de `Suavizar` remove o ruído, sem precisar caçar cada ponto com um pincel.
:::

## Filtros {#filters}

Os botões no topo limitam onde as operações se aplicam:

* `Máscara` - As áreas mascaradas não são afetadas.
* `Ocultar` - As áreas ocultas não são afetadas.
* `Deslocamento` - (Com uma [camada](layers.md) selecionada) Só as áreas onde a camada ativa tem escultura são afetadas, assim você pode suavizar ou inflar o conteúdo de uma camada sem mexer no resto.

## Suavização {#smoothing}

Os botões no topo mudam como os controles abaixo deles se comportam:

* `Manter bordas` - Os vértices na borda da malha (a beirada de um buraco) ficam parados.
* `Borda afiada` - As bordas entre os [grupos de faces](tools.md#facegroup) só deslizam ao longo de si mesmas, então cada grupo mantém o seu contorno.
* `Uniforme` - Ajusta a suavização ao tamanho local dos polígonos, para que as áreas pouco densas não sejam suavizadas mais rápido que as densas. Use quando a densidade de polígonos varia muito.
* `Manter cantos` - Com `Borda afiada` ativada, as bordas ficam fixas onde fazem uma curva maior que este ângulo, de modo que os cantos continuam vivos enquanto os lados são suavizados. Use a caixa de seleção para ativá-lo.

Depois, arraste um controle:

* `Suavizar` - Suaviza a superfície. Arraste para a esquerda para `Aumentar nitidez` em vez disso.
* `Manter volume` - Suaviza sem encolher a superfície. Arraste para a esquerda para `Aumentar nitidez` em vez disso.
* `Relaxar` - Uniformiza os polígonos, mantendo a forma.

## Polir {#polish}

Achata a superfície em facetas limpas, como a ferramenta [Polir](tools.md#polish). `Ângulo` define quais faces são achatadas juntas: faces que se curvam menos que esse ângulo viram uma única faceta. Um ângulo menor mantém mais vincos e facetas menores.

## Inflar {#inflate}

* `Inflar` - Empurra a superfície para fora ao longo das normais, ou para dentro quando você arrasta para a esquerda.
* `Balão` - Infla de um jeito mais redondo e suave, como se você soprasse ar dentro do objeto. Arraste para a esquerda para encolhê-lo: as partes finas, como os braços, encolhem mais devagar que os volumes grandes, então resistem por mais tempo. Precisa de `Normal (Relaxar)` ativado.
* `Normal (Relaxar)` - Suaviza a direção em que a superfície se move, para que os pequenos detalhes não explodam em todas as direções. Aumente para um resultado mais uniforme, ou use a caixa de seleção para desativá-lo.

## Ajustes de cor {#color-adjustments}

Escolha o canal a ajustar, `Cor`, `Aspereza`, `Metalidade`, `Opacidade`, `Densidade` (a pintura de densidade do [Quad Remesher](tools.md#quad-remesher), quando o objeto tem alguma) ou `Máscara`, e depois:

* `Exposição` - Clareia ou escurece os valores.
* `Saturação` - (Só `Cor`) Cores mais ou menos vivas.
* `Contraste` - Afasta os valores entre si, ou os aproxima.
* `Matiz` - Desloca as cores ao longo do círculo cromático.

## Desfoque {#blur}

Desfoca os canais selecionados pela superfície: ative `Cor`, `Aspereza`, `Metalidade`, `Opacidade`, `Densidade` ou `Máscara` e arraste `Desfocar`. Arraste para a esquerda para `Aumentar nitidez` em vez disso.

Para a máscara, é o mesmo que o controle `Desfocar` da ferramenta [Máscara](tools.md#mask). Aqui você também pode desfocar os canais de pintura.
