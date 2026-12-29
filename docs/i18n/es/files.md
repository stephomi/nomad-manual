# ![](/icons/open.webp) Archivos {#files}

El menú Archivos te permite guardar y cargar proyectos de Nomad, importar y exportar modelos 3d, exportar imágenes renderizadas y conectar Nomad con otras aplicaciones. Tiene cuatro pestañas: `Archivos`, `Renderizado`, `Plataforma giratoria` y `Enlace`.

![](/images/file_menu.webp)

## Proyecto actual {#project}
![](/images/file_project.webp)

La miniatura de arriba muestra el proyecto actual, con el tamaño de su archivo, el guardado automático y el historial guardado al lado. Toca la miniatura para abrir un pequeño explorador de tus proyectos y, después, toca un proyecto para ver un menú con el que abrirlo, añadirlo, sobrescribirlo, clonarlo, renombrarlo o eliminarlo.

Cuando el proyecto tiene cambios que aún no se han guardado, aparece `¡Cambios no guardados!` bajo la miniatura.

### Nuevos proyectos {#scope}
En escritorio y en iOS, elige dónde se guardan tus proyectos nuevos. Nomad también te lo pregunta la primera vez que guardas, y puedes cambiarlo aquí más adelante:
* `Nomad` - Los proyectos se guardan en la carpeta de Nomad y aparecen en el menú Archivos.
* `Equipo` - (Escritorio) Funciona como la mayoría de las aplicaciones de escritorio: `Guardar` abre el explorador de archivos, y un proyecto abierto desde tu ordenador se guarda en el mismo archivo.
* `App Archivos` - (iOS) `Guardar` pregunta dónde poner un proyecto nuevo, por ejemplo en iCloud Drive o en OneDrive. Un proyecto abierto desde la app Archivos se guarda en el mismo archivo.

Con las 2 últimas, al tocar la miniatura aparecen tus `Archivos recientes` en lugar del explorador de proyectos. Un botón de la lista alterna entre estos archivos y los proyectos guardados dentro de Nomad.

### ![](/icons/nomad.webp) Preajuste {#preset}
Accede a una colección de demos y de piezas para personajes. Selecciona una y vuelve a seleccionarla para elegir entre `Abrir` y `Añadir a la escena`. Desde este explorador también puedes descargar modelos gratuitos de Poly Haven.

![](/images/file_preset_preview.webp)

