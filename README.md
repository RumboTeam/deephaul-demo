# Deep Haul · versión de prueba

**Deep Haul** es un juego de extracción marítima en primera persona: sales al mar en un bote, pescas, recuperas carga del fondo,
vuelves a puerto y vendes. Esta es una **versión de prueba (demo en desarrollo)**: puede tener errores, partes sin pulir y
cambios de un día para otro. No es el juego final.

## Descarga

**Última versión: v0.14** (build `acumulada_27a68456`; compilación de desarrollo, con la marca «Development Build» en pantalla).
Va en **5 trozos de unos 153 MB** más un pequeño programa que los junta, porque el archivo único de 764 MB no se puede subir a
GitHub de forma fiable desde el equipo del autor.

1. En la [página de la v0.14](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.14-27a68456), baja los 5 trozos
   (`DeepHaul_demo_27a68456.zip.001` a `.005`) y `JUNTAR_Y_DESCOMPRIMIR.bat`, **todos a la misma carpeta**.
2. Haz doble clic en `JUNTAR_Y_DESCOMPRIMIR.bat`: comprueba cada trozo, los junta y descomprime el juego. Si algo no coincide,
   se para y lo dice. No usa Internet y no borra nada sin preguntarte.
3. Al terminar, abre la carpeta `DeepHaul_demo_27a68456` y haz doble clic en `MENU.bat`.
4. Si Windows muestra «Windows protegió su PC» (el `.bat` y el juego no están firmados digitalmente), elige «Más información» y
   «Ejecutar de todas formas» solo si quieres continuar.

**Alternativa manual** (si prefieres no usar el `.bat`): abre `cmd` en la carpeta con los 6 archivos y ejecuta estas 3 órdenes.

```
copy /b DeepHaul_demo_27a68456.zip.001+DeepHaul_demo_27a68456.zip.002+DeepHaul_demo_27a68456.zip.003+DeepHaul_demo_27a68456.zip.004+DeepHaul_demo_27a68456.zip.005 DeepHaul_demo_27a68456.zip
certutil -hashfile DeepHaul_demo_27a68456.zip SHA256
tar -xmf DeepHaul_demo_27a68456.zip
```

La segunda orden muestra el SHA-256 del zip completo: debe ser el de la tabla de abajo. Si `tar` no existe en tu Windows, haz clic
derecho sobre el zip y «Extraer todo».

| Archivo | SHA-256 |
|---|---|
| `DeepHaul_demo_27a68456.zip` (los 5 trozos juntos, 763 545 126 bytes) | `0cc375230b0762cd754b4324ddf5bc1c529e40248809800a63315457a5a6218f` |
| `DeepHaul_demo_27a68456.zip.001` | `46458621752968590cdc06b73d99fc041849bf3d0e4e2a4d6abe1c9b11174034` |
| `DeepHaul_demo_27a68456.zip.002` | `c2c1fc9571101bcaad3e4667828c6e00cb2a504a5186dfd9c01d25f487e4db31` |
| `DeepHaul_demo_27a68456.zip.003` | `0731ed37d257ae7f8f3541c091e2c972a2e4aab1993e1f8764fb645b58993dc8` |
| `DeepHaul_demo_27a68456.zip.004` | `feef55d5248dc8a6b39e654f88b777d718bb2eaf517286501ed1ecef9a9f5655` |
| `DeepHaul_demo_27a68456.zip.005` | `76f31746b7d5724e7ed77bb7fd049a90b61e5d57b8198a1a01bd16a04d8c7928` |
| `JUNTAR_Y_DESCOMPRIMIR.bat` | `b72c4f583be692984854c563354a0e54b0a176fdf0d21684008a0a3894f9cd0e` |

**Versiones anteriores:** la [v0.13](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.13-e5147b55), la [v0.12](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.12-29bdca44), la [v0.11](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.11-760ce318), la [v0.10](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.10-8c1f79f5), la [v0.9](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.9-99af1a16), la [v0.8](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.8-7fccb1a8), la [v0.7](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.7-141657a3), la [v0.6](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.6-a123eeae), la [v0.5](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.5-95c7b7ae) y la [v0.4](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.4-d1fb4aa3) (cada una en 5 trozos con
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
