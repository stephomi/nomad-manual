# ![](/icons/operation.webp) Operatie {#operation}

Dit menu past in één keer een bewerking toe op het hele oppervlak van de geselecteerde objecten: gladstrijken, ontspannen, polijsten, opblazen, de kleuren aanpassen, en het schilderwerk en het masker vervagen of verscherpen.

![](/images/operation_overview.webp)

## Overzicht {#overview}

Een penseel werkt waar je een streek zet, maar een operatie werkt in één keer op elke vertex van de geselecteerde objecten. De titel toont de naam van het object, of het aantal objecten als er meerdere geselecteerd zijn.

Elke operatie is een schuifregelaar: sleep naar rechts om meer toe te passen, naar links om minder toe te passen (of de tegenovergestelde bewerking, bij schuifregelaars met een pijl aan beide kanten). De schuifregelaar springt terug naar nul zodra je loslaat, en elke sleepbeweging is één stap in de [Geschiedenis](history.md), zodat je een operatie meerdere keren in kleine doses kunt toepassen.

::: tip
Met de operaties ruim je snel een hele mesh op na een voxel-remesh of een booleaanse bewerking: een beetje `Ontspannen` maakt de driehoeken gelijkmatiger, een beetje `Gladstrijken` haalt de ruis weg, zonder dat je elk plekje met een penseel hoeft op te zoeken.
:::

## Filters {#filters}

De knoppen bovenaan beperken waar de operaties werken:

* `Masker` - Gemaskerde gebieden blijven onaangeroerd.
* `Verbergen` - Verborgen gebieden blijven onaangeroerd.
* `Offset` - (Met een [laag](layers.md) geselecteerd) Alleen de gebieden waar de actieve laag sculptwerk bevat worden beïnvloed, zodat je de inhoud van een laag kunt gladstrijken of opblazen zonder de rest aan te raken.

## Gladstrijken {#smoothing}

De knoppen bovenaan bepalen hoe de schuifregelaars eronder werken:

* `Randen behouden` - Vertices op de rand van de mesh (de rand van een gat) blijven op hun plek.
* `Scherpe grens` - De grenzen tussen [vlakkengroepen](tools.md#facegroup) schuiven alleen langs zichzelf, zodat elke groep zijn omtrek behoudt.
* `Uniform` - Past het gladstrijken aan de lokale grootte van de polygonen aan, zodat grove gebieden niet sneller glad worden dan dichte. Gebruik het wanneer de dichtheid van de polygonen sterk wisselt.
* `Hoeken behouden` - Met `Scherpe grens` aan blijven de grenzen vast op plekken waar ze meer dan deze hoek afbuigen, zodat de hoeken scherp blijven terwijl de zijden glad worden. Zet het aan met het vinkje.

Sleep daarna aan een schuifregelaar:

* `Gladstrijken` - Strijkt het oppervlak glad. Sleep naar links om het in plaats daarvan te `Verscherpen`.
* `Volume behouden` - Strijkt glad zonder dat het oppervlak krimpt. Sleep naar links om het in plaats daarvan te `Verscherpen`.
* `Ontspannen` - Maakt de polygonen gelijkmatiger en behoudt de vorm.

## Polijsten {#polish}

Maakt het oppervlak vlak in strakke facetten, zoals het gereedschap [Polijsten](tools.md#polish). `Hoek` bepaalt welke vlakken samen vlak worden: vlakken die minder dan deze hoek buigen, worden één facet. Een kleinere hoek behoudt meer vouwen en geeft kleinere facetten.

## Opblazen {#inflate}

* `Opblazen` - Duwt het oppervlak naar buiten langs de normalen, of naar binnen als je naar links sleept.
* `Ballon` - Blaast ronder en zachter op, alsof je lucht in het object blaast. Sleep naar links om het te laten krimpen: dunne delen zoals armen krimpen langzamer dan grote volumes, zodat ze langer overeind blijven. Hiervoor moet `Normaal (Ontspannen)` aan staan.
* `Normaal (Ontspannen)` - Maakt de richting waarin het oppervlak beweegt vloeiender, zodat kleine details niet alle kanten op schieten. Verhoog het voor een gelijkmatiger resultaat, of zet het uit met het vinkje.

## Kleuraanpassingen {#color-adjustments}

Kies het kanaal dat je wilt aanpassen: `Kleur`, `Ruwheid`, `Metaalheid`, `Dekking`, `Dichtheid` (de geschilderde dichtheid van de [Quad Remesher](tools.md#quad-remesher), als het object die heeft) of `Masker`. Daarna:

* `Belichting` - Maakt de waarden lichter of donkerder.
* `Verzadiging` - (Alleen `Kleur`) Meer of minder levendige kleuren.
* `Contrast` - Spreidt de waarden uit elkaar, of brengt ze dichter bij elkaar.
* `Kleurtoon` - Verschuift de kleuren over de kleurencirkel.

## Vervagen {#blur}

Vervaagt de gekozen kanalen over het oppervlak: zet `Kleur`, `Ruwheid`, `Metaalheid`, `Dekking`, `Dichtheid` of `Masker` aan en sleep dan aan `Vervagen`. Sleep naar links om in plaats daarvan te `Verscherpen`.

Voor het masker is dit hetzelfde als de schuifregelaar `Vervagen` van het gereedschap [Masker](tools.md#mask). Hier kun je ook de schilderkanalen vervagen.
