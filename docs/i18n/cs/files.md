# ![](/icons/open.webp) Soubory {#files}

V nabídce soubory ukládáte a načítáte projekty Nomadu, importujete a exportujete 3d modely, exportujete vykreslené obrázky a propojujete Nomad s jinými aplikacemi. Má čtyři karty: `Soubory`, `Render`, `Otočný stůl` a `Propojení`.

![](/images/file_menu.webp)

## Aktuální projekt {#project}
![](/images/file_project.webp)

Náhled nahoře ukazuje aktuální projekt a vedle něj velikost jeho souboru, automatické uložení a uloženou historii. Klepnutím na náhled otevřete malý prohlížeč vašich projektů. Klepnutím na projekt pak otevřete nabídku, kde ho můžete otevřít, přidat, přepsat, naklonovat, přejmenovat nebo smazat.

Pokud má projekt změny, které ještě nejsou uložené, zobrazí se pod náhledem `Neuložené změny!`.

### Nové projekty {#scope}
Na počítači a na iOS si zvolíte, kam se ukládají vaše nové projekty. Nomad se na to zeptá i při prvním uložení a tady to můžete později změnit:
* `Nomad` - Projekty se ukládají do složky Nomadu a zobrazují se v nabídce Soubory.
* `Počítač` - (Jen na počítači) Funguje jako většina počítačových aplikací: `Uložit` otevře průzkumník souborů a projekt otevřený z počítače se ukládá zpět do stejného souboru.
* `Aplikace Soubory` - (iOS) `Uložit` se zeptá, kam nový projekt umístit, například na iCloud Drive nebo OneDrive. Projekt otevřený z aplikace Soubory se ukládá zpět do stejného souboru.

U posledních 2 možností se po klepnutí na náhled místo prohlížeče projektů zobrazí `Nedávné soubory`. Tlačítkem v seznamu přepínáte mezi těmito soubory a projekty uvnitř Nomadu.

### ![](/icons/nomad.webp) Přednastavení {#preset}
Přístup ke sbírce ukázek a součástí postav. Jednu vyberte a dalším výběrem zvolte, zda ji chcete `Otevřít`, nebo `Přidat do scény`. V tomto prohlížeči si také můžete stáhnout bezplatné modely z Poly Haven.

![](/images/file_preset_preview.webp)

