# ![](/icons/open.webp) Dateien {#files}

Im Menü Dateien speichern und laden Sie Nomad-Projekte, importieren und exportieren 3d-Modelle, exportieren gerenderte Bilder und verbinden Nomad mit anderen Apps. Es hat vier Tabs: `Dateien`, `Rendern`, `Drehscheibe` und `Verbindung`.

![](/images/file_menu.webp)

## Aktuelles Projekt {#project}
![](/images/file_project.webp)

Das Vorschaubild oben zeigt das aktuelle Projekt, daneben die Dateigröße, das automatische Speichern und den gespeicherten Verlauf. Tippen Sie auf das Vorschaubild, um einen kleinen Browser mit Ihren Projekten zu öffnen. Tippen Sie dann auf ein Projekt, um es über ein Menü zu öffnen, hinzuzufügen, zu überschreiben, zu duplizieren, umzubenennen oder zu löschen.

Hat das Projekt noch nicht gespeicherte Änderungen, steht unter dem Vorschaubild `Nicht gespeicherte Änderungen!`.

### Neue Projekte {#scope}
Auf dem Desktop und unter iOS wählen Sie, wo Ihre neuen Projekte gespeichert werden. Nomad fragt Sie auch beim ersten Speichern danach, und Sie können es später hier ändern:
* `Nomad` - Projekte werden im Nomad-Ordner gespeichert und im Menü Dateien aufgelistet.
* `Computer` - (Desktop) Funktioniert wie die meisten Desktop-Apps: `Speichern` öffnet den Datei-Explorer, und ein von Ihrem Computer geöffnetes Projekt wird wieder in derselben Datei gespeichert.
* `Dateien-App` - (iOS) `Speichern` fragt, wo ein neues Projekt abgelegt werden soll, zum Beispiel in iCloud Drive oder OneDrive. Ein aus der Dateien-App geöffnetes Projekt wird wieder in derselben Datei gespeichert.

Bei den letzten 2 Optionen zeigt ein Tippen auf das Vorschaubild `Zuletzt verwendete Dateien` statt des Projektbrowsers. Ein Button in der Liste wechselt zwischen diesen Dateien und den Projekten in Nomad.

### ![](/icons/nomad.webp) Preset {#preset}
Zugriff auf eine Sammlung von Demos und Charakterbausteinen. Wählen Sie eines aus und tippen Sie erneut darauf, um es zu öffnen (`Öffnen`) oder der Szene hinzuzufügen (`Hinzufügen`). In diesem Browser können Sie auch kostenlose Modelle von Poly Haven herunterladen.

![](/images/file_preset_preview.webp)

