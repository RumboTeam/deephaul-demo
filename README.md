# Deep Haul · versión de prueba

**Deep Haul** es un juego de extracción marítima en primera persona: sales al mar en un bote, pescas, recuperas carga del fondo,
vuelves a puerto y vendes. Esta es una **versión de prueba (demo en desarrollo)**: puede tener errores, partes sin pulir y
cambios de un día para otro. No es el juego final.

## Descarga

**Última versión: v0.5** (build `acumulada_95c7b7ae`; compilación de desarrollo, con la marca «Development Build» en pantalla).
Va en **5 trozos de unos 152 MB** más un pequeño programa que los junta, porque el archivo único de 759 MB no se puede subir a
GitHub de forma fiable desde el equipo del autor.

1. En la [página de la v0.5](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.5-95c7b7ae), baja los 5 trozos
   (`DeepHaul_demo_95c7b7ae.zip.001` a `.005`) y `JUNTAR_Y_DESCOMPRIMIR.bat`, **todos a la misma carpeta**.
2. Haz doble clic en `JUNTAR_Y_DESCOMPRIMIR.bat`: comprueba cada trozo, los junta y descomprime el juego. Si algo no coincide,
   se para y lo dice. No usa Internet y no borra nada sin preguntarte.
3. Al terminar, abre la carpeta `DeepHaul_demo_95c7b7ae` y haz doble clic en `MENU.bat`.
4. Si Windows muestra «Windows protegió su PC» (el `.bat` y el juego no están firmados digitalmente), elige «Más información» y
   «Ejecutar de todas formas» solo si quieres continuar.

**Alternativa manual** (si prefieres no usar el `.bat`): abre `cmd` en la carpeta con los 6 archivos y ejecuta estas 3 órdenes.

```
copy /b DeepHaul_demo_95c7b7ae.zip.001+DeepHaul_demo_95c7b7ae.zip.002+DeepHaul_demo_95c7b7ae.zip.003+DeepHaul_demo_95c7b7ae.zip.004+DeepHaul_demo_95c7b7ae.zip.005 DeepHaul_demo_95c7b7ae.zip
certutil -hashfile DeepHaul_demo_95c7b7ae.zip SHA256
tar -xmf DeepHaul_demo_95c7b7ae.zip
```

La segunda orden muestra el SHA-256 del zip completo: debe ser el de la tabla de abajo. Si `tar` no existe en tu Windows, haz clic
derecho sobre el zip y «Extraer todo».

| Archivo | SHA-256 |
|---|---|
| `DeepHaul_demo_95c7b7ae.zip` (los 5 trozos juntos, 758 869 381 bytes) | `fba6e301c38225a1e87ff57f14d92301e0a04e9b9947e7831b0b397d556ea310` |
| `DeepHaul_demo_95c7b7ae.zip.001` | `005a589b7f9888db2bfd006fa13b393fcd3d51b9dbe22a746b551ba0cd5a3214` |
| `DeepHaul_demo_95c7b7ae.zip.002` | `6def65d4ce94a608f4671f5df4062aac03d32caa1118033b180b1cf7093cb0ae` |
| `DeepHaul_demo_95c7b7ae.zip.003` | `287ed60191b2ccc228c17ed51e0b4670caac632df89312a750458b02a329716c` |
| `DeepHaul_demo_95c7b7ae.zip.004` | `17a7d034a2ca62034c223557a6366a48577e41bbd1072626005691aa308e7395` |
| `DeepHaul_demo_95c7b7ae.zip.005` | `dfdff12c1c864dc3007c6fa7e04c5ac31253fc14443546999777f74483360b35` |
| `JUNTAR_Y_DESCOMPRIMIR.bat` | `6ed13f74363d730c4aedc101f8350d8d4e769a7b2cd8151f1afcc166eeb176e1` |

**Versiones anteriores:** la [v0.4](https://github.com/RumboTeam/deephaul-demo/releases/tag/v0.4-d1fb4aa3) (5 trozos y su propio
`JUNTAR_Y_DESCOMPRIMIR.bat`, con los SHA-256 en su página) y la v0.1, un solo archivo:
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
- Sonidos: generados con **ElevenLabs**.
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
