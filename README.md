# Deep Haul · versión de prueba

**Deep Haul** es un juego de extracción marítima en primera persona: sales al mar en un bote, pescas, recuperas carga del fondo,
vuelves a puerto y vendes. Esta es una **versión de prueba (demo en desarrollo)**: puede tener errores, partes sin pulir y
cambios de un día para otro. No es el juego final.

## Descarga

**Última versión: v0.15** (build `acumulada_bae2e2f8`; compilación de desarrollo, con la marca «Development Build» en pantalla).
Va en **5 trozos de unos 153 MB** más un pequeño programa que los junta, porque el archivo único de 764 MB no se puede subir a
GitHub de forma fiable desde el equipo del autor.

1. En la [página de la v0.15](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.15-bae2e2f8), baja los 5 trozos
   (`DeepHaul_demo_bae2e2f8.zip.001` a `.005`) y `JUNTAR_Y_DESCOMPRIMIR.bat`, **todos a la misma carpeta**.
2. Haz doble clic en `JUNTAR_Y_DESCOMPRIMIR.bat`: comprueba cada trozo, los junta y descomprime el juego. Si algo no coincide,
   se para y lo dice. No usa Internet y no borra nada sin preguntarte.
3. Al terminar, abre la carpeta `DeepHaul_demo_bae2e2f8` y haz doble clic en `MENU.bat`.
4. Si Windows muestra «Windows protegió su PC» (el `.bat` y el juego no están firmados digitalmente), elige «Más información» y
   «Ejecutar de todas formas» solo si quieres continuar.

**Alternativa manual** (si prefieres no usar el `.bat`): abre `cmd` en la carpeta con los 6 archivos y ejecuta estas 3 órdenes.

```
copy /b DeepHaul_demo_bae2e2f8.zip.001+DeepHaul_demo_bae2e2f8.zip.002+DeepHaul_demo_bae2e2f8.zip.003+DeepHaul_demo_bae2e2f8.zip.004+DeepHaul_demo_bae2e2f8.zip.005 DeepHaul_demo_bae2e2f8.zip
certutil -hashfile DeepHaul_demo_bae2e2f8.zip SHA256
tar -xmf DeepHaul_demo_bae2e2f8.zip
```

La segunda orden muestra el SHA-256 del zip completo: debe ser el de la tabla de abajo. Si `tar` no existe en tu Windows, haz clic
derecho sobre el zip y «Extraer todo».

| Archivo | SHA-256 |
|---|---|
| `DeepHaul_demo_bae2e2f8.zip` (los 5 trozos juntos, 763 556 075 bytes) | `b13cbe68f8eba0ba2e7693830d89e02c1c4a88f2f5eed0434377a5e15b606b56` |
| `DeepHaul_demo_bae2e2f8.zip.001` | `d2a0238cc9576e59887da9b1843c724b7389b20476bd1b96f38b35f7bd5de2e8` |
| `DeepHaul_demo_bae2e2f8.zip.002` | `c34447bce943b5de0331e0a69a245fdbe75b3fe81776305b57e3041552f738d2` |
| `DeepHaul_demo_bae2e2f8.zip.003` | `36615588f0755a3a1e0c011ec54234f1c1fe5cc6bb70d07c7e008119fe0bb74d` |
| `DeepHaul_demo_bae2e2f8.zip.004` | `70d2b9b78d5137ce96f260c6e5fa65ae8becd95c58b83ee2f07728d9323ffcd2` |
| `DeepHaul_demo_bae2e2f8.zip.005` | `de161ebba65888b758993c19bece2742aba4c9b68fb4821df3669043e7f38c0a` |
| `JUNTAR_Y_DESCOMPRIMIR.bat` | `37bd9ac9d2830ca13e591a2593f9e569bdd9c1cff64333ce5c1c3458e9a5b38e` |

**Versiones anteriores:** la [v0.14](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.14-27a68456), la [v0.13](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.13-e5147b55), la [v0.12](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.12-29bdca44), la [v0.11](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.11-760ce318), la [v0.10](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.10-8c1f79f5), la [v0.9](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.9-99af1a16), la [v0.8](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.8-7fccb1a8), la [v0.7](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.7-141657a3), la [v0.6](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.6-a123eeae), la [v0.5](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.5-95c7b7ae) y la [v0.4](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.4-d1fb4aa3) (cada una en 5 trozos con
su propio `JUNTAR_Y_DESCOMPRIMIR.bat` y los SHA-256 en su página), y la v0.1, un solo archivo:
[`DeepHaul_demo_23b054f5.zip`](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.1-23b054f5)
(660 MB; SHA-256 `0eb40809482f33cae7f41a74dbb76783443638a363618de77dd2717efc653ceb`). Descomprímelo y abre `MENU.bat`.

## Requisitos

- Windows 10 u 11, 64 bits.
- Tarjeta gráfica y memoria mínimas: no documentado (no hay una lista de equipos probados). El juego trae varios niveles de calidad.
- Unos 3 GB libres en disco mientras descomprimes (los trozos, el zip juntado y el juego); después puedes borrar los trozos y el
  zip y quedan unos 1,2 GB.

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