### ![](/icons/history.webp) Historial... {#history}
Acceso rápido a las opciones de historial del proyecto, como `Guardar historial`, que conserva tu historial de deshacer al guardar el proyecto. Una insignia verde en el botón indica que el historial se guarda con el proyecto. Consulta [Historial](history.md#save-history) para más detalles.

### ![](/icons/save.webp) Guardar {#save}
Guarda el proyecto de Nomad. Si el proyecto nunca se ha guardado, se te pedirá un nombre.

### ![](/icons/save_as.webp) Guardar como... {#save-as}
Guarda el proyecto con otro nombre, como un proyecto nuevo.

### ![](/icons/save_as.webp) Sobrescribir... {#overwrite}
Muestra el explorador de proyectos para guardar la escena actual encima de otro proyecto. Activa `Solo objetos seleccionados` para guardar solo los objetos seleccionados en lugar de toda la escena. El explorador también tiene un botón `Guardar como...` para guardar como un proyecto nuevo.

### ![](/icons/pencil.webp) Renombrar {#rename}
Muestra un cuadro de texto para renombrar el proyecto actual.

### ![](/icons/open.webp) Abrir... {#open}
Muestra el explorador de proyectos para abrir un proyecto.

### ![](/icons/add_file.webp) Añadir a la escena... {#add}
Muestra el explorador de proyectos; al seleccionar un proyecto, su contenido se fusiona con la escena actual.

### ![](/icons/trash.webp) Eliminar... {#delete}
Muestra el explorador de proyectos; los proyectos que selecciones se eliminan del sistema de archivos.

### ![](/icons/new_file.webp) Nuevo {#new}
Empieza un proyecto nuevo; si hay cambios sin guardar, se te pedirá que lo confirmes. La confirmación también tiene:

* `Plantilla` - De qué parte la escena nueva. Toca la miniatura para elegir `Nomad`, la escena por defecto, o una de tus propias plantillas. Vuelve a tocar una plantilla tuya para renombrarla o eliminarla.
* `Guardar como plantilla` - Convierte la escena actual en una plantilla. Las escenas nuevas parten de una copia de ella: objetos, luces, cámara, fondo y posprocesado.
* `Guardar historial` - Si el proyecto nuevo conserva su historial de deshacer al guardarlo.

::: tip
Si siempre empiezas añadiendo la misma malla base, las mismas luces o el mismo fondo, prepara una escena una sola vez y guárdala como plantilla.
:::

### ![](/icons/autosave.webp) Guardado automático... {#auto-save}
Menú con las opciones de guardado automático. Activa `Guardado automático` para guardar tu proyecto en un archivo aparte a intervalos regulares. La insignia del botón indica si está activado.

Nomad no guarda en segundo plano porque los archivos 3d pueden ser bastante pesados, y eso podría provocar un retraso notable mientras esculpes.

Además, para evitar problemas de falta de memoria, la escena normalmente se comprime antes de guardarla.
Esta compresión y descompresión también ralentiza el guardado.

### Intervalo de guardado {#timer-pop-up}
Cuántos minutos espera Nomad entre dos guardados automáticos.

### Mostrar cuenta atrás {#popup-timeout}
Muestra una cuenta atrás antes de cada guardado automático, para que puedas cancelarlo si estás en mitad de algo. Si está desactivado, Nomad guarda en cuanto dejas de esculpir.

### ![](/icons/trash.webp) Descartar guardado automático {#discard-autosave}
Si existe un archivo de guardado automático para un proyecto, se carga automáticamente en lugar del proyecto original. Si no lo necesitas, este botón elimina el guardado automático. Al cargar el archivo se cargará entonces el último guardado manual del proyecto.

### ![](/icons/open.webp) Abrir guardado anterior {#open-outdated-save}
Cuando un proyecto tiene a la vez un guardado automático y un guardado manual, este botón abre el más antiguo de los dos (`Abrir guardado automático anterior` o `Abrir guardado manual anterior`), con su fecha. Muy práctico si el último guardado no es el que querías.

### ![](/icons/storage.webp) Eliminado recientemente... {#recently-deleted}
Nomad conserva durante 30 días los datos de los proyectos que han salido de la carpeta de proyectos y los archivos sustituidos por una importación, antes de eliminarlos definitivamente. Los archivos que no se pudieron importar se quedan hasta que los elimines. Esta lista los muestra con su tamaño y su fecha.

Toca un archivo para volver a importarlo, o para cargar su vista previa si no la tiene. `Cargar todas las vistas previas` lo hace con toda la lista. En escritorio, `Explorar` muestra el archivo en tu explorador de archivos. Puedes eliminar los archivos uno a uno o con `Eliminar todo`.

## Importar {#import}

### ![](/icons/add_file.webp) Importar {#import-button}
Para importar archivos 3d que no son proyectos de Nomad.

Al importar un archivo de escena externo en Nomad, puedes *añadirlo* o empezar un proyecto *nuevo* con él.

Si lo añades, los objetos simplemente se suman a la escena actual.
Si eliges `Nuevo`, se crea un proyecto de Nomad nuevo con esos objetos.

La ventana de importación lista todos los archivos que hayas elegido, cada uno con sus propias opciones de importación. Las imágenes también se pueden importar así: elige para cada una si será un `HDRI`, un `MatCap`, una `Referencia`, un `Alfa`, `Texturas` o un `VDM`.

Nomad puede importar estos formatos:
- Nomad (.nom)
- glTF (.glb, .gltf)
- OBJ (.obj)
- STL (.stl)
- 3MF (.3mf)
- PLY (.ply)
- FBX (.fbx)
- ZBrush (.ztl, .zpr, .zbp)
- USD (.usd, .usdz, .usda, .usdc), en las plataformas que lo admiten
- SVG (.svg), como una [Forma](scene.md#shape)

Los materiales de ZBrush (.zmt) se importan como `MatCap`, y los alfas y los VDM de los pinceles de ZBrush (.zbp) pueden ir a tus bibliotecas de pinceles. El botón de ayuda junto al título `Importar` lista todos los formatos.

### ![](/icons/cog.webp) Configuración {#advanced}
El botón `Configuración...` junto a la miniatura del proyecto muestra las principales opciones de importación. Estos ajustes no se guardan, y la ventana de importación muestra las opciones que se aplican a los archivos que estás importando.

### Todos los formatos {#project-gltf-obj-stl-fbx}
#### ![](/icons/nomad.webp) Mantener topología {#keep-topology}
Por defecto, Nomad intenta reparar la geometría problemática al cargarla. Si activas esta opción, Nomad no reordena vértices ni caras, no fusiona duplicados y no elimina los vértices sin usar.

::: warning
Con `Mantener topología`, operaciones como Booleano, Unir, Diezmar o Manifold podrían no fusionar los vértices duplicados.
:::

#### ![](/icons/image.webp) Omitir texturas {#skip-textures}
No carga las texturas incrustadas en el archivo, en los formatos que lo admiten, como glTF.

### Nomad / glTF {#project-gltf}
#### ![](/icons/sliders.webp) Cargar ajustes de la interfaz {#keep-gui-settings}
Al abrir o importar un archivo de proyecto, carga todos los ajustes de la interfaz que se guardaron en él.

### OBJ {#obj}
#### ![](/icons/group_gray.webp) Dividir OBJ por grupos {#split-obj-by-groups}
Separa los grupos del OBJ en objetos distintos.

#### ![](/icons/vertex.webp) Fusionar posiciones duplicadas {#merge-duplicate-positions}
Fusiona los vértices que comparten la misma posición.

#### ![](/icons/uv.webp) Fusionar UV duplicados {#merge-duplicate-uvs}
Fusiona las coordenadas de textura que comparten el mismo UV.

#### ![](/icons/paint.webp) Espacio de color {#color-space}
Indica cómo se interpreta el color del archivo: `Auto`, `Lineal` o `sRGB`. Prueba a cambiar esta opción si los colores no se ven bien.

#### ![](/icons/image.webp) Formato {#normal-format}
El formato de los mapas de normales de las texturas: `Auto`, `OpenGL (+Y)` o `DirectX (-Y)`. Prueba el otro si los detalles del mapa de normales se ven invertidos.

### PLY / STL {#ply}
#### ![](/icons/paint.webp) Espacio de color {#color-space-ply}
Indica cómo se interpreta el color del archivo: `Auto`, `Lineal` o `sRGB`.


### FBX {#fbx}
#### ![](/icons/uv.webp) Fusionar UV duplicados {#merge-duplicate-uvs-fbx}
Fusiona las coordenadas de textura que comparten el mismo UV.

#### ![](/icons/paint.webp) Espacio de color {#color-space-fbx}
Indica cómo se interpreta el color del archivo: `Auto`, `Lineal` o `sRGB`.

#### ![](/icons/image.webp) Formato {#normal-format-fbx}
El formato de los mapas de normales de las texturas: `Auto`, `OpenGL (+Y)` o `DirectX (-Y)`.

### ZBrush {#zbrush}
#### Subdivisión dinámica {#zbrush-dynamic-subdivision}
Convierte la subdivisión dinámica (Dynamic Subdivision) de ZBrush en niveles de [multiresolución](topology.md#multiresolution). Desactívala para importar solo las mallas de pocos polígonos y ahorrar memoria.

### USD {#usd}
#### ![](/icons/paint.webp) Espacio de color {#color-space-usd}
Indica cómo se interpreta el color del archivo: `Auto`, `Lineal` o `sRGB`.

#### ![](/icons/image.webp) Formato {#normal-format-usd}
El formato de los mapas de normales de las texturas: `Auto`, `OpenGL (+Y)` o `DirectX (-Y)`.



## Exportar {#export}
Guarda en un formato de geometría 3d que se puede usar en otros programas. 

![](/images/file_export.webp)

Cada formato de archivo admite funciones distintas, así que las opciones disponibles cambian según el tipo de archivo elegido.

<!-- https://www.tablesgenerator.com/markdown_tables# -->
<!-- http://markdowntable.com/ -->
|                                 | NOM    | GLTF/GLB             | OBJ  | USD | PLY  | STL   | FBX                    |
| :-----------------------------: | :----: | :------------------: | :--: | :--: | :--: | :---: | :--------------------: |
| [Colores de vértices](#vertex-colors) | ✅     | ✅                   | ✅   | ✅ | ✅    | ✅    | ✅                     |
| [PBR de vértices](#pbr-paint)   | ✅     | Nomad ✅<br>Otros ⚠️ | ❌   | ✅ | ✅    | ❌    | ❌                     |
| Quads                           | ✅     | Nomad ✅<br>Otros ⚠️ | ✅   | ✅ | ✅    | ❌    | ✅                     |
| [Capas](#layers)                | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Objetos                         | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Grupo de caras                  | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Jerarquía                       | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Luces                           | ✅     | ✅                   | ❌   | ✅ | ❌    | ❌    | ✅                     |
| Texturas                        | ✅     | ✅                   | ✅   | ✅ | ❌    | ❌    | ✅                     |
| Primitivas, posprocesado, etc.  | ✅     | Nomad ✅<br>Otros ❌ | ❌   | ❌ | ❌    | ❌    | ❌                     |


### ![](/icons/export.webp) Botón Exportar {#export-button}
Tócalo para exportar la geometría con los ajustes elegidos. El botón muestra el formato elegido y una estimación del tamaño del archivo. En Android, un botón `Compartir` al lado envía el archivo directamente a otra aplicación.

### Formato de archivo {#file-format}
Elige el formato de exportación: `NOMAD`, `glTF`, `OBJ`, `FBX`, `PLY`, `STL`, `3MF` o `USD`. NOMAD es el formato propio de Nomad y no se abre en otros programas, así que sirve sobre todo para volver a importar en Nomad.

### Incluir {#allvisibleselected}
Elige qué objetos se exportan: `Todo`, `Visible` o `Seleccionados`. El número junto a cada opción indica cuántos objetos se exportarán.

### Un archivo por objeto {#one-file-per-object}
Exporta cada objeto en su propio archivo. El número indica cuántos archivos se escribirán.

### Tipo {#type}
Cuando la exportación escribe varios archivos (un archivo por objeto, o un OBJ con texturas), los guarda en una `Carpeta` o en un `Zip`. Algunas aplicaciones (Google Drive, One Drive, etc.) no admiten importar carpetas, así que puedes usar Zip en su lugar.

### Incrustar historial {#embed-history}
Solo NOMAD. Incluye el historial de deshacer dentro del archivo; se restaura al abrir el archivo en Nomad. Aumenta el tamaño del archivo y necesita que toda la escena se exporte en un único archivo.

### Incrustar recursos {#embed-assets}
Solo NOMAD. Incluye en el archivo tus matcaps, entornos y fuentes personalizados. Los recursos incluidos de serie no se incrustan.

### Colores de vértices {#vertex-colors}
Exporta los colores de vértices si el formato de archivo lo admite. Algunos programas 3d pueden leerlos, pero no todos.

Para OBJ puedes elegir:
* `Ninguno` - Sin colores.
* `RGB` - Los colores se añaden a continuación de los vértices.
* `MRGB (ZBrush)` - Otra forma de codificar el color, que también admite los datos de máscara.

### Espacio de color {#color-space-export}
Solo OBJ, con colores de vértices `RGB`. Escribe los colores en `Lineal` o en `sRGB`.

### Pintura PBR {#pbr-paint}
Exporta la pintura de rugosidad, metalicidad y máscara. Otros programas pueden ignorar estos datos.
Los colores de vértices PBR se exportan como atributos de color de vértices secundarios.
Los canales se empaquetan así:

|           | Canal    |
| :-------: | :------: |
| Rugosidad | R        |
| Metalicidad | G      |
| Máscara   | B        |


### Capas {#layers}
Las capas se exportan mediante los morph targets de glTF. glTF lo admite oficialmente, así que debería funcionar también en otros programas.
Nomad también exporta los colores, la rugosidad y la metalicidad de cada capa, pero los demás programas los ignorarán.

### Pintura de capa {#layer-painting}
Exporta la pintura de las capas, que normalmente ignoran los demás programas.

### Grupo de caras {#face-group}
Exporta los grupos de caras; a veces pueden dar problemas en otros programas.

### Escribir objetos {#write-objects}
Solo OBJ. Mantiene los objetos separados. Desactívalo para exportarlo todo como un único objeto, por ejemplo para usar la función 'Mesh ID / Polygroup' de Substance Painter.

### Normales {#normals}
Exporta la información de normales. Ten en cuenta que Nomad siempre calcula sus propias normales al importar otros formatos de archivo.

### Tangencias {#tangents}
Exporta la información de tangentes, que se usa si el modelo tiene mapas de normales. 

### Texturas {#textures}
Si se han añadido texturas al material, se exportan. Ten en cuenta que esto no hornea texturas: eso se hace con las opciones de horneado de Topología.

### Formato {#fbx-format}
Solo FBX. `Binario` ocupa menos, pero puede no funcionar en todas las aplicaciones; `ASCII` es un archivo de texto.

### Comprimido {#compressed}
Solo FBX. Reduce el tamaño del archivo a cambio de una exportación y una importación más lentas.

### 3MF {#3mf}
3MF es el formato que conviene elegir para la impresión 3d. A diferencia de STL, los laminadores leen el tamaño real y los colores de tu modelo. Las capas se pierden.

* `Unidad` - El tamaño real de una unidad de Nomad: milímetros, centímetros, metros o pulgadas. Los laminadores la usan para escalar el modelo.
* `Colores` - Qué hacer con los colores de vértices:
    * `Ninguno` - Sin colores.
    * `Vértice` - Conserva la pintura tal como está. Bambu Studio la lee y elige los filamentos por su cuenta.
    * `Filamentos` - Reduce la pintura a unos pocos colores planos, para OrcaSlicer, PrusaSlicer y Bambu Studio. `Cantidad` fija cuántos colores se conservan como máximo, y el color más usado pasa a ser el filamento 1.
* `Unir todo` - Todo se convierte en un único objeto. Así, el laminador mantiene las piezas en su sitio, en lugar de dejar caer cada una sobre la cama.

::: tip
Con `Filamentos`, pinta con colores planos y bordes duros: los bordes suaves y los degradados entre 2 colores no reciben un color propio.
:::

### Preajuste {#usd-preset}
Solo USD. Elige la aplicación a la que va destinada la exportación: `OpenUSD`, `Apple`, `Procreate` o `Zbrush`. Algunas opciones solo están disponibles con ciertos preajustes.

### Instancia {#instance}
Solo USD. Exporta los objetos instanciados como instancias, en lugar de duplicar su geometría.

### Permitir cizallamiento {#allow-skew}
Solo USD. Permite el cizallamiento en las matrices de transformación. Si está desactivado, Nomad separa las transformaciones con cizallamiento en transformaciones de escala y de rotación independientes.

### Repetidor {#repeater}
Solo USD. Exporta como instancias las copias creadas por los repetidores.

### Unir copias {#join-copies}
Cada objeto y las copias de su repetidor pasan a ser un único objeto.

::: tip Consejo: importar la rugosidad y la metalicidad en Blender

Blender puede importar glTF/glb, pero no interpreta automáticamente los atributos de vértice de metalicidad y rugosidad. Para usarlos, crea un nodo Vertex Color en el editor de materiales y pon en su propiedad el siguiente atributo de color (normalmente Col.001). Conecta un nodo 'Separate XYZ', envía X a Roughness e Y a Metallic.

Este vídeo muestra el proceso:

![](/videos/blender_pbr.mp4)

::: 

::: tip Consejo: compatibilidad de funciones en USD

USD es un formato complejo: su especificación admite muchas funciones, pero no todos los programas 3d las admiten. OSX/iOS no admiten el color de vértices, por ejemplo. Los modos de preajuste del exportador USD intentan acercarse lo más posible a la compatibilidad con OpenUSD, Apple, Procreate y Zbrush.

::: 

## ![](/icons/screen.webp) Renderizado {#render}

Exporta una imagen que combina todos los ajustes del proyecto (luces, materiales, posprocesado, etc.). 

![](/images/file_render.webp)
### ![](/icons/preview.webp) Vista previa {#preview}

El botón `Vista previa` junto al título del menú vuelve transparente la interfaz, para que puedas comprobar el encuadre del resultado final.

### ![](/icons/home.webp) Centrar {#focus}
Encuadra la escena o la selección para que quepa en el tamaño del render. Vuelve a tocar para alternar entre las dos.

### ![](/icons/map.webp) Mapa de alturas {#heightmap}
Renderiza la escena como un mapa de alturas en escala de grises visto desde la cámara, en el que las partes más cercanas son las más claras. Al activarlo se pasa a la proporción cuadrada `1∶1` y se encuadra la selección. Una pequeña barra en el visor te permite ajustar el `Centrar` del degradado.

Con el `Mapa de alturas` activado, aparece un botón `Guardar como alfa` junto al botón de exportar, para guardar el render como un nuevo alfa de pincel en lugar de exportar un archivo.

### ![](/icons/opacity.webp) Fondo transparente {#transparent-background}
Añade un canal alfa al render, útil para combinarlo con otras imágenes en programas 2d. Ten en cuenta que no se admite la transparencia parcial.

### ![](/icons/sliders.webp) Mostrar interfaz {#show-interface}
Incluye la interfaz de Nomad en el render.

### Proporción {#final-size}
La forma de la imagen: la proporción de tu pantalla, `1∶1`, `4∶3`, `3∶2`, `16∶9` o personalizada (`x∶x`). El botón que hay al lado intercambia el ancho y la altura, para pasar de horizontal a vertical.

Mientras el menú está abierto, se dibuja un marco en el visor que muestra lo que se va a renderizar, si no coincide con la pantalla.

### Resolución {#render-resolution}
El tamaño del lado largo de la imagen, en píxeles, hasta 8192. El botón junto al regulador lista los tamaños habituales para la proporción elegida.

### Ancho / Altura {#render-ratio}
Con la proporción personalizada, fija el ancho y la altura de la imagen. También puedes recortar directamente en el visor: arrastra las esquinas y los lados del marco para cambiar su tamaño, y su tirador central para moverlo.

### ![](/icons/export.webp) Exportar → PNG {#export-png}
Toca este botón, que muestra el tamaño de la imagen, para iniciar el render. Al terminar, puedes elegir cómo guardarla o compartirla. Los tamaños muy grandes piden antes una confirmación, y Nomad te avisa cuando el tamaño podría no caber en la memoria que le queda a tu dispositivo: guarda tu proyecto antes, por si tu dispositivo se queda sin memoria.

## ![](/icons/turntable.webp) Plataforma giratoria {#turntable}

Exporta una animación de la cámara girando alrededor de tu escena, lista para compartir.

* `Exportar` - Inicia la exportación. El botón muestra el formato y el tamaño.
* `Formato` - `MP4` para un vídeo o `GIF` para una imagen animada. MP4 se ve mucho mejor, GIF está limitado a unos pocos colores.
* `Resolución` - El tamaño del lado largo, en píxeles. El botón junto al regulador lista los tamaños habituales.
* `Fondo transparente` - Solo GIF. Un píxel es transparente u opaco, así que los bordes pueden verse dentados.
* `Duración` - Cuánto dura una vuelta completa, de 1 a 4 segundos.
* `Máx. muestreo de fotogramas` - Muchos de los efectos de renderizado de alta calidad de Nomad se obtienen combinando varios fotogramas. Este regulador fija cuántos fotogramas se combinan, y su casilla lo activa o desactiva. Los valores altos se ven mejor, pero la exportación tarda más.
* `Centro de rotación` - Alrededor de qué gira la cámara: `Mantener actual` conserva el pivote actual, `(0, 0, 0)` usa el centro del mundo, `Escena` el centro de la escena.

## ![](/icons/network.webp) Enlace {#link}

Conecta Nomad con otro dispositivo o aplicación para enviar y recibir objetos, o para sincronizar tus cambios en directo. Un dispositivo hace de anfitrión de la sesión y los demás se unen a ella.

### Activar GoZ {#enable-goz}
Solo en escritorio. Intercambia mallas con ZBrush en este ordenador. `Enviar` las importa en ZBrush y `Obtener` importa desde el ZBrush abierto: `Selección` toma el subtool activo y `Escena` toma todos los subtools. También puedes pulsar GoZ en ZBrush en cualquier momento.

### Modo {#link-mode}
* `Desactivado` - Sin enlace.
* `Anfitrión` - Este dispositivo hace de anfitrión de la sesión y espera a que otros se unan.
* `Unirse` - Busca los dispositivos cercanos y luego toca el nombre del anfitrión para unirte.

Para enlazar dos Nomad, elige `Anfitrión` en un dispositivo y `Unirse` en los demás. Para enlazar con Blender, Nomad debe ser el anfitrión: el botón de ayuda junto al título `Enlace` explica cómo instalar la extensión Nomad Blender Link.

### Dispositivos vinculados {#paired-devices}
El botón de la llave lista los dispositivos y las aplicaciones que has aceptado. Quita uno de la lista y Nomad volverá a preguntarte la próxima vez que se conecte.

### Permitir aplicaciones de IA {#allow-ai-apps}
Solo en escritorio. Permite que las aplicaciones de IA de este ordenador controlen Nomad mediante MCP, un protocolo que admiten muchos asistentes de IA. No hace falta iniciar sesión ni usar una clave, pero Nomad te pregunta una vez antes de que una aplicación tome el control.

* `MCP` - Copia la dirección y añádela después a tu aplicación de IA como servidor MCP HTTP.
* `Copiar instrucciones de configuración` - Copia un mensaje que puedes enviar a tu aplicación de IA para que configure la conexión por sí misma.

### ![](/icons/network.webp) Puerto de red {#network-port}
El puerto de red que usa el enlace. Cámbialo solo si otra aplicación ya lo usa.

### Enviar / Obtener {#send-get}
Una vez conectado, puedes `Enviar` tu `Selección` o toda la `Escena` al otro dispositivo, u `Obtener` las suyas. `Reemplazar` elimina la escena actual y luego obtiene la escena del otro dispositivo.

### ![](/icons/link.webp) Sincronización en directo {#live-sync}
Transmite tus cambios al otro dispositivo mientras trabajas. `Vista de trabajo` sincroniza también la cámara. `Ediciones de la escena` indica qué dispositivo envía los cambios: `Auto` da la dirección según la actividad más reciente. Después elige qué se sincroniza: `Objetos y geometría`, `Materiales`, `Luces`, `Cámaras` y, cuando el otro lado lo admite, `Sombreado` y `Posprocesado`.

::: tip
Los objetos existentes necesitan primero un `Enviar` u `Obtener` para enlazarlos, antes de que la sincronización en directo pueda actualizarlos.
:::
