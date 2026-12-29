# ![](/icons/open.webp) Bestanden {#files}

In het menu Bestanden sla je Nomad-projecten op en open je ze, importeer en exporteer je 3d-modellen, exporteer je gerenderde afbeeldingen en koppel je Nomad aan andere apps. Het heeft vier tabbladen: `Bestanden`, `Render`, `Draaitafel` en `Koppeling`.

![](/images/file_menu.webp)

## Huidig project {#project}
![](/images/file_project.webp)

De miniatuur bovenaan toont het huidige project, met daarnaast de bestandsgrootte, de automatische opslag en de opgeslagen geschiedenis. Tik op de miniatuur om een kleine browser met je projecten te openen, en tik dan op een project voor een menu waarmee je het kunt openen, toevoegen, overschrijven, klonen, hernoemen of verwijderen.

Heeft het project wijzigingen die nog niet zijn opgeslagen, dan staat `Niet-opgeslagen wijzigingen!` onder de miniatuur.

### Nieuwe projecten {#scope}
Op desktop en iOS kies je waar je nieuwe projecten worden opgeslagen. Nomad vraagt er ook naar als je voor het eerst opslaat, en je kunt het hier later wijzigen:
* `Nomad` - Projecten worden in de Nomad-map opgeslagen en staan in de lijst van het menu Bestanden.
* `Computer` - (Desktop) Werkt zoals de meeste desktop-apps: `Opslaan` opent de bestandsverkenner, en een project dat je vanaf je computer opent, wordt weer in hetzelfde bestand opgeslagen.
* `Bestanden-app` - (iOS) `Opslaan` vraagt waar een nieuw project moet komen, bijvoorbeeld in iCloud Drive of OneDrive. Een project dat je vanuit de Bestanden-app opent, wordt weer in hetzelfde bestand opgeslagen.

Bij de laatste 2 opties toont een tik op de miniatuur je `Recente bestanden` in plaats van de projectbrowser. Met een knop in de lijst wissel je tussen deze bestanden en de projecten in Nomad.

### ![](/icons/nomad.webp) Preset {#preset}
Een verzameling demo's en onderdelen voor personages. Selecteer er een en selecteer hem nog eens om te kiezen tussen `Openen` en `Toevoegen aan scène`. Vanuit deze browser kun je ook gratis modellen van Poly Haven downloaden.

![](/images/file_preset_preview.webp)

