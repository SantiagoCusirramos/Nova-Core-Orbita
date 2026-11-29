# ROADMAP: Nova Core Órbita

Esta guía sirve para retomar el proyecto en el futuro. Está escrita en español; el [README](README.md) está en inglés y explica cómo instalarlo y jugarlo.

**Estado (29/11/2026):** ✅ **terminado**. Es la versión que se presentó en el **NASA International Space Apps Challenge 2026** (Arequipa), con el feedback de los mentores incorporado. No hay trabajo en curso.

---

## 1. Contexto

- **Qué es:** una experiencia de VR para Meta Quest 2 a bordo de la ISS. Hay una falla de energía y el jugador hace dos misiones:
  1. Cambiar el módulo de energía con el brazo robótico.
  2. Reparar un panel solar en una caminata espacial (EVA) con mochila de propulsores.
- **Fechas:** del 05/11/2026 al 16/11/2026, en 22 commits.
- **Equipo:** cinco personas (ver *Team* en el README). Santiago se encargó de la VR: el rig, la locomoción y el confort.
- **Stack:**
  - Unity **6000.6.7f1** con URP 17, C# y OpenXR.
  - Input System y glTFast.
  - Git LFS para los modelos, las texturas y el video.
- **Decisión clave:** no se usa el XR Interaction Toolkit (XRI). La interacción es propia (`Assets/Game/Scripts/Interaction/Nova*`), sobre `InputDevices` y OpenXR.
- **Escenas:** se generan desde código con el menú **Nova Core → BUILD** (`Assets/Editor/BuildIssScenes.cs`). Si se edita una escena a mano, el próximo BUILD borra esos cambios.

### Qué documento usar

| Documento | Vigencia |
|---|---|
| `README.md` | **Fuente de verdad** del estado final: funcionalidades, controles, flujo y estructura |
| `contexto-proyecto/Nasa_SpaceApps_Documentacion.pdf` | Especificación oficial v1.1: requisitos RF/RNF y matriz de pruebas P01–P16 |
| `contexto-proyecto/TAREAS_PENDIENTES.md`, `ESTADO_ACTUAL_Y_TAREAS.md`, `HANDOFF.md` y `contexto_*.md` | **Históricos**, del 10 al 15/11. Dicen que "la interacción no existe" y que "no hay misiones", pero después se implementó todo eso. Sirven para entender las decisiones, no como lista de tareas |

---

## 2. Limitaciones conocidas

- **No hay pruebas automáticas.** `Assets/Game/Tests/MissionDebugTester.cs` es una herramienta manual del editor.
- **Rendimiento en Quest sin medir:** draw calls, texturas ASTC y perfil URP móvil, que eran las tareas OPT-01 a OPT-04 del backlog viejo.
- **Faltan créditos en el README:** las fuentes del modelo de la ISS, las herramientas y el astronauta dicen `[add source]`.
- **Código heredado:** algunas partes ya no se usan, pero siguen en el repo.
  - `Assets/Game/Scenes/MissionVR.unity` es la estación procedural vieja y no está en Build Settings.
  - `AgentScripts/FixProject.cs` está fuera de `Assets/`, así que Unity no lo compila.
  - `Assets/TutorialInfo/` es la plantilla de bienvenida de URP.
- **Comentarios con mojibake** (tildes rotas) en `SpaceStationPlayerController.cs`.
- **Solo funciona en Windows con el editor.** En Linux falta probar Unity Hub y Git LFS, que hoy no está instalado en la máquina de Santi.

---

## 3. Próximos pasos

### Fase 0: portafolio (lo único pendiente "de verdad")
- [ ] Grabar un video de 1 a 2 minutos o un GIF del recorrido: tutorial, módulos, brazo robótico y EVA.
- [ ] Sacar capturas de los 5 módulos y de la EVA, y agregarlas al README.
- [ ] Publicar el APK como *release* en GitHub, si el tamaño lo permite.
- [ ] Completar las fuentes `[add source]` de los créditos.

### Fase 1: limpieza (rápida, sin cambiar el juego)
- [ ] Borrar `MissionVR.unity`, `AgentScripts/` y `Assets/TutorialInfo/`. Antes, abrir el proyecto y confirmar que nada los referencia.
- [ ] Corregir el mojibake de los comentarios.
- [ ] Mover los documentos históricos de `contexto-proyecto/` a `contexto-proyecto/historico/`.

### Fase 2: calidad en Quest
- [ ] Hacer un build en el Quest 2 y medir los FPS: el objetivo es 72 Hz estables.
- [ ] Usar un perfil URP móvil (sin HDR, MSAA 4×) y texturas ASTC 6×6 en Android.
- [ ] Medir los draw calls con el Frame Debugger y confirmar Single Pass Instanced.
- [ ] Recorrer la matriz de pruebas P01–P16 del PDF y anotar el resultado de cada una.

### Fase 3: pruebas automáticas
- [ ] Agregar pruebas con Unity Test Framework (modo Edit) para `MissionManager`: orden de los objetivos, eventos que se disparan una sola vez y `ResetMission()`.
- [ ] Agregar pruebas de `MissionScore`: puntaje, bonus de velocidad y rango S/A/B/C.

---

## 4. Futuras implementaciones (v2)

| Idea | Nota |
|---|---|
| **Hand tracking** real del Quest | Hoy solo hay perfiles de entrada; habría que activar el tracking de manos de OpenXR |
| **Háptica** en los mandos | Al agarrar, chocar o usar herramientas |
| **Más misiones** | Por ejemplo, una fuga de aire o el atraque de una nave de carga. El `MissionManager` ya soporta definirlas como ScriptableObject |
| **Canadarm2 animado** | Hay que separar la geometría del modelo (en Blender) |
| **Modo multijugador** | Un astronauta adentro y otro en la EVA, coordinándose |
| **Versión de escritorio o WebGL** | Para mostrarla en el portafolio sin visor, ya que existe el modo con teclado y mouse |
| **Datos reales de la ISS** | Posición orbital en vivo desde una API pública para la vista de la Cúpula |

---

## 5. Cómo retomarlo

1. Instalar Git LFS y clonar el repo con `git lfs pull` (detalle en el README).
2. Abrir el proyecto con Unity **6000.6.7f1**.
3. Ejecutar los menús **Nova Core → Importar TMP Essentials** y **Nova Core → BUILD Interiores ISS**.
4. Abrir `Assets/Game/Scenes/ISS/00_Tutorial.unity` y darle Play.
5. Tomar la siguiente tarea de la sección 3.