### ![](/icons/history.webp) Historie... {#history}
Rychlý přístup k volbám historie projektu, například `Uložit historii`, které při uložení projektu zachová historii pro vracení změn. Zelený odznak na tlačítku ukazuje, že se historie ukládá spolu s projektem. Podrobnosti najdete v části [Historie](history.md#save-history).

### ![](/icons/save.webp) Uložit {#save}
Uloží projekt Nomadu. Pokud projekt ještě nikdy nebyl uložen, budete vyzváni k zadání názvu.

### ![](/icons/save_as.webp) Uložit jako... {#save-as}
Uloží projekt pod novým názvem jako nový projekt.

### ![](/icons/save_as.webp) Přepsat... {#overwrite}
Otevře prohlížeč projektů, kde můžete aktuální scénou přepsat jiný projekt. Zapněte `Zahrnout pouze vybrané objekty`, pokud chcete uložit jen vybrané objekty místo celé scény. Prohlížeč má také tlačítko `Uložit jako...`, kterým projekt místo toho uložíte jako nový.

### ![](/icons/pencil.webp) Přejmenovat {#rename}
Zobrazí textové pole pro přejmenování aktuálního projektu.

### ![](/icons/open.webp) Otevřít... {#open}
Otevře prohlížeč projektů, kde můžete projekt otevřít.

### ![](/icons/add_file.webp) Přidat do scény... {#add}
Otevře prohlížeč projektů. Obsah vybraného projektu se sloučí s aktuální scénou.

### ![](/icons/trash.webp) Smazat... {#delete}
Otevře prohlížeč projektů. Všechny vybrané projekty se smažou ze systému souborů.

### ![](/icons/new_file.webp) Nový {#new}
Založí nový projekt. Pokud máte neuložené změny, budete požádáni o potvrzení. V potvrzení najdete také:

* `Šablona` - Z čeho nová scéna vychází. Klepnutím na náhled vyberete `Nomad`, tedy výchozí scénu, nebo jednu z vlastních šablon. Dalším klepnutím na vlastní šablonu ji přejmenujete nebo smažete.
* `Uložit jako šablonu` - Udělá z aktuální scény šablonu. Nové scény začínají jako její kopie: objekty, světla, kamera, pozadí a postproces.
* `Uložit historii` - Zda si nový projekt při uložení zachová historii úprav.

::: tip
Pokud vždy začínáte přidáním stejné základní sítě, světel nebo pozadí, připravte si scénu jednou a uložte ji jako šablonu.
:::

### ![](/icons/autosave.webp) Automatické ukládání... {#auto-save}
Nabídka s volbami automatického ukládání. Zapněte `Automatické ukládání`, pokud chcete projekt v pravidelných intervalech ukládat do samostatného souboru. Odznak na tlačítku ukazuje, zda je zapnuté.

Nomad neukládá na pozadí proto, že 3d soubory mohou být dost velké, a ukládání by tak při sochání mohlo způsobovat výrazné zasekávání.

Navíc se scéna před uložením obvykle komprimuje, aby nedošla paměť.
Tato komprese a dekomprese ukládání také zpomaluje.

### Interval ukládání {#timer-pop-up}
Kolik minut Nomad čeká mezi automatickými uloženími.

### Zobrazit odpočet {#popup-timeout}
Před každým automatickým uložením zobrazí odpočet, abyste ho mohli zrušit, pokud jste zrovna uprostřed práce. Když je volba vypnutá, Nomad uloží projekt, jakmile přestanete sochat.

### ![](/icons/trash.webp) Zrušení automatického ukládání {#discard-autosave}
Pokud pro projekt existuje soubor automatického uložení, načte se automaticky místo původního projektu. Pokud o to nestojíte, toto tlačítko automatické uložení smaže. Při načtení souboru se pak načte poslední ruční uložení projektu.

### ![](/icons/open.webp) Otevřít zastaralé uložení {#open-outdated-save}
Když má projekt automatické i ruční uložení, toto tlačítko otevře starší z nich (`Otevřít zastaralé automatické uložení` nebo `Otevřít zastaralé ruční uložení`) a zobrazí jeho datum. Hodí se, když poslední uložení není to, které jste chtěli.

### ![](/icons/storage.webp) Nedávno smazané... {#recently-deleted}
Nomad uchovává data projektů, které opustily složku projektů, a soubory nahrazené importem ještě 30 dní, než je definitivně smaže. Soubory, jejichž import selhal, zůstanou, dokud je nesmažete. Tento seznam je ukazuje s jejich velikostí a datem.

Klepnutím na soubor ho znovu importujete, nebo načtete jeho náhled, pokud žádný nemá. `Načíst všechny náhledy` to udělá pro celý seznam. Na počítači `Prozkoumat` ukáže soubor ve správci souborů. Soubory můžete smazat jednotlivě, nebo tlačítkem `Smazat vše`.

## Importovat {#import}

### ![](/icons/add_file.webp) Importovat {#import-button}
Slouží k importu 3d souborů, které nejsou projekty Nomadu.

Když do Nomadu importujete soubor s externí scénou, můžete ho buď *přidat*, nebo s ním založit *nový* projekt.

Přidání souboru jednoduše vloží objekty do aktuální scény.
Volba `Nový` vytvoří nový projekt Nomadu s novými objekty.

Okno importu vypíše všechny vybrané soubory, každý s vlastními volbami importu. Takto lze importovat i obrázky: u každého zvolíte, zda se z něj stane `HDRI`, `MatCap`, `Referenční obrázek`, `Alfa`, `Textury` nebo `VDM`.

Nomad umí importovat tyto formáty:
- Nomad (.nom)
- glTF (.glb, .gltf)
- OBJ (.obj)
- STL (.stl)
- 3MF (.3mf)
- PLY (.ply)
- FBX (.fbx)
- ZBrush (.ztl, .zpr, .zbp)
- USD (.usd, .usdz, .usda, .usdc), na platformách, které ho podporují
- SVG (.svg), jako [Tvar](scene.md#shape)

Materiály ze ZBrush (.zmt) se importují jako `MatCap` a alfy a VDM ze štětců ZBrush (.zbp) můžete přidat do knihoven svých štětců. Všechny formáty vypíše tlačítko nápovědy vedle názvu `Importovat`.

### ![](/icons/cog.webp) Nastavení {#advanced}
Tlačítko `Nastavení...` vedle náhledu projektu zobrazí hlavní volby importu. Tato nastavení se neukládají a okno importu ukazuje volby, které platí pro importované soubory.

### Všechny formáty {#project-gltf-obj-stl-fbx}
#### ![](/icons/nomad.webp) Zachovat topologii {#keep-topology}
Nomad se ve výchozím stavu pokouší při načítání opravit problematickou geometrii. Zapnutím této volby Nomadu zabráníte měnit pořadí vrcholů a ploch, slučovat duplicity a odstraňovat nepoužité vrcholy.

::: warning
Se zapnutým `Zachovat topologii` nemusí operace jako booleovské operace, spojení, decimace nebo Manifold sloučit duplicitní vrcholy.
:::

#### ![](/icons/image.webp) Přeskočit textury {#skip-textures}
Nenačte textury vložené v souboru, u formátů, které je podporují, například glTF.

### Nomad / glTF {#project-gltf}
#### ![](/icons/sliders.webp) Načíst nastavení UI {#keep-gui-settings}
Při otevírání nebo importu souboru projektu načte všechna nastavení rozhraní, která jsou v něm uložená.

### OBJ {#obj}
#### ![](/icons/group_gray.webp) Rozdělit OBJ podle skupin {#split-obj-by-groups}
Rozdělí skupiny OBJ do samostatných objektů.

#### ![](/icons/vertex.webp) Sloučit duplicitní pozice {#merge-duplicate-positions}
Sloučí vrcholy, které mají stejnou polohu.

#### ![](/icons/uv.webp) Sloučit duplicitní UV {#merge-duplicate-uvs}
Sloučí texturové souřadnice, které mají stejné UV.

#### ![](/icons/paint.webp) Barevný prostor {#color-space}
Nastaví, jak se barvy ze souboru interpretují: `Auto`, `Lineární` nebo `sRGB`. Pokud barvy nevypadají správně, zkuste tuto volbu přepnout.

#### ![](/icons/image.webp) Formát {#normal-format}
Formát normálových map v texturách: `Auto`, `OpenGL (+Y)` nebo `DirectX (-Y)`. Pokud detaily normálové mapy vypadají obráceně, zkuste ten druhý.

### PLY / STL {#ply}
#### ![](/icons/paint.webp) Barevný prostor {#color-space-ply}
Nastaví, jak se barvy ze souboru interpretují: `Auto`, `Lineární` nebo `sRGB`.


### FBX {#fbx}
#### ![](/icons/uv.webp) Sloučit duplicitní UV {#merge-duplicate-uvs-fbx}
Sloučí texturové souřadnice, které mají stejné UV.

#### ![](/icons/paint.webp) Barevný prostor {#color-space-fbx}
Nastaví, jak se barvy ze souboru interpretují: `Auto`, `Lineární` nebo `sRGB`.

#### ![](/icons/image.webp) Formát {#normal-format-fbx}
Formát normálových map v texturách: `Auto`, `OpenGL (+Y)` nebo `DirectX (-Y)`.

### ZBrush {#zbrush}
#### Dynamické dělení {#zbrush-dynamic-subdivision}
Převede Dynamic Subdivision ze ZBrush na úrovně [multirezoluce](topology.md#multiresolution). Vypněte ho, pokud chcete importovat jen sítě s nízkým počtem polygonů a ušetřit paměť.

### USD {#usd}
#### ![](/icons/paint.webp) Barevný prostor {#color-space-usd}
Nastaví, jak se barvy ze souboru interpretují: `Auto`, `Lineární` nebo `sRGB`.

#### ![](/icons/image.webp) Formát {#normal-format-usd}
Formát normálových map v texturách: `Auto`, `OpenGL (+Y)` nebo `DirectX (-Y)`.



## Exportovat {#export}
Uloží model do formátu 3d geometrie, který lze použít v jiném softwaru. 

![](/images/file_export.webp)

Různé formáty souborů podporují různé funkce, takže dostupné volby se mění podle zvoleného typu souboru.

<!-- https://www.tablesgenerator.com/markdown_tables# -->
<!-- http://markdowntable.com/ -->
|                                 | NOM    | GLTF/GLB             | OBJ  | USD | PLY  | STL   | FBX                    |
| :-----------------------------: | :----: | :------------------: | :--: | :--: | :--: | :---: | :--------------------: |
| [Barvy vrcholů](#vertex-colors) | ✅     | ✅                   | ✅   | ✅ | ✅    | ✅    | ✅                     |
| [PBR vrcholů](#pbr-paint)       | ✅     | Nomad ✅<br>Jiné ⚠️  | ❌   | ✅ | ✅    | ❌    | ❌                     |
| Quad                            | ✅     | Nomad ✅<br>Jiné ⚠️  | ✅   | ✅ | ✅    | ❌    | ✅                     |
| [Vrstvy](#layers)               | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Objekty                         | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Skupiny ploch                   | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Hierarchie                      | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Světla                          | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Textury                         | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Primitiva, postproces atd.      | ✅     | Nomad ✅<br>Jiné ❌  | ❌   | ❌ | ❌    | ❌    | ❌                     |


### ![](/icons/export.webp) Tlačítko exportu {#export-button}
Klepnutím exportujete geometrii se zvoleným nastavením. Tlačítko ukazuje zvolený formát a odhad velikosti souboru. Na Androidu je vedle něj tlačítko `Sdílet`, které soubor pošle rovnou do jiné aplikace.

### Formát souboru {#file-format}
Zvolte formát exportu: `NOMAD`, `glTF`, `OBJ`, `FBX`, `PLY`, `STL`, `3MF` nebo `USD`. NOMAD je vlastní formát Nomadu, v jiném softwaru se nenačte, takže slouží hlavně k opětovnému importu do Nomadu.

### Zahrnout {#allvisibleselected}
Zvolte, které objekty se exportují: `Vše`, `Viditelné` nebo `Vybrané`. Číslo vedle každé volby ukazuje, kolik objektů se exportuje.

### Jeden soubor na objekt {#one-file-per-object}
Exportuje každý objekt do samostatného souboru. Číslo ukazuje, kolik souborů se zapíše.

### Typ {#type}
Když export zapisuje více souborů (jeden soubor na objekt, nebo OBJ s texturami), zvolte, zda je uložit jako `Složka`, nebo `Zip`. Některé aplikace (Google Drive, One Drive atd.) nepodporují import složek, takže místo toho můžete použít Zip.

### Vložit historii {#embed-history}
Jen pro NOMAD. Vloží do souboru historii vracení změn, která se obnoví při otevření souboru v Nomadu. Zvětšuje velikost souboru a vyžaduje, aby se celá scéna exportovala jako jediný soubor.

### Vložit prostředky {#embed-assets}
Jen pro NOMAD. Vloží do souboru vaše vlastní matcapy, prostředí a písma. Vestavěné prostředky se nevkládají.

### Barvy vrcholů {#vertex-colors}
Exportuje barvy vrcholů, pokud je formát souboru podporuje. Některé 3d programy je umí přečíst, ale ne všechny.

U OBJ můžete zvolit:
* `Žádný` - bez barev.
* `RGB` - barvy se připojí za vrcholy.
* `MRGB (ZBrush)` - alternativní způsob kódování barev, který podporuje i data masky.

### Barevný prostor {#color-space-export}
Jen pro OBJ s barvami vrcholů `RGB`. Zapíše barvy jako `Lineární` nebo `sRGB`.

### PBR barva {#pbr-paint}
Exportuje malování drsnosti, kovovosti a masky. Jiný software může tato data ignorovat.
PBR barvy vrcholů se exportují jako sekundární atributy barev vrcholů.
Kanály jsou zabalené takto:

|           | Kanál    |
| :-------: | :------: |
| Drsnost   | R        |
| Kovovost  | G        |
| Maska     | B        |


### Vrstvy {#layers}
Vrstvy jsou podporované pomocí glTF morph targetů. glTF je oficiálně podporuje, takže by měly fungovat i v jiném softwaru.
Nomad exportuje také barvy, drsnost a kovovost jednotlivých vrstev, ale jiný software je ignoruje.

### Malování vrstev {#layer-painting}
Exportuje malování ve vrstvách, které jiný software obvykle ignoruje.

### Skupina ploch {#face-group}
Exportuje skupiny ploch. Jejich export může někdy jinému softwaru působit potíže.

### Zapsat objekty {#write-objects}
Jen pro OBJ. Ponechá objekty oddělené. Vypněte, pokud chcete vše exportovat jako jediný objekt, například abyste mohli v Substance Painteru použít funkci „Mesh ID / Polygroup“.

### Normály {#normals}
Exportuje informace o normálách. Nomad si při importu jiných formátů vždy vypočítá vlastní normály.

### Tečny {#tangents}
Exportuje informace o tečnách, které se používají, pokud má model normálové mapy. 

### Textury {#textures}
Pokud jsou k materiálu přidané textury, exportují se. Tím se ale textury nezapékají, to se dělá pomocí voleb pečení v nabídce topologie.

### Formát {#fbx-format}
Jen pro FBX. `Binární` je menší, ale nemusí fungovat v každé aplikaci, `ASCII` je textový soubor.

### Komprimováno {#compressed}
Jen pro FBX. Zmenší velikost souboru za cenu pomalejšího exportu a importu.

### 3MF {#3mf}
3MF je ten správný formát pro 3d tisk. Na rozdíl od STL z něj slicery přečtou skutečnou velikost i barvy modelu. Vrstvy se ztratí.

* `Jednotka` - Skutečná velikost jedné jednotky Nomadu: milimetry, centimetry, metry nebo palce. Slicery podle ní určí velikost modelu.
* `Barvy` - Co udělat s barvami vrcholů:
    * `Žádné` - Bez barev.
    * `Vrcholy` - Zachová malbu tak, jak je. Bambu Studio ji přečte a filamenty vybere samo.
    * `Filamenty` - Zredukuje malbu na několik plných barev, pro OrcaSlicer, PrusaSlicer a Bambu Studio. `Počet` určuje, kolik barev nejvýše zůstane, a nejpoužívanější barva se stane filamentem 1.
* `Sloučit vše` - Ze všeho se stane jediný objekt. Slicer pak nechá části na místě, místo aby každou zvlášť položil na podložku.

::: tip
S volbou `Filamenty` malujte plnými barvami s tvrdými okraji: měkké okraje a přechody mezi 2 barvami nedostanou vlastní barvu.
:::

### Přednastavení {#usd-preset}
Jen pro USD. Zvolte aplikaci, pro kterou exportujete: `OpenUSD`, `Apple`, `Procreate` nebo `Zbrush`. Některé volby jsou dostupné jen u některých přednastavení.

### Instance {#instance}
Jen pro USD. Exportuje instancované objekty jako instance, místo aby duplikoval jejich geometrii.

### Povolit zkosení {#allow-skew}
Jen pro USD. Povolí zkosení v maticových transformacích. Když je volba vypnutá, Nomad rozdělí zkosené transformace na samostatné transformace měřítka a rotace.

### Opakovač {#repeater}
Jen pro USD. Exportuje kopie vytvořené opakovači jako instance.

### Sloučit kopie {#join-copies}
Každý objekt se svými kopiemi z opakovače se stane jediným objektem.

::: tip Tip: import drsnosti a kovovosti do Blenderu

Blender umí importovat glTF/glb, ale atributy vrcholů pro kovovost a drsnost automaticky nerozpozná. Chcete-li je použít, vytvořte v editoru materiálu uzel Vertex Color a nastavte jeho vlastnost na další barevný atribut (obvykle Col.001). Připojte uzel „Separate XYZ“, X pošlete do roughness a Y do Metallic.

Toto video ukazuje celý postup:

![](/videos/blender_pbr.mp4)

::: 

::: tip Tip: podpora funkcí USD

USD je složitý formát a jeho specifikace podporuje spoustu funkcí, ne každý 3d software je ale podporuje všechny. Například OSX/iOS nepodporují barvy vrcholů. Režimy přednastavení v exportu USD se snaží co nejlépe odhadnout kompatibilitu s OpenUSD, Apple, Procreate a Zbrush.

::: 

## ![](/icons/screen.webp) Render {#render}

Exportuje obrázek, který kombinuje všechna nastavení projektu (světla, materiály, postproces atd.). 

![](/images/file_render.webp)
### ![](/icons/preview.webp) Náhled {#preview}

Tlačítko `Náhled` vedle názvu nabídky zprůhlední rozhraní, abyste lépe viděli kompozici výsledného obrázku.

### ![](/icons/home.webp) Ostření {#focus}
Zarámuje scénu nebo výběr tak, aby se vešly do velikosti renderu. Dalším klepnutím přepnete mezi oběma možnostmi.

### ![](/icons/map.webp) Výšková mapa {#heightmap}
Vykreslí scénu jako výškovou mapu ve stupních šedi z pohledu kamery, kde jsou nejbližší části nejsvětlejší. Zapnutím se přepne na čtvercový poměr stran `1∶1` a zarámuje se výběr. Malý posuvník v zobrazení umožňuje upravit `Ostření` přechodu.

Když je `Výšková mapa` zapnutá, objeví se vedle tlačítka exportu tlačítko `Uložit jako alfu`, které render uloží jako novou alfu štětce místo exportu souboru.

### ![](/icons/opacity.webp) Průhledné pozadí {#transparent-background}
Přidá renderu alfa kanál, což se hodí pro kombinování renderu s jinými obrázky ve 2d programech. Částečná průhlednost není podporována.

### ![](/icons/sliders.webp) Zobrazit rozhraní {#show-interface}
Zahrne do renderu rozhraní Nomadu.

### Poměr stran {#final-size}
Tvar obrázku: poměr stran vaší obrazovky, `1∶1`, `4∶3`, `3∶2`, `16∶9` nebo vlastní (`x∶x`). Tlačítko vedle nich prohodí šířku a výšku, takže přejdete z orientace na šířku na orientaci na výšku.

Dokud je nabídka otevřená, ukazuje rámeček v zobrazení, co se vykreslí, pokud to neodpovídá obrazovce.

### Rozlišení {#render-resolution}
Velikost delší strany obrázku v pixelech, až 8192. Tlačítko vedle posuvníku nabídne běžné velikosti pro zvolený poměr stran.

### Šířka / Výška {#render-ratio}
S vlastním poměrem stran nastavíte šířku a výšku obrázku. Oříznout ho můžete i přímo v zobrazení: tažením za rohy a strany rámečku změníte jeho velikost, tažením za úchyt uprostřed ho posunete.

### ![](/icons/export.webp) Exportovat → PNG {#export-png}
Klepnutím na toto tlačítko, které ukazuje velikost obrázku, spustíte vykreslování. Po dokončení zvolíte, jak obrázek uložit nebo sdílet. U velmi velkých rozměrů se nejprve zobrazí potvrzení a Nomad vás upozorní, když se obrázek nemusí vejít do zbývající paměti zařízení: projekt si předtím uložte, pro případ, že zařízení dojde paměť.

## ![](/icons/turntable.webp) Otočný stůl {#turntable}

Exportuje animaci kamery, která se otáčí kolem vaší scény, připravenou ke sdílení.

* `Exportovat` - Spustí export. Tlačítko ukazuje formát a velikost.
* `Formát` - `MP4` pro video, nebo `GIF` pro animovaný obrázek. MP4 vypadá mnohem lépe, GIF je omezený na málo barev.
* `Rozlišení` - Velikost delší strany v pixelech. Tlačítko vedle posuvníku nabídne běžné velikosti.
* `Průhledné pozadí` - Jen pro GIF. Pixel je buď průhledný, nebo neprůhledný, takže okraje mohou vypadat zubatě.
* `Doba trvání` - Jak dlouho trvá celá otáčka, od 1 do 4 sekund.
* `Maximální vzorkování rámců` - Mnoho vysoce kvalitních efektů vykreslování Nomadu vzniká skládáním několika snímků dohromady. Tento posuvník nastaví, kolik snímků se složí, a jeho zaškrtávací pole ho zapíná nebo vypíná. Vyšší hodnoty vypadají lépe, ale export trvá déle.
* `Střed otáčení` - Kolem čeho se kamera otáčí: `Zachovat aktuální` ponechá aktuální otočný bod, `(0, 0, 0)` použije střed světa, `Scéna` střed scény.

## ![](/icons/network.webp) Propojení {#link}

Propojí Nomad s jiným zařízením nebo aplikací, abyste mohli posílat a přijímat objekty, nebo živě synchronizovat své úpravy. Jedno zařízení relaci hostí, ostatní se k ní připojí.

### Povolit GoZ {#enable-goz}
Jen na počítači. Výměna sítí se ZBrush na tomto počítači. `Odeslat` je importuje do ZBrush, `Načíst` importuje ze spuštěného ZBrush: `Výběr` vezme aktivní subtool, `Scéna` vezme všechny subtooly. GoZ můžete v ZBrush také kdykoli stisknout.

### Režim {#link-mode}
* `Vypnuto` - žádné propojení.
* `Hostitel` - toto zařízení hostí relaci a čeká, až se připojí ostatní.
* `Připojit se` - vyhledá zařízení v okolí; pak se klepnutím na jméno hostitele připojíte.

Chcete-li propojit dva Nomady, zvolte na jednom zařízení `Hostitel` a na ostatních `Připojit se`. Při propojení s Blenderem má být hostitelem Nomad: tlačítko nápovědy vedle názvu `Propojení` ukazuje, jak nainstalovat rozšíření Nomad Blender Link.

### Spárovaná zařízení {#paired-devices}
Tlačítko s klíčem vypíše zařízení a aplikace, které jste povolili. Když některé ze seznamu odeberete, Nomad se při jeho dalším připojení znovu zeptá.

### Povolit aplikace AI {#allow-ai-apps}
Jen na počítači. Umožní aplikacím AI na tomto počítači ovládat Nomad přes MCP, protokol, který podporuje mnoho asistentů AI. Není potřeba žádné přihlášení ani klíč, ale než aplikace převezme ovládání, Nomad se vás jednou zeptá.

* `MCP` - Zkopírujte adresu a přidejte ji do své aplikace AI jako HTTP server MCP.
* `Kopírovat pokyny k nastavení` - Zkopíruje zprávu, kterou můžete poslat své aplikaci AI, aby si připojení nastavila sama.

### ![](/icons/network.webp) Síťový port {#network-port}
Síťový port, který propojení používá. Měňte ho jen tehdy, když ho už používá jiná aplikace.

### Odeslat / Načíst {#send-get}
Po připojení můžete svůj výběr (`Výběr`) nebo celou scénu (`Scéna`) `Odeslat` do druhého zařízení, nebo je z něj `Načíst`. `Nahradit` smaže aktuální scénu a pak načte scénu druhého zařízení.

### ![](/icons/link.webp) Živá synchronizace {#live-sync}
Průběžně posílá vaše úpravy do druhého zařízení. `Pracovní pohled` synchronizuje i kameru. `Úpravy scény` určuje, které zařízení úpravy posílá: `Auto` dá směr podle poslední aktivity. Pak zvolte, co se synchronizuje: `Objekty a geometrie`, `Materiály`, `Světla`, `Kamery` a pokud to druhá strana podporuje, také `Stínování` a `PostProcess`.

::: tip
Existující objekty je nejprve potřeba jednou `Odeslat` nebo `Načíst`, aby se propojily a živá synchronizace je mohla aktualizovat.
:::
