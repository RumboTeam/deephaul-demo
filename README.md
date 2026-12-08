# Deep Haul · versión de prueba

**Deep Haul** es un juego de extracción marítima en primera persona: sales al mar en un bote, pescas, recuperas carga del fondo,
vuelves a puerto y vendes. Esta es una **versión de prueba (demo en desarrollo)**: puede tener errores, partes sin pulir y
cambios de un día para otro. No es el juego final.

## Descarga

**Última versión: v0.17** (build `acumulada_c7548e28`; compilación de desarrollo, con la marca «Development Build» en pantalla).
Se baja en **un solo archivo** (791 MB): [**Descargar DeepHaul_demo_c7548e28.zip**](https://github.com/RumboTeam/deephaul-demo/releases/download/v0.17-c7548e28/DeepHaul_demo_c7548e28.zip).

1. Descarga el archivo.
2. Antes de extraerlo, clic derecho sobre el ZIP → **Propiedades** → marca **«Desbloquear»** y acepta. El «Control inteligente de aplicaciones» de
   Windows puede bloquear el juego igualmente, porque no está firmado; no está demostrado que «Desbloquear» baste.
3. Clic derecho sobre él → **«Extraer todo»**.
4. Abre la carpeta `DeepHaul_demo_c7548e28` y haz doble clic en `MENU.bat`.
5. Si Windows muestra «Windows protegió su PC» (el juego no está firmado digitalmente), elige «Más información» y
   «Ejecutar de todas formas» solo si quieres continuar.

| Archivo | SHA-256 |
|---|---|
| `DeepHaul_demo_c7548e28.zip` (790 504 339 bytes) | `f877c9905b5e1e50b87e2d96738956f52ec181e941748066757f9186ae980a58` |

**Versiones anteriores:** la [v0.16](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.16-301afa71) (un solo archivo), la [v0.15](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.15-bae2e2f8), la [v0.14](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.14-27a68456), la [v0.13](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.13-e5147b55), la [v0.12](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.12-29bdca44), la [v0.11](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.11-760ce318), la [v0.10](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.10-8c1f79f5), la [v0.9](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.9-99af1a16), la [v0.8](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.8-7fccb1a8), la [v0.7](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.7-141657a3), la [v0.6](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.6-a123eeae), la [v0.5](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.5-95c7b7ae) y la [v0.4](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.4-d1fb4aa3) (cada una en 5 trozos con
su propio `JUNTAR_Y_DESCOMPRIMIR.bat` y los SHA-256 en su página), y la v0.1, un solo archivo:
[`DeepHaul_demo_23b054f5.zip`](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.1-23b054f5)
(660 MB; SHA-256 `0eb40809482f33cae7f41a74dbb76783443638a363618de77dd2717efc653ceb`). Descomprímelo y abre `MENU.bat`.

## Requisitos

- Windows 10 u 11, 64 bits.
- Tarjeta gráfica y memoria mínimas: no documentado (no hay una lista de equipos probados). El juego trae varios niveles de calidad.
- Unos 2 GB libres en disco mientras descomprimes; después puedes borrar el zip y quedan unos 1,2 GB.

## Cómo jugar

Abre `MENU.bat`: muestra el menú principal (Jugar solo, Multijugador, Opciones). Los controles están en `CONTROLES.txt` y
`CONTROLES_EXPEDICION.txt`, dentro de la carpeta del juego. Si el Firewall de Windows pregunta por la red, puedes decir que no:
para jugar solo no hace falta.

Las partidas se guardan **en tu propio PC**, en archivos `.json` junto al juego (en la carpeta donde lo descomprimas), y las opciones
(gráficos, sonido, teclas) en el registro de Windows de tu usuario. El juego no envía tus partidas a ningún servidor nuestro.
Para borrar una partida, borra su `.json`.

## Jugar con amigos: experimental

El modo para jugar con amigos (en el menú, **MULTIJUGADOR → CREAR SALA / UNIRSE**) es **experimental**: esta versión no se ha probado
entre dos ordenadores ni con una sala por internet. **Los dos jugadores necesitan la misma versión** (la v0.17 no sirve para jugar con la v0.16).
Quien crea la sala le pasa el código al otro.

## Créditos y procedencia

Este proyecto mezcla recursos propios, de terceros y **generados con inteligencia artificial**. Se listan tal como constan en el
registro de procedencia del proyecto.

**Generado con inteligencia artificial**
- Modelos 3D, imágenes y texturas: generados con **Higgsfield** (que usa modelos de terceros, por ejemplo Meshy para imagen a 3D).
- Cascos de **El Junco, La Sonda y La Centinela** y sus miniaturas: generados con **ComfyUI** en el PC del autor, con **FLUX.2 klein** y **Qwen3**
  (imagen) y **TRELLIS.2** (modelo 3D, que usa el codificador **DINOv3** de Meta).
- Sonidos y música: generados con **ElevenLabs** (la música, con ElevenLabs Music).
- El código y las herramientas del proyecto se han escrito con ayuda de **Claude** (Anthropic).

**Recursos de terceros**
- Texturas de **Poly Haven** y **ambientCG**: licencia CC0 (dominio público).
- Animaciones de personaje de **Mixamo** (Adobe): descargadas por el autor desde el catálogo de Mixamo (no son CC0).
- **Crest Ocean System** (Wave Harmonic y colaboradores): licencia MIT.
- **FishNet** (FirstGearGames): licencia propia del autor, incluida en el proyecto; **FishyUnityTransport** (Alven): licencia MIT.
- Tipografía **Cinzel** (menú principal): SIL Open Font License 1.1.
- Dentro del zip, en los archivos `LICENCIAS-*`, vienen los textos de licencia de Crest, FishNet y sus componentes, FishyUnityTransport,
  Netcode for GameObjects (Unity), Newtonsoft.Json, websocket-sharp y unity-websocket-webgl (con Apache 2.0), Roslyn y las bibliotecas
  de .NET, y Cinzel. De **SynapseSocket**, incluido con FishNet, no hemos encontrado un texto de licencia propio.
- Motor: **Unity 6** y sus paquetes oficiales (Input System, Burst, Collections, Mathematics, Splines, Post Processing, UGUI).

## Aviso

Es una versión de prueba entregada tal cual, sin garantías. Qué datos de uso envía el motor Unity por su cuenta: no documentado.

Contacto y comentarios: abre un *issue* en este repositorio.
