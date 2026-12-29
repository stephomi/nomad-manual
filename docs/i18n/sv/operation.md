# ![](/icons/operation.webp) Operation {#operation}

Den här menyn tillämpar en operation på hela ytan av de valda objekten på en gång: jämna ut, slappna av, polera, blås upp, justera färgerna, gör målningen och masken suddigare eller skarpare.

![](/images/operation_overview.webp)

## Översikt {#overview}

Medan en pensel bara verkar där du drar, verkar en operation på varje vertex i de valda objekten i ett enda svep. Rubriken visar objektets namn, eller antalet objekt när flera är valda.

Varje operation är ett skjutreglage: dra det åt höger för att tillämpa mer, åt vänster för att tillämpa mindre (eller den motsatta operationen, för reglage med en pil på båda sidor). Reglaget går tillbaka till noll när du släpper det, och varje drag blir ett enda steg i [Historik](history.md), så du kan tillämpa en operation flera gånger i små doser.

::: tip
Operationerna är ett snabbt sätt att städa upp ett helt nät efter en voxel-remesh eller en boolesk operation: lite `Slappna av` jämnar ut trianglarna, lite `Jämna ut` tar bort bruset, utan att du behöver leta upp varje ställe med en pensel.
:::

## Filter {#filters}

Knapparna högst upp begränsar var operationerna verkar:

* `Mask` - Maskerade områden lämnas orörda.
* `Dölj` - Dolda områden lämnas orörda.
* `Förskjutning` - (Med ett [lager](layers.md) valt) Bara de områden där det aktiva lagret innehåller skulptering påverkas, så du kan jämna ut eller blåsa upp innehållet i ett lager utan att röra resten.

## Utjämning {#smoothing}

Knapparna högst upp ändrar hur reglagen under dem beter sig:

* `Bevara kanter` - Vertexar på nätets kant (kanten runt ett hål) står stilla.
* `Skarp gräns` - Gränserna mellan [ytgrupper](tools.md#facegroup) glider bara längs sig själva, så att varje grupp behåller sin kontur.
* `Enhetlig` - Skalar utjämningen efter polygonernas lokala storlek, så att glesa områden inte jämnas ut snabbare än täta. Använd det när polygontätheten varierar mycket.
* `Bevara hörn` - Med `Skarp gräns` på hålls gränserna fast där de svänger mer än den här vinkeln, så hörnen förblir skarpa medan sidorna jämnas ut. Slå på det med dess kryssruta.

Dra sedan i ett reglage:

* `Jämna ut` - Jämnar ut ytan. Dra åt vänster för att `Skärpa` den i stället.
* `Bevara volymen` - Jämnar ut utan att ytan krymper. Dra åt vänster för att `Skärpa` den i stället.
* `Slappna av` - Jämnar ut polygonerna men behåller formen.

## Polera {#polish}

Plattar ut ytan till rena fasetter, som verktyget [Polera](tools.md#polish). `Vinkel` bestämmer vilka ytor som plattas ut tillsammans: ytor som böjer sig mindre än den här vinkeln blir en enda fasett. En lägre vinkel behåller fler veck och mindre fasetter.

## Blås upp {#inflate}

* `Blås upp` - Trycker ytan utåt längs dess normaler, eller inåt när du drar åt vänster.
* `Ballong` - Blåser upp på ett rundare och mjukare sätt, som om du blåste in luft i objektet. Dra åt vänster för att krympa det: tunna delar som armar krymper långsammare än stora volymer, så de klarar sig längre. Det kräver att `Normal (Relax)` är på.
* `Normal (Relax)` - Jämnar ut riktningen som ytan rör sig i, så att små detaljer inte exploderar åt alla håll. Höj värdet för ett jämnare resultat, eller stäng av det med dess kryssruta.

## Färgjusteringar {#color-adjustments}

Välj kanalen att justera, `Färg`, `Grovhet`, `Metallitet`, `Opacitet`, `Täthet` (tätheten som målas för [Quad Remesher](tools.md#quad-remesher), när objektet har någon) eller `Mask`, och sedan:

* `Exponering` - Gör värdena ljusare eller mörkare.
* `Mättnad` - (Bara `Färg`) Mer eller mindre livfulla färger.
* `Kontrast` - Sprider ut värdena, eller för dem närmare varandra.
* `Färgton` - Förskjuter färgerna runt färghjulet.

## Oskärpa {#blur}

Gör de valda kanalerna suddiga över ytan: slå på `Färg`, `Grovhet`, `Metallitet`, `Opacitet`, `Täthet` eller `Mask`, och dra sedan i `Oskärpa`. Dra åt vänster för att `Skärpa` i stället.

För masken är det samma sak som reglaget `Sudda` i verktyget [Mask](tools.md#mask). Här kan du göra även målningskanalerna suddiga.