### ![](/icons/history.webp) Verlauf... {#history}
Schneller Zugriff auf die Verlaufsoptionen des Projekts, etwa `Verlauf speichern`, womit Ihr Rückgängig-Verlauf beim Speichern des Projekts erhalten bleibt. Ein grünes Abzeichen auf dem Button zeigt an, dass der Verlauf mit dem Projekt gespeichert wird. Details finden Sie unter [Verlauf](history.md#save-history).

### ![](/icons/save.webp) Speichern {#save}
Speichert das Nomad-Projekt. Wurde das Projekt noch nie gespeichert, werden Sie nach einem Namen gefragt.

### ![](/icons/save_as.webp) Speichern als... {#save-as}
Speichert das Projekt unter einem neuen Namen als neues Projekt.

### ![](/icons/save_as.webp) Projekt überschreiben... {#overwrite}
Zeigt den Projektbrowser an, um die aktuelle Szene über ein anderes Projekt zu speichern. Aktivieren Sie `Nur Auswahl exportieren`, um statt der ganzen Szene nur die ausgewählten Objekte zu speichern. Der Browser hat außerdem einen Button `Speichern als...`, um stattdessen als neues Projekt zu speichern.

### ![](/icons/pencil.webp) Umbenennen {#rename}
Zeigt ein Textfeld an, um das aktuelle Projekt umzubenennen.

### ![](/icons/open.webp) Öffnen... {#open}
Zeigt den Projektbrowser an, um ein Projekt zu öffnen.

### ![](/icons/add_file.webp) Hinzufügen... {#add}
Zeigt den Projektbrowser an. Wählen Sie ein Projekt aus, wird sein Inhalt mit der aktuellen Szene zusammengeführt.

### ![](/icons/trash.webp) Löschen... {#delete}
Zeigt den Projektbrowser an. Die ausgewählten Projekte werden aus dem Dateisystem gelöscht.

### ![](/icons/new_file.webp) Neu {#new}
Beginnt ein neues Projekt. Gibt es nicht gespeicherte Änderungen, werden Sie um Bestätigung gebeten. Der Bestätigungsdialog enthält außerdem:

* `Vorlage` - Womit die neue Szene beginnt. Tippen Sie auf das Vorschaubild, um `Nomad`, die Standardszene, oder eine Ihrer eigenen Vorlagen zu wählen. Tippen Sie erneut auf eine eigene Vorlage, um sie umzubenennen oder zu löschen.
* `Als Vorlage speichern` - Macht aus der aktuellen Szene eine Vorlage. Neue Szenen beginnen mit einer Kopie davon: Objekte, Lichter, Kamera, Hintergrund und Nachbearbeitung.
* `Verlauf speichern` - Legt fest, ob das neue Projekt beim Speichern seinen Rückgängig-Verlauf behält.

::: tip
Wenn Sie immer damit beginnen, dasselbe Basis-Mesh, dieselben Lichter oder denselben Hintergrund hinzuzufügen, richten Sie eine Szene einmal ein und speichern Sie sie als Vorlage.
:::

### ![](/icons/autosave.webp) Auto-Speichern... {#auto-save}
Menü mit den Optionen zum automatischen Speichern. Aktivieren Sie `Auto-Speichern`, um Ihr Projekt in regelmäßigen Abständen in einer separaten Datei zu sichern. Das Abzeichen auf dem Button zeigt, ob es eingeschaltet ist.

Nomad speichert nicht im Hintergrund, weil 3d-Dateien ziemlich groß sein können und das Speichern beim Sculpten spürbar ruckeln würde.

Außerdem wird die Szene vor dem Speichern in der Regel komprimiert, damit der Speicher nicht knapp wird.
Dieses Komprimieren und Dekomprimieren verlangsamt das Speichern zusätzlich.

### Speicherintervall {#timer-pop-up}
Wie viele Minuten Nomad zwischen zwei automatischen Speicherungen wartet.

### Countdown anzeigen {#popup-timeout}
Zeigt vor jedem automatischen Speichern einen Countdown, damit Sie es abbrechen können, wenn Sie gerade mitten in etwas sind. Ist die Option aus, speichert Nomad, sobald Sie mit dem Sculpten innehalten.

### ![](/icons/trash.webp) AutoSave löschen {#discard-autosave}
Gibt es zu einem Projekt eine automatisch gespeicherte Datei, wird diese statt des Originalprojekts geladen. Wollen Sie das nicht, löscht dieser Button die automatische Sicherung. Beim Laden wird dann der letzte manuell gespeicherte Stand des Projekts geöffnet.

### ![](/icons/open.webp) Veraltete Speicherung öffnen {#open-outdated-save}
Hat ein Projekt sowohl eine automatische als auch eine manuelle Speicherung, öffnet dieser Button die ältere der beiden (`Veralteten Autosave öffnen` oder `Veralteten manuellen Speicherstand öffnen`) und zeigt ihr Datum an. Praktisch, wenn die neueste Speicherung nicht die gewünschte ist.

### ![](/icons/storage.webp) Zuletzt gelöscht... {#recently-deleted}
Nomad bewahrt die Daten von Projekten, die den Projektordner verlassen haben, und Dateien, die durch einen Import ersetzt wurden, 30 Tage lang auf, bevor sie endgültig gelöscht werden. Dateien, deren Import fehlgeschlagen ist, bleiben erhalten, bis Sie sie löschen. Diese Liste zeigt sie mit Größe und Datum an.

Tippen Sie auf eine Datei, um sie erneut zu importieren oder um ihre Vorschau zu laden, falls sie keine hat. `Alle Vorschauen laden` erledigt das für die ganze Liste. Auf dem Desktop zeigt `Durchsuchen` die Datei in Ihrem Dateibrowser an. Sie können die Dateien einzeln oder mit `Alle löschen` entfernen.

## Importieren {#import}

### ![](/icons/add_file.webp) Importieren {#import-button}
Zum Importieren von 3d-Dateien, die keine Nomad-Projekte sind.

Beim Importieren einer externen Szenendatei in Nomad können Sie sie entweder *hinzufügen* oder damit ein *neues* Projekt beginnen.

Beim Hinzufügen werden die Objekte einfach in die aktuelle Szene eingefügt.
Mit `Neu` entsteht ein neues Nomad-Projekt, das die neuen Objekte enthält.

Das Importfenster listet jede ausgewählte Datei mit ihren eigenen Importoptionen auf. Auch Bilder lassen sich so importieren: Legen Sie für jedes fest, ob es zu einem `HDRI`, einem `MatCap`, einer `Referenz`, einem `Alpha`, zu `Texturen` oder zu einem `VDM` wird.

Nomad kann diese Formate importieren:
- Nomad (.nom)
- glTF (.glb, .gltf)
- OBJ (.obj)
- STL (.stl)
- 3MF (.3mf)
- PLY (.ply)
- FBX (.fbx)
- ZBrush (.ztl, .zpr, .zbp)
- USD (.usd, .usdz, .usda, .usdc), auf Plattformen, die es unterstützen
- SVG (.svg), als [Form](scene.md#shape)

ZBrush-Materialien (.zmt) werden als `MatCap` importiert, und die Alphas und VDMs von ZBrush-Pinseln (.zbp) können in Ihre Pinselbibliotheken übernommen werden. Der Hilfe-Button neben dem Titel `Importieren` listet alle Formate auf.

### ![](/icons/cog.webp) Einstellungen {#advanced}
Der Button `Einstellungen...` neben dem Projekt-Vorschaubild zeigt die wichtigsten Importoptionen. Diese Einstellungen werden nicht gespeichert, und das Importfenster zeigt die Optionen, die für die zu importierenden Dateien gelten.

### Alle Formate {#project-gltf-obj-stl-fbx}
#### ![](/icons/nomad.webp) Topologie beibehalten {#keep-topology}
Standardmäßig versucht Nomad beim Laden, problematische Geometrie zu reparieren. Ist diese Option aktiv, sortiert Nomad Vertices und Faces nicht um, führt keine Duplikate zusammen und entfernt keine ungenutzten Vertices.

::: warning
Mit `Topologie beibehalten` führen Operationen wie Boolean, Kombinieren, Dezimieren oder Manifold doppelte Vertices möglicherweise nicht zusammen.
:::

#### ![](/icons/image.webp) Texturen überspringen {#skip-textures}
Lädt die in der Datei eingebetteten Texturen nicht, bei Formaten, die das unterstützen, wie glTF.

### Nomad / glTF {#project-gltf}
#### ![](/icons/sliders.webp) GUI-Einstellungen mitladen {#keep-gui-settings}
Lädt beim Öffnen oder Importieren einer Projektdatei alle darin gespeicherten Oberflächeneinstellungen.

### OBJ {#obj}
#### ![](/icons/group_gray.webp) OBJ-Gruppen beibehalten {#split-obj-by-groups}
Teilt OBJ-Gruppen in separate Objekte auf.

#### ![](/icons/vertex.webp) Doppelte Positionen zusammenführen {#merge-duplicate-positions}
Führt Vertices zusammen, die dieselbe Position haben.

#### ![](/icons/uv.webp) Doppelte UVs zusammenführen {#merge-duplicate-uvs}
Führt Texturkoordinaten zusammen, die dieselbe UV haben.

#### ![](/icons/paint.webp) Farbraum {#color-space}
Legt fest, wie die Farben aus der Datei interpretiert werden: `Auto`, `Linear` oder `sRGB`. Wirken die Farben falsch, probieren Sie eine andere Einstellung.

#### ![](/icons/image.webp) Format {#normal-format}
Das Normal-Map-Format der Texturen: `Auto`, `OpenGL (+Y)` oder `DirectX (-Y)`. Wirken die Details der Normal Map invertiert, probieren Sie das andere.

### PLY / STL {#ply}
#### ![](/icons/paint.webp) Farbraum {#color-space-ply}
Legt fest, wie die Farben aus der Datei interpretiert werden: `Auto`, `Linear` oder `sRGB`.


### FBX {#fbx}
#### ![](/icons/uv.webp) Doppelte UVs zusammenführen {#merge-duplicate-uvs-fbx}
Führt Texturkoordinaten zusammen, die dieselbe UV haben.

#### ![](/icons/paint.webp) Farbraum {#color-space-fbx}
Legt fest, wie die Farben aus der Datei interpretiert werden: `Auto`, `Linear` oder `sRGB`.

#### ![](/icons/image.webp) Format {#normal-format-fbx}
Das Normal-Map-Format der Texturen: `Auto`, `OpenGL (+Y)` oder `DirectX (-Y)`.

### ZBrush {#zbrush}
#### Dynamische Unterteilung {#zbrush-dynamic-subdivision}
Wandelt ZBrushs Dynamic Subdivision in [Multiauflösungsstufen](topology.md#multiresolution) um. Deaktivieren Sie die Option, um nur die Low-Poly-Meshes zu importieren und Speicher zu sparen.

### USD {#usd}
#### ![](/icons/paint.webp) Farbraum {#color-space-usd}
Legt fest, wie die Farben aus der Datei interpretiert werden: `Auto`, `Linear` oder `sRGB`.

#### ![](/icons/image.webp) Format {#normal-format-usd}
Das Normal-Map-Format der Texturen: `Auto`, `OpenGL (+Y)` oder `DirectX (-Y)`.



## Exportieren {#export}
Speichert in einem 3d-Geometrieformat, das sich in anderer Software verwenden lässt. 

![](/images/file_export.webp)

Die Dateiformate unterstützen unterschiedliche Funktionen, daher ändern sich die verfügbaren Optionen je nach gewähltem Dateityp.

<!-- https://www.tablesgenerator.com/markdown_tables# -->
<!-- http://markdowntable.com/ -->
|                                 | NOM    | GLTF/GLB             | OBJ  | USD | PLY  | STL   | FBX                    |
| :-----------------------------: | :----: | :------------------: | :--: | :--: | :--: | :---: | :--------------------: |
| [Vertex-Farben](#vertex-colors) | ✅     | ✅                   | ✅   | ✅ | ✅    | ✅    | ✅                     |
| [Vertex-PBR](#pbr-paint)        | ✅     | Nomad ✅<br>Andere ⚠️ | ❌   | ✅ | ✅    | ❌    | ❌                     |
| Quads                           | ✅     | Nomad ✅<br>Andere ⚠️ | ✅   | ✅ | ✅    | ❌    | ✅                     |
| [Layer](#layers)                | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Objekte                         | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Face-Gruppe                     | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Hierarchie                      | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Lichter                         | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Texturen                        | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Grundformen, Nachbearbeitung usw. | ✅   | Nomad ✅<br>Andere ❌ | ❌   | ❌ | ❌    | ❌    | ❌                     |


### ![](/icons/export.webp) Export-Button {#export-button}
Tippen Sie hierauf, um die Geometrie mit den gewählten Einstellungen zu exportieren. Der Button zeigt das gewählte Format und eine Schätzung der Dateigröße. Unter Android sendet ein Button `Teilen` daneben die Datei direkt an eine andere App.

### Dateiformat {#file-format}
Wählen Sie das Exportformat: `NOMAD`, `glTF`, `OBJ`, `FBX`, `PLY`, `STL`, `3MF` oder `USD`. NOMAD ist das eigene Format von Nomad und lässt sich in anderer Software nicht öffnen. Es dient also vor allem dazu, wieder in Nomad zu importieren.

### Beinhalten {#allvisibleselected}
Legt fest, welche Objekte exportiert werden: `Alle`, `Sichtbar` oder `Ausgewählt`. Die Zahl neben jeder Option zeigt, wie viele Objekte exportiert werden.

### Eine Datei pro Objekt {#one-file-per-object}
Exportiert jedes Objekt in eine eigene Datei. Die Zahl zeigt, wie viele Dateien geschrieben werden.

### Typ {#type}
Schreibt der Export mehrere Dateien (eine Datei pro Objekt oder OBJ mit Texturen), werden sie in einem `Ordner` oder einer `Zip`-Datei gespeichert. Einige Apps (Google Drive, One Drive usw.) unterstützen keinen Ordnerimport, dann verwenden Sie stattdessen Zip.

### Verlauf einbetten {#embed-history}
Nur NOMAD. Speichert den Rückgängig-Verlauf in der Datei, er wird beim Öffnen der Datei in Nomad wiederhergestellt. Das vergrößert die Datei, und die ganze Szene muss als einzelne Datei exportiert werden.

### Ressourcen einbetten {#embed-assets}
Nur NOMAD. Speichert Ihre eigenen MatCaps, Umgebungen und Schriftarten in der Datei. Mitgelieferte Ressourcen werden nicht eingebettet.

### Vertex-Farben {#vertex-colors}
Exportiert die Vertex-Farben, sofern das Dateiformat sie unterstützt. Manche 3d-Software kann sie lesen, aber nicht jede.

Bei OBJ haben Sie die Wahl:
* `Keine` - Keine Farben.
* `RGB` - Die Farben werden hinter den Vertices angehängt.
* `MRGB (ZBrush)` - Eine andere Art, Farben zu speichern, die auch Maskendaten unterstützt.

### Farbraum {#color-space-export}
Nur OBJ mit `RGB`-Vertex-Farben. Schreibt die Farben als `Linear` oder `sRGB`.

### PBR-Bemalung {#pbr-paint}
Exportiert die Bemalung von Rauheit, Metallizität und Maskierung. Andere Software ignoriert diese Daten unter Umständen.
PBR-Vertex-Farben werden als zusätzliche Vertex-Farbattribute exportiert.
Die Kanäle sind folgendermaßen belegt:

|           | Kanal    |
| :-------: | :------: |
| Rauheit   | R        |
| Metallizität | G     |
| Maskierung | B       |


### Layer {#layers}
Layer werden über glTF-Morph-Targets unterstützt. Das ist offiziell Teil von glTF und sollte daher auch in anderer Software funktionieren.
Nomad exportiert außerdem Farben, Rauheit und Metallizität pro Layer, diese werden von anderer Software aber ignoriert.

### Zusätzliche Material-Layer {#layer-painting}
Exportiert die Bemalung der Layer, wird von anderer Software meist ignoriert.

### Face-Gruppe {#face-group}
Exportiert die Face-Gruppen. Das kann in anderer Software manchmal zu Problemen führen.

### Objekte schreiben {#write-objects}
Nur OBJ. Hält die Objekte getrennt. Deaktivieren Sie die Option, um alles als ein einziges Objekt zu exportieren, zum Beispiel für die Funktion „Mesh ID / Polygroup“ von Substance Painter.

### Normale {#normals}
Exportiert die Normaleninformationen. Beachten Sie, dass Nomad beim Import anderer Dateiformate seine Normalen immer selbst berechnet.

### Tangenten {#tangents}
Exportiert die Tangenteninformationen, die verwendet werden, wenn das Modell Normal Maps hat. 

### Texturen {#textures}
Wurden dem Material Texturen hinzugefügt, werden sie mit exportiert. Beachten Sie, dass dabei keine Texturen gebacken werden, das geschieht über die Backoptionen unter Topologie.

### Format {#fbx-format}
Nur FBX. `Binär` ist kleiner, funktioniert aber vielleicht nicht in jeder Anwendung, `ASCII` ist eine Textdatei.

### Komprimiert {#compressed}
Nur FBX. Verkleinert die Datei, dafür dauern Export und Import länger.

### 3MF {#3mf}
3MF ist das richtige Format für den 3d-Druck. Anders als bei STL lesen Slicer daraus die tatsächliche Größe und die Farben Ihres Modells. Layer gehen verloren.

* `Einheit` - Die tatsächliche Größe einer Nomad-Einheit: Millimeter, Zentimeter, Meter oder Zoll. Slicer skalieren das Modell danach.
* `Farben` - Was mit den Vertex-Farben geschieht:
    * `Keine` - Keine Farben.
    * `Vertex` - Behält die Bemalung unverändert bei. Bambu Studio liest sie und wählt die Filamente selbst.
    * `Filamente` - Reduziert die Bemalung auf wenige flache Farben, für OrcaSlicer, PrusaSlicer und Bambu Studio. `Anzahl` legt fest, wie viele Farben höchstens erhalten bleiben, und die am häufigsten verwendete Farbe wird zu Filament 1.
* `Alle vereinen` - Alles wird zu einem einzigen Objekt. Der Slicer behält dann die Anordnung der Teile bei, statt jedes einzeln auf das Druckbett zu setzen.

::: tip
Malen Sie für `Filamente` mit flachen Farben und harten Kanten: Weiche Kanten und Verläufe zwischen 2 Farben erhalten keine eigene Farbe.
:::

### Preset {#usd-preset}
Nur USD. Wählen Sie die App, für die Sie exportieren: `OpenUSD`, `Apple`, `Procreate` oder `Zbrush`. Manche Optionen gibt es nur bei bestimmten Presets.

### Instanz {#instance}
Nur USD. Exportiert instanzierte Objekte als Instanzen, statt ihre Geometrie zu duplizieren.

### Neigung erlauben {#allow-skew}
Nur USD. Erlaubt Scherungen in den Transformationsmatrizen. Ist die Option aus, teilt Nomad gescherte Transformationen in separate Skalierungs- und Rotationstransformationen auf.

### Repeater {#repeater}
Nur USD. Exportiert die von Repeatern erzeugten Kopien als Instanzen.

### Kopien vereinen {#join-copies}
Jedes Objekt wird mit seinen Repeater-Kopien zu einem einzigen Objekt.

::: tip Tipp: Rauheit und Metallizität in Blender importieren

Blender kann glTF/glb importieren, versteht aber die Vertex-Attribute für Metallizität und Rauheit nicht automatisch. Um sie zu nutzen, erstellen Sie im Material-Editor einen Vertex-Color-Node und stellen seine Eigenschaft auf das nächste Farbattribut (meist Col.001). Verbinden Sie ihn mit einem Node „Separate XYZ“ und leiten Sie X zu Roughness und Y zu Metallic.

Dieses Video zeigt den Ablauf:

![](/videos/blender_pbr.mp4)

::: 

::: tip Tipp: Unterstützte USD-Funktionen

USD ist ein komplexes Format. Seine Spezifikation unterstützt viele Funktionen, aber nicht jede 3d-Software unterstützt sie alle. OSX/iOS unterstützen zum Beispiel keine Vertex-Farben. Die Presets im USD-Exporter versuchen, die bestmögliche Kompatibilität mit OpenUSD, Apple, Procreate und Zbrush zu erreichen.

::: 

## ![](/icons/screen.webp) Rendern {#render}

Exportiert ein Bild, das alle Einstellungen des Projekts vereint (Lichter, Materialien, Nachbearbeitung usw.). 

![](/images/file_render.webp)
### ![](/icons/preview.webp) Vorschau {#preview}

Der Button `Vorschau` neben dem Menütitel macht die Oberfläche durchsichtig, damit Sie den Bildausschnitt des Endergebnisses besser beurteilen können.

### ![](/icons/home.webp) Fokus {#focus}
Rahmt die Szene oder die Auswahl so ein, dass sie in die Rendergröße passt. Tippen Sie erneut, um zwischen beiden zu wechseln.

### ![](/icons/map.webp) Höhenkarte {#heightmap}
Rendert die Szene als Graustufen-Höhenkarte aus Sicht der Kamera, die nächstgelegenen Teile am hellsten. Beim Aktivieren wird auf das quadratische Seitenverhältnis `1∶1` umgeschaltet und die Auswahl eingerahmt. Mit einer kleinen Leiste im Viewport passen Sie den `Fokus` des Verlaufs an.

Ist `Höhenkarte` aktiv, erscheint neben dem Export-Button ein Button `Als Alpha speichern`, um das Rendering als neues Pinselalpha zu speichern, statt eine Datei zu exportieren.

### ![](/icons/opacity.webp) Transparenter Hintergrund {#transparent-background}
Fügt dem Rendering einen Alphakanal hinzu, praktisch, um es in 2d-Programmen mit anderen Bildern zu kombinieren. Teiltransparenz wird nicht unterstützt.

### ![](/icons/sliders.webp) Interface anzeigen {#show-interface}
Nimmt die Oberfläche von Nomad mit in das Rendering auf.

### Seitenverhältnis {#final-size}
Die Form des Bildes: das Seitenverhältnis Ihres Bildschirms, `1∶1`, `4∶3`, `3∶2`, `16∶9` oder ein eigenes (`x∶x`). Der Button daneben vertauscht Breite und Höhe, um vom Querformat zum Hochformat zu wechseln.

Solange das Menü geöffnet ist, zeigt ein Rahmen im Viewport, was gerendert wird, falls es nicht dem Bildschirm entspricht.

### Auflösung {#render-resolution}
Die Größe der langen Seite des Bildes in Pixeln, bis zu 8192. Der Button neben dem Regler listet gängige Größen für das gewählte Seitenverhältnis auf.

### Breite / Höhe {#render-ratio}
Mit dem eigenen Seitenverhältnis legen Sie Breite und Höhe des Bildes fest. Sie können das Bild auch direkt im Viewport zuschneiden: Ziehen Sie an den Ecken und Seiten des Rahmens, um seine Größe zu ändern, und an seinem mittleren Griff, um ihn zu verschieben.

### ![](/icons/export.webp) Exportieren → PNG {#export-png}
Tippen Sie auf diesen Button, um das Rendern zu starten. Er zeigt die Größe des Bildes an. Ist es fertig, wählen Sie, wie Sie es speichern oder teilen möchten. Bei sehr großen Formaten wird zuerst eine Bestätigung abgefragt, und Nomad warnt Sie, wenn die Größe möglicherweise nicht in den freien Speicher Ihres Geräts passt: Speichern Sie vorher Ihr Projekt, falls Ihrem Gerät der Speicher ausgeht.

## ![](/icons/turntable.webp) Drehscheibe {#turntable}

Exportiert eine Animation der Kamera, die sich um Ihre Szene dreht, fertig zum Teilen.

* `Exportieren` - Startet den Export. Der Button zeigt das Format und die Größe an.
* `Format` - `MP4` für ein Video oder `GIF` für ein animiertes Bild. MP4 sieht viel besser aus, GIF ist auf wenige Farben beschränkt.
* `Auflösung` - Die Größe der langen Seite in Pixeln. Der Button neben dem Regler listet gängige Größen auf.
* `Transparenter Hintergrund` - Nur GIF. Ein Pixel ist entweder transparent oder deckend, die Kanten können also gezackt wirken.
* `Dauer` - Wie lange eine volle Umdrehung dauert, von 1 bis 4 Sekunden.
* `Max. Frame Sampling` - Viele der hochwertigen Rendereffekte von Nomad entstehen durch das Kombinieren mehrerer Frames. Dieser Regler legt fest, wie viele Frames kombiniert werden, und sein Kontrollkästchen schaltet das ein oder aus. Höhere Werte sehen besser aus, der Export dauert aber länger.
* `Rotationszentrum` - Worum sich die Kamera dreht: `Aktuelle beibehalten` behält den aktuellen Drehpunkt, `(0, 0, 0)` verwendet den Mittelpunkt der Welt, `Szene` den Mittelpunkt der Szene.

## ![](/icons/network.webp) Verbindung {#link}

Verbindet Nomad mit einem anderen Gerät oder einer anderen App, um Objekte zu senden und zu empfangen oder Ihre Änderungen live zu synchronisieren. Ein Gerät stellt die Sitzung bereit, die anderen treten ihr bei.

### GoZ aktivieren {#enable-goz}
Nur Desktop. Tauscht Meshes mit ZBrush auf diesem Computer aus. `Senden` importiert sie in ZBrush, `Abrufen` importiert aus dem laufenden ZBrush: `Auswahl` übernimmt das aktive Subtool, `Szene` alle Subtools. Sie können in ZBrush auch jederzeit GoZ drücken.

### Modus {#link-mode}
* `Aus` - Keine Verbindung.
* `Host` - Dieses Gerät stellt die Sitzung bereit und wartet, bis andere beitreten.
* `Beitreten` - Sucht nach Geräten in der Nähe. Tippen Sie dann auf den Namen des Hosts, um beizutreten.

Um zwei Nomad zu verbinden, wählen Sie auf einem Gerät `Host` und auf den anderen `Beitreten`. Für eine Verbindung mit Blender muss Nomad der Host sein: Der Hilfe-Button neben dem Titel `Verbindung` zeigt, wie Sie die Erweiterung Nomad Blender Link installieren.

### Gekoppelte Geräte {#paired-devices}
Der Schlüssel-Button listet die Geräte und Apps auf, die Sie zugelassen haben. Entfernen Sie eines aus der Liste, fragt Nomad bei der nächsten Verbindung erneut nach.

### KI-Apps erlauben {#allow-ai-apps}
Nur Desktop. Lässt KI-Apps auf diesem Computer Nomad über MCP steuern, ein Protokoll, das viele KI-Assistenten unterstützen. Eine Anmeldung oder ein Schlüssel ist nicht nötig, aber Nomad fragt Sie einmal, bevor eine App die Steuerung übernimmt.

* `MCP` - Kopiert die Adresse. Fügen Sie sie dann in Ihrer KI-App als HTTP-MCP-Server hinzu.
* `Einrichtungsprompt kopieren` - Kopiert eine Nachricht, die Sie an Ihre KI-App senden können, damit sie die Verbindung selbst einrichtet.

### ![](/icons/network.webp) Netzwerkport {#network-port}
Der Netzwerkport, den die Verbindung nutzt. Ändern Sie ihn nur, wenn eine andere App ihn bereits belegt.

### Senden / Abrufen {#send-get}
Sobald die Verbindung steht, senden Sie (`Senden`) Ihre `Auswahl` oder die ganze `Szene` an das andere Gerät oder rufen sie von dort ab (`Abrufen`). `Ersetzen` löscht die aktuelle Szene und ruft dann die Szene des anderen Geräts ab.

### ![](/icons/link.webp) Live-Synchronisierung {#live-sync}
Überträgt Ihre Änderungen während der Arbeit an das andere Gerät. `Arbeitsansicht` synchronisiert auch die Kamera. `Szenenänderungen` legt fest, welches Gerät die Änderungen sendet: `Auto` richtet die Richtung nach der jüngsten Aktivität aus. Wählen Sie dann, was synchronisiert wird: `Objekte und Geometrie`, `Materialien`, `Lichter`, `Kameras` und, wenn die Gegenseite es unterstützt, `Shading` und `Nachbearbeitung`.

::: tip
Bestehende Objekte brauchen zuerst einmal `Senden` oder `Abrufen`, damit sie verknüpft sind, bevor die Live-Synchronisierung sie aktualisieren kann.
:::