### ![](/icons/history.webp) Geschiedenis... {#history}
Snel naar de geschiedenisopties van het project, zoals `Geschiedenis opslaan`, dat je geschiedenis voor ongedaan maken bewaart wanneer het project wordt opgeslagen. Een groene badge op de knop laat zien dat de geschiedenis met het project wordt opgeslagen. Zie [Geschiedenis](history.md#save-history) voor meer details.

### ![](/icons/save.webp) Opslaan {#save}
Slaat het Nomad-project op. Is het project nog nooit opgeslagen, dan word je om een naam gevraagd.

### ![](/icons/save_as.webp) Opslaan als... {#save-as}
Slaat het project onder een nieuwe naam op, als nieuw project.

### ![](/icons/save_as.webp) Overschrijven... {#overwrite}
Opent de projectbrowser om de huidige scène over een ander project heen op te slaan. Zet `Alleen geselecteerde objecten opnemen` aan om alleen de geselecteerde objecten op te slaan in plaats van de hele scène. De browser heeft ook een knop `Opslaan als...` om in plaats daarvan als nieuw project op te slaan.

### ![](/icons/pencil.webp) Hernoem {#rename}
Toont een tekstvak om het huidige project een andere naam te geven.

### ![](/icons/open.webp) Openen... {#open}
Opent de projectbrowser om een project te openen.

### ![](/icons/add_file.webp) Toevoegen aan scène... {#add}
Opent de projectbrowser; als je een project selecteert, wordt de inhoud ervan samengevoegd met de huidige scène.

### ![](/icons/trash.webp) Verwijderen... {#delete}
Opent de projectbrowser; de projecten die je selecteert, worden van het bestandssysteem verwijderd.

### ![](/icons/new_file.webp) Nieuw {#new}
Begint een nieuw project. Zijn er niet-opgeslagen wijzigingen, dan word je om bevestiging gevraagd. In die bevestiging vind je ook:

* `Sjabloon` - Waarmee de nieuwe scène begint. Tik op de miniatuur om `Nomad`, de standaardscène, of een van je eigen sjablonen te kiezen. Tik nog eens op een eigen sjabloon om het te hernoemen of te verwijderen.
* `Opslaan als sjabloon` - Maakt van de huidige scène een sjabloon. Nieuwe scènes beginnen met een kopie ervan: objecten, lichten, camera, achtergrond en nabewerking.
* `Geschiedenis opslaan` - Of het nieuwe project zijn ongedaan-maakgeschiedenis bewaart als je het opslaat.

::: tip
Begin je altijd met het toevoegen van dezelfde basismesh, lichten of achtergrond, richt dan één keer een scène in en sla die op als sjabloon.
:::

### ![](/icons/autosave.webp) Automatisch opslaan... {#auto-save}
Menu met de opties voor automatisch opslaan. Zet `Automatisch opslaan` aan om je project op vaste tijden in een apart bestand op te slaan. De badge op de knop laat zien of het aan staat.

Nomad slaat niet op de achtergrond op, omdat 3d-bestanden behoorlijk groot kunnen zijn en dat flinke vertraging kan geven terwijl je aan het sculpten bent.

Daarnaast wordt de scène meestal eerst gecomprimeerd voordat hij wordt opgeslagen, om geheugenproblemen te voorkomen.
Ook dat comprimeren en decomprimeren maakt het opslaan trager.

### Opslaginterval {#timer-pop-up}
Hoeveel minuten Nomad wacht tussen twee automatische opslagen.

### Aftellen tonen {#popup-timeout}
Toont een aftelling vóór elke automatische opslag, zodat je die kunt annuleren als je ergens middenin zit. Staat dit uit, dan slaat Nomad op zodra je stopt met sculpten.

### ![](/icons/trash.webp) Automatisch opslaan verwijderen {#discard-autosave}
Bestaat er een automatisch opgeslagen bestand voor een project, dan wordt dat automatisch geladen in plaats van het oorspronkelijke project. Heb je dat niet nodig, dan verwijdert deze knop de automatische opslag. Bij het laden krijg je dan de laatste handmatige opslag van het project.

### ![](/icons/open.webp) Verouderde opslag openen {#open-outdated-save}
Heeft een project zowel een automatische als een handmatige opslag, dan opent deze knop de oudste van de twee (`Verouderde automatische opslag openen` of `Verouderde handmatige opslag openen`), met de datum erbij. Handig als de laatste opslag niet de versie is die je wilde.

### ![](/icons/storage.webp) Recent verwijderd... {#recently-deleted}
Nomad bewaart de gegevens van projecten die uit de projectenmap zijn verdwenen, en van bestanden die door een import zijn vervangen, 30 dagen voordat ze definitief worden verwijderd. Bestanden waarvan de import is mislukt, blijven staan tot je ze zelf verwijdert. Deze lijst toont ze met hun grootte en datum.

Tik op een bestand om het opnieuw te importeren, of om het voorbeeld te laden als het er geen heeft. `Alle voorbeelden laden` doet dat voor de hele lijst. Op desktop toont `Verken` het bestand in je bestandsbeheerder. Je kunt de bestanden een voor een verwijderen of allemaal tegelijk met `Alles verwijderen`.

## Importeren {#import}

### ![](/icons/add_file.webp) Importeren {#import-button}
Om 3d-bestanden te importeren die geen Nomad-project zijn.

Als je een extern scènebestand in Nomad importeert, kun je het *toevoegen* of er een *nieuw* project mee beginnen.

Bij toevoegen komen de objecten gewoon in de huidige scène erbij.
Kies je `Nieuw`, dan wordt er een nieuw Nomad-project gemaakt met de nieuwe objecten erin.

Het importvenster toont elk bestand dat je hebt gekozen, met zijn eigen importopties. Ook afbeeldingen kun je zo importeren: kies voor elke afbeelding of het een `HDRI`, een `MatCap`, een `Referentiebeeld`, een `Alpha`, `Texturen` of een `VDM` wordt.

Nomad kan deze formaten importeren:
- Nomad (.nom)
- glTF (.glb, .gltf)
- OBJ (.obj)
- STL (.stl)
- 3MF (.3mf)
- PLY (.ply)
- FBX (.fbx)
- ZBrush (.ztl, .zpr, .zbp)
- USD (.usd, .usdz, .usda, .usdc), op platforms die het ondersteunen
- SVG (.svg), als [Vorm](scene.md#shape)

ZBrush-materialen (.zmt) worden geïmporteerd als `MatCap`, en de alpha's en VDM's van ZBrush-penselen (.zbp) kunnen naar je penseelbibliotheken. De helpknop naast de titel `Importeren` toont alle formaten.

### ![](/icons/cog.webp) Instellingen {#advanced}
De knop `Instellingen...` naast de projectminiatuur toont de belangrijkste importopties. Deze instellingen worden niet bewaard, en het importvenster toont de opties die gelden voor de bestanden die je importeert.

### Alle formaten {#project-gltf-obj-stl-fbx}
#### ![](/icons/nomad.webp) Behoud topologie {#keep-topology}
Standaard probeert Nomad bij het laden probleemgeometrie te herstellen. Zet je dit aan, dan ordent Nomad vertices en vlakken niet opnieuw, voegt het geen duplicaten samen en verwijdert het geen ongebruikte vertices.

::: warning
Met `Behoud topologie` worden bij bewerkingen zoals Booleaans, Samenvoegen, Decimeren of Manifold dubbele vertices mogelijk niet samengevoegd.
:::

#### ![](/icons/image.webp) Sla texturen over {#skip-textures}
Laadt de texturen die in het bestand zijn ingesloten niet, bij formaten die dat ondersteunen, zoals glTF.

### Nomad / glTF {#project-gltf}
#### ![](/icons/sliders.webp) UI-instellingen laden {#keep-gui-settings}
Laadt bij het openen of importeren van een projectbestand alle interface-instellingen die erin zijn opgeslagen.

### OBJ {#obj}
#### ![](/icons/group_gray.webp) Splits OBJ per groepen {#split-obj-by-groups}
Splitst OBJ-groepen op in aparte objecten.

#### ![](/icons/vertex.webp) Dubbele posities samenvoegen {#merge-duplicate-positions}
Voegt vertices samen die op dezelfde positie liggen.

#### ![](/icons/uv.webp) Voeg dubbele UV's samen {#merge-duplicate-uvs}
Voegt textuurcoördinaten samen die dezelfde UV delen.

#### ![](/icons/paint.webp) Kleurruimte {#color-space}
Bepaalt hoe de kleuren uit het bestand worden gelezen: `Auto`, `Lineair` of `sRGB`. Kloppen de kleuren niet, probeer dan een andere optie.

#### ![](/icons/image.webp) Formaat {#normal-format}
Het formaat van de normal maps in de texturen: `Auto`, `OpenGL (+Y)` of `DirectX (-Y)`. Lijken de details van de normal map omgekeerd, probeer dan de andere.

### PLY / STL {#ply}
#### ![](/icons/paint.webp) Kleurruimte {#color-space-ply}
Bepaalt hoe de kleuren uit het bestand worden gelezen: `Auto`, `Lineair` of `sRGB`.


### FBX {#fbx}
#### ![](/icons/uv.webp) Voeg dubbele UV's samen {#merge-duplicate-uvs-fbx}
Voegt textuurcoördinaten samen die dezelfde UV delen.

#### ![](/icons/paint.webp) Kleurruimte {#color-space-fbx}
Bepaalt hoe de kleuren uit het bestand worden gelezen: `Auto`, `Lineair` of `sRGB`.

#### ![](/icons/image.webp) Formaat {#normal-format-fbx}
Het formaat van de normal maps in de texturen: `Auto`, `OpenGL (+Y)` of `DirectX (-Y)`.

### ZBrush {#zbrush}
#### Dynamische onderverdeling {#zbrush-dynamic-subdivision}
Zet de Dynamic Subdivision van ZBrush om in niveaus van [multiresolutie](topology.md#multiresolution). Zet het uit om alleen de lowpolymeshes te importeren en geheugen te besparen.

### USD {#usd}
#### ![](/icons/paint.webp) Kleurruimte {#color-space-usd}
Bepaalt hoe de kleuren uit het bestand worden gelezen: `Auto`, `Lineair` of `sRGB`.

#### ![](/icons/image.webp) Formaat {#normal-format-usd}
Het formaat van de normal maps in de texturen: `Auto`, `OpenGL (+Y)` of `DirectX (-Y)`.



## Exporteren {#export}
Slaat op in een 3d-geometrieformaat dat je in andere software kunt gebruiken.

![](/images/file_export.webp)

Elk bestandsformaat ondersteunt andere functies, dus welke opties beschikbaar zijn, hangt af van het gekozen bestandstype.

<!-- https://www.tablesgenerator.com/markdown_tables# -->
<!-- http://markdowntable.com/ -->
|                                 | NOM    | GLTF/GLB             | OBJ  | USD | PLY  | STL   | FBX                    |
| :-----------------------------: | :----: | :------------------: | :--: | :--: | :--: | :---: | :--------------------: |
| [Vertexkleuren](#vertex-colors) | ✅     | ✅                   | ✅   | ✅ | ✅    | ✅    | ✅                     |
| [Vertex-PBR](#pbr-paint)        | ✅     | Nomad ✅<br>Overige ⚠️ | ❌   | ✅ | ✅    | ❌    | ❌                     |
| Quads                           | ✅     | Nomad ✅<br>Overige ⚠️ | ✅   | ✅ | ✅    | ❌    | ✅                     |
| [Lagen](#layers)                | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Objecten                        | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Vlakkengroep                    | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Hiërarchie                      | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Lichten                         | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Texturen                        | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Primitieven, nabewerking, enz.  | ✅     | Nomad ✅<br>Overige ❌ | ❌   | ❌ | ❌    | ❌    | ❌                     |


### ![](/icons/export.webp) Exportknop {#export-button}
Tik hierop om de geometrie met de gekozen instellingen te exporteren. De knop toont het gekozen formaat en een schatting van de bestandsgrootte. Op Android stuurt een knop `Delen` ernaast het bestand direct naar een andere app.

### Bestandsformaat {#file-format}
Kies het exportformaat: `NOMAD`, `glTF`, `OBJ`, `FBX`, `PLY`, `STL`, `3MF` of `USD`. NOMAD is het eigen formaat van Nomad; het laadt niet in andere software en is dus vooral bedoeld om weer in Nomad te importeren.

### Inclusief {#allvisibleselected}
Kies welke objecten worden geëxporteerd: `Alles`, `Zichtbaar` of `Geselecteerd`. Het getal naast elke optie laat zien hoeveel objecten er worden geëxporteerd.

### Eén bestand per object {#one-file-per-object}
Exporteert elk object naar een eigen bestand. Het getal laat zien hoeveel bestanden er worden geschreven.

### Type {#type}
Schrijft de export meerdere bestanden weg (één bestand per object, of OBJ met texturen), dan sla je ze op in een `Map` of een `Zip`. Sommige apps (Google Drive, One Drive, enz.) kunnen geen mappen importeren; gebruik dan Zip.

### Geschiedenis insluiten {#embed-history}
Alleen NOMAD. Neemt de ongedaan-maakgeschiedenis op in het bestand; die wordt hersteld als je het bestand in Nomad opent. Het bestand wordt er groter van, en de hele scène moet als één bestand worden geëxporteerd.

### Bronnen insluiten {#embed-assets}
Alleen NOMAD. Neemt je eigen matcaps, omgevingen en lettertypen op in het bestand. Ingebouwde bronnen worden niet ingesloten.

### Vertexkleuren {#vertex-colors}
Exporteert vertexkleuren als het bestandsformaat dat ondersteunt. Sommige 3d-software kan ze lezen, maar niet alle.

Voor OBJ kun je kiezen:
* `Geen` - Geen kleuren.
* `RGB` - De kleuren worden na de vertices toegevoegd.
* `MRGB (ZBrush)` - Een andere manier om kleur te coderen, die ook maskergegevens ondersteunt.

### Kleurruimte {#color-space-export}
Alleen OBJ, met `RGB`-vertexkleuren. Schrijft de kleuren als `Lineair` of `sRGB`.

### PBR verf {#pbr-paint}
Exporteert het schilderwerk voor ruwheid, metaalheid en masker. Andere software negeert deze gegevens mogelijk.
PBR-vertexkleuren worden geëxporteerd als secundaire vertexkleurattributen.
De kanalen zijn als volgt samengevoegd:

|           | Kanaal   |
| :-------: | :------: |
| Ruwheid   | R        |
| Metaalheid | G       |
| Masker    | B        |


### Lagen {#layers}
Lagen worden ondersteund via glTF-morph targets. Dat is officieel onderdeel van glTF, dus het zou ook in andere software moeten werken.
Nomad exporteert ook kleur, ruwheid en metaalheid per laag, maar andere software negeert dat.

### Laag schilderen {#layer-painting}
Exporteert het schilderwerk van lagen; andere software negeert dit meestal.

### Vlakkengroep {#face-group}
Exporteert vlakkengroepen; dat kan soms problemen geven in andere software.

### Objecten Schrijven {#write-objects}
Alleen OBJ. Houdt objecten gescheiden. Zet het uit om alles als één object te exporteren, bijvoorbeeld om de functie 'Mesh ID / Polygroup' van Substance Painter te gebruiken.

### Normalen {#normals}
Exporteert de normaalinformatie. Let op: Nomad berekent bij het importeren van andere bestandsformaten altijd zijn eigen normalen.

### Tangenten {#tangents}
Exporteert de tangentinformatie, die wordt gebruikt als het model normal maps heeft.

### Texturen {#textures}
Zijn er texturen aan het materiaal toegevoegd, dan worden ze geëxporteerd. Let op: dit bakt geen texturen; dat doe je met de bakopties onder topologie.

### Formaat {#fbx-format}
Alleen FBX. `Binair` is kleiner maar werkt misschien niet in elke applicatie, `ASCII` is een tekstbestand.

### Gecomprimeerd {#compressed}
Alleen FBX. Maakt het bestand kleiner, maar exporteren en importeren worden trager.

### 3MF {#3mf}
3MF is het formaat om te kiezen voor 3d-printen. Anders dan bij STL lezen slicers de echte grootte en de kleuren van je model. Lagen gaan verloren.

* `Eenheid` - De echte grootte van één Nomad-eenheid: millimeters, centimeters, meters of inches. Slicers gebruiken die om het model te schalen.
* `Kleuren` - Wat er met de vertexkleuren gebeurt:
    * `Geen` - Geen kleuren.
    * `Vertex` - Behoudt het schilderwerk zoals het is. Bambu Studio leest het en kiest zelf de filamenten.
    * `Filamenten` - Brengt het schilderwerk terug tot een paar effen kleuren, voor OrcaSlicer, PrusaSlicer en Bambu Studio. `Aantal` bepaalt hoeveel kleuren er maximaal overblijven, en de meest gebruikte kleur wordt filament 1.
* `Alles samenvoegen` - Alles wordt één object. De slicer houdt de onderdelen dan op hun plek, in plaats van elk onderdeel apart op het printbed te zetten.

::: tip
Schilder met `Filamenten` in effen kleuren met harde randen: zachte randen en overgangen tussen 2 kleuren krijgen geen eigen kleur.
:::

### Preset {#usd-preset}
Alleen USD. Kies de app waarvoor je exporteert: `OpenUSD`, `Apple`, `Procreate` of `Zbrush`. Sommige opties zijn alleen bij bepaalde presets beschikbaar.

### Instantie {#instance}
Alleen USD. Exporteert geïnstantieerde objecten als instanties, in plaats van hun geometrie te dupliceren.

### Scheeftrekken toestaan {#allow-skew}
Alleen USD. Staat scheeftrekken toe in de transformatiematrices. Staat dit uit, dan splitst Nomad scheefgetrokken transformaties op in aparte schaal- en rotatietransformaties.

### Repeater {#repeater}
Alleen USD. Exporteert de kopieën die repeaters maken als instanties.

### Kopieën samenvoegen {#join-copies}
Elk object en zijn repeaterkopieën worden samen één object.

::: tip Tip: ruwheid en metaalheid in Blender importeren

Blender kan glTF/glb importeren, maar begrijpt de vertexattributen voor metaalheid en ruwheid niet vanzelf. Om ze te gebruiken maak je in de materiaaleditor een Vertex Color-node aan en zet je de eigenschap ervan op het volgende kleurattribuut (meestal Col.001). Verbind die met een 'Separate XYZ'-node, stuur X naar Roughness en Y naar Metallic.

Deze video laat zien hoe dat gaat:

![](/videos/blender_pbr.mp4)

::: 

::: tip Tip: ondersteuning van USD-functies

USD is een complex formaat: de specificatie ondersteunt veel functies, maar niet alle 3d-software ondersteunt ze allemaal. OSX/iOS ondersteunen bijvoorbeeld geen vertexkleuren. De presetmodi in de USD-exporter doen een zo goed mogelijke gok naar compatibiliteit met OpenUSD, Apple, Procreate en Zbrush.

::: 

## ![](/icons/screen.webp) Render {#render}

Exporteert een afbeelding die alle instellingen van het project combineert (lichten, materialen, nabewerking enz.).

![](/images/file_render.webp)
### ![](/icons/preview.webp) Voorbeeld {#preview}

De knop `Voorbeeld` naast de menutitel maakt de interface doorzichtig, zodat je de kadrering van het eindresultaat beter kunt beoordelen.

### ![](/icons/home.webp) Focus {#focus}
Kadreert de scène of de selectie zodat die in het renderformaat past. Tik nog eens om tussen de twee te wisselen.

### ![](/icons/map.webp) Hoogtekaart {#heightmap}
Rendert de scène als een grijswaarden-hoogtekaart, gezien vanuit de camera, waarbij de dichtstbijzijnde delen het helderst zijn. Zet je dit aan, dan schakelt de verhouding naar het vierkante `1∶1` en wordt de selectie gekadreerd. Met een balkje in de viewport stel je de `Focus` van de overgang bij.

Staat `Hoogtekaart` aan, dan verschijnt naast de exportknop een knop `Opslaan als alfa`, waarmee je de render als nieuwe penseel-alpha opslaat in plaats van een bestand te exporteren.

### ![](/icons/opacity.webp) Transparante achtergrond {#transparent-background}
Geeft de render een alfakanaal, handig om de render in 2d-programma's met andere afbeeldingen te combineren. Let op: gedeeltelijke transparantie wordt niet ondersteund.

### ![](/icons/sliders.webp) Interface tonen {#show-interface}
Neemt de interface van Nomad op in de render.

### Verhouding {#final-size}
De vorm van de afbeelding: de verhouding van je scherm, `1∶1`, `4∶3`, `3∶2`, `16∶9` of aangepast (`x∶x`). De knop ernaast wisselt de breedte en de hoogte om, zodat je van liggend naar staand gaat.

Zolang het menu open is, toont een kader in de viewport wat er wordt gerenderd, als dat niet overeenkomt met het scherm.

### Resolutie {#render-resolution}
De grootte van de lange zijde van de afbeelding, in pixels, tot 8192. De knop naast de schuifregelaar toont gangbare formaten voor de verhouding die je hebt gekozen.

### Breedte / Hoogte {#render-ratio}
Met de aangepaste verhouding stel je de breedte en hoogte van de afbeelding in. Je kunt ook direct in de viewport bijsnijden: sleep aan de hoeken en zijden van het kader om de grootte te wijzigen, en aan de knop in het midden om het te verplaatsen.

### ![](/icons/export.webp) Exporteren → PNG {#export-png}
Tik op deze knop om het renderen te starten; hij toont de grootte van de afbeelding. Als het klaar is, kies je hoe je de afbeelding opslaat of deelt. Bij heel grote formaten wordt eerst om bevestiging gevraagd, en Nomad waarschuwt je als het formaat misschien niet in het resterende geheugen van je apparaat past: sla je project vooraf op, voor het geval je apparaat zonder geheugen komt te zitten.

## ![](/icons/turntable.webp) Draaitafel {#turntable}

Exporteer een animatie waarin de camera om je scène draait, klaar om te delen.

* `Exporteren` - Start de export. De knop toont het formaat en de grootte.
* `Formaat` - `MP4` voor een video, of `GIF` voor een geanimeerde afbeelding. MP4 ziet er veel beter uit; GIF is beperkt tot een klein aantal kleuren.
* `Resolutie` - De grootte van de lange zijde, in pixels. De knop naast de schuifregelaar toont gangbare formaten.
* `Transparante achtergrond` - Alleen GIF. Een pixel is óf doorzichtig óf dekkend, dus de randen kunnen er gekarteld uitzien.
* `Duur` - Hoelang een volledige draai duurt, van 1 tot 4 seconden.
* `Max. frame-sampling` - Veel van de renderingeffecten van hoge kwaliteit in Nomad ontstaan door meerdere beelden te combineren. Deze schuifregelaar bepaalt hoeveel beelden er worden gecombineerd, en het selectievakje zet het aan of uit. Hogere waarden zien er beter uit, maar het exporteren duurt langer.
* `Rotatiecentrum` - Waar de camera omheen draait: `Huidige behouden` behoudt het huidige draaipunt, `(0, 0, 0)` gebruikt het midden van de wereld, `Scène` het midden van de scène.

## ![](/icons/network.webp) Koppeling {#link}

Verbind Nomad met een ander apparaat of een andere app om objecten te verzenden en te ontvangen, of om je bewerkingen live te synchroniseren. Eén apparaat host de sessie, de andere nemen eraan deel.

### GoZ inschakelen {#enable-goz}
Alleen op desktop. Wisselt meshes uit met ZBrush op deze computer. `Verzenden` importeert ze in ZBrush, `Ophalen` importeert vanuit de ZBrush die draait: `Selectie` neemt de actieve subtool, `Scène` neemt alle subtools. Je kunt ook op elk moment in ZBrush op GoZ drukken.

### Modus {#link-mode}
* `Uit` - Geen koppeling.
* `Host` - Dit apparaat host de sessie en wacht tot anderen deelnemen.
* `Deelnemen` - Zoekt naar apparaten in de buurt; tik dan op de naam van de host om deel te nemen.

Om twee keer Nomad te koppelen, kies je `Host` op het ene apparaat en `Deelnemen` op de andere. Om met Blender te koppelen moet Nomad de host zijn: de helpknop naast de titel `Koppeling` laat zien hoe je de extensie Nomad Blender Link installeert.

### Gekoppelde apparaten {#paired-devices}
De sleutelknop toont de apparaten en apps die je hebt geaccepteerd. Verwijder je er een uit de lijst, dan vraagt Nomad bij de volgende verbinding opnieuw om toestemming.

### AI-apps toestaan {#allow-ai-apps}
Alleen op desktop. Laat AI-apps op deze computer Nomad bedienen via MCP, een protocol dat veel AI-assistenten ondersteunen. Je hebt geen account of sleutel nodig, maar Nomad vraagt het je één keer voordat een app de bediening overneemt.

* `MCP` - Kopieert het adres. Voeg het daarna in je AI-app toe als HTTP-MCP-server.
* `Installatieprompt kopiëren` - Kopieert een bericht dat je naar je AI-app kunt sturen, zodat die de verbinding zelf instelt.

### ![](/icons/network.webp) Netwerkpoort {#network-port}
De netwerkpoort die de koppeling gebruikt. Verander hem alleen als een andere app hem al gebruikt.

### Verzenden / Ophalen {#send-get}
Zodra je verbonden bent, kun je je `Selectie` of de hele `Scène` `Verzenden` naar het andere apparaat, of ze ervan `Ophalen`. `Vervangen` verwijdert de huidige scène en haalt dan de scène van het andere apparaat op.

### ![](/icons/link.webp) Live synchronisatie {#live-sync}
Stuurt je bewerkingen tijdens het werken door naar het andere apparaat. `Werkweergave` synchroniseert ook de camera. `Scènebewerkingen` bepaalt welk apparaat de bewerkingen verstuurt: `Auto` geeft de richting aan de laatste activiteit. Kies daarna wat er wordt gesynchroniseerd: `Objecten en geometrie`, `Materialen`, `Lichten`, `Camera’s` en, als de andere kant het ondersteunt, `Shading` en `Nabewerking`.

::: tip
Bestaande objecten moeten eerst één keer worden verzonden met `Verzenden` of opgehaald met `Ophalen`, zodat ze gekoppeld zijn voordat live synchronisatie ze kan bijwerken.
:::
