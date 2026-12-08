# Deep Haul · versión de prueba

**Deep Haul** es un juego de extracción marítima en primera persona: sales al mar en un bote, pescas, recuperas carga del fondo,
vuelves a puerto y vendes. Esta es una **versión de prueba (demo en desarrollo)**: puede tener errores, partes sin pulir y
cambios de un día para otro. No es el juego final.

## Descarga

**Última versión: v0.16** (build `acumulada_301afa71`; compilación de desarrollo, con la marca «Development Build» en pantalla).
Se baja en **un solo archivo** (764 MB): [**Descargar DeepHaul_demo_301afa71.zip**](https://github.com/RumboTeam/deephaul-demo/releases/download/v0.16-301afa71/DeepHaul_demo_301afa71.zip).

1. Descarga el archivo.
2. Clic derecho sobre él → **«Extraer todo»**.
3. Abre la carpeta `DeepHaul_demo_301afa71` y haz doble clic en `MENU.bat`.
4. Si Windows muestra «Windows protegió su PC» (el juego no está firmado digitalmente), elige «Más información» y
   «Ejecutar de todas formas» solo si quieres continuar.

**Si la descarga única se corta**, la misma versión está en 5 trozos en la
[página de la v0.16](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.16-301afa71): baja `.zip.001` a `.005` y
`JUNTAR_Y_DESCOMPRIMIR.bat` a la misma carpeta y haz doble clic en el `.bat`.

| Archivo | SHA-256 |
|---|---|
| `DeepHaul_demo_301afa71.zip` (763 596 273 bytes) | `f90ad2dc9af99fc3c635fbefb484637b4aa318474e28ca75818426eef3f324e6` |
| `DeepHaul_demo_301afa71.zip.001` | `9f0f2c1b96d8a72d03724081b898b21a92a39f427d30e84c7228aec18dc5cfd9` |
| `DeepHaul_demo_301afa71.zip.002` | `9ccfce2f847fa3fb80169449bb5aad0899a94eb7aef2bd1e89c6bc35d33f28e2` |
| `DeepHaul_demo_301afa71.zip.003` | `a9b13206f36a05de9b14460005bc85987d3205a98288d832d54d64699e09ae37` |
| `DeepHaul_demo_301afa71.zip.004` | `22f1a5201432caff4f26ce62bfcdb16f3716ca1e4d4239849054b2da949475bf` |
| `DeepHaul_demo_301afa71.zip.005` | `467f15acdf33a1360a330bfee0f55c37b839cea8b6a0b0b0f3957db46e8ba78c` |
| `JUNTAR_Y_DESCOMPRIMIR.bat` | `b9120d192767816ef6237186335a11dddbf7e3ee8099c7a182ec7a6ed7a33984` |

**Versiones anteriores:** la [v0.15](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.15-bae2e2f8), la [v0.14](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.14-27a68456), la [v0.13](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.13-e5147b55), la [v0.12](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.12-29bdca44), la [v0.11](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.11-760ce318), la [v0.10](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.10-8c1f79f5), la [v0.9](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.9-99af1a16), la [v0.8](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.8-7fccb1a8), la [v0.7](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.7-141657a3), la [v0.6](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.6-a123eeae), la [v0.5](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.5-95c7b7ae) y la [v0.4](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.4-d1fb4aa3) (cada una en 5 trozos con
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

## Jugar con amigos por internet: en pausa

El modo para jugar entre amigos por internet (en el menú, **MULTIJUGADOR → CREAR SALA / UNIRSE**) es **experimental y no está
probado entre dos redes distintas**. Su desarrollo está en pausa. Para probar el juego, es mejor hacerlo **en solitario**.

## Créditos y procedencia

Este proyecto mezcla recursos propios, de terceros y **generados con inteligencia artificial**. Se listan tal como constan en el
registro de procedencia del proyecto.

**Generado con inteligencia artificial**
- Modelos 3D, imágenes y texturas: generados con **Higgsfield** (que usa modelos de terceros, por ejemplo Meshy para imagen a 3D).
- Sonidos y música: generados con **ElevenLabs** (la música, con ElevenLabs Music).
- El código y las herramientas del proyecto se han escrito con ayuda de **Claude** (Anthropic).

**Recursos de terceros**
- Texturas de **Poly Haven** y **ambientCG**: licencia CC0 (dominio público).
- Animaciones de personaje de **Mixamo** (Adobe): descargadas por el autor desde el catálogo de Mixamo (no son CC0).
- **Crest Ocean System** (Wave Harmonic y colaboradores): licencia MIT.
- **FishNet** (FirstGearGames): licencia propia del autor, incluida en el proyecto; **FishyUnityTransport** (Alven): licencia MIT.
- Tipografía **Cinzel** (menú principal): SIL Open Font License 1.1.
- Los textos completos de las licencias de FishyUnityTransport, de Netcode for GameObjects (Unity) y de Cinzel vienen dentro del zip
  (`LICENCIAS-TERCEROS.txt` y `LICENCIAS-FUENTES.txt`).
- Motor: **Unity 6** y sus paquetes oficiales (Input System, Burst, Collections, Mathematics, Splines, Post Processing, UGUI).

## Aviso

Es una versión de prueba entregada tal cual, sin garantías. Qué datos de uso envía el motor Unity por su cuenta: no documentado.

Contacto y comentarios: abre un *issue* en este repositorio.
