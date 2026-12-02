# Introducción a Unity: Jerarquía, Canvas (UI) y Script Básico

Guía paso a paso para la clase introductoria sobre cómo funciona **Unity**, cómo se organiza la **Jerarquía (Hierarchy)**, cómo crear un **Canvas** con elementos de interfaz (**TextMeshPro** y **Botones**) y cómo integrar una versión **básica y no funcional** del script `BattleManager` usando `[SerializeField]`.

---

## 1. Conceptos básicos de Unity

Antes de crear elementos, es importante ubicar las ventanas principales del editor:

- **Hierarchy (Jerarquía):** Lista todos los objetos (`GameObject`) que existen en la escena abierta.
- **Scene / Game:**
  - **Scene:** Vista de edición donde mueves y acomodas objetos.
  - **Game:** Lo que verá el usuario al presionar **Play**.
- **Inspector:** Muestra los **Componentes** del `GameObject` seleccionado (por ejemplo: `Transform`, `Sprite Renderer`, `Canvas` o tus propios **Scripts**). Todo en Unity funciona agregando componentes a objetos.
- **Project:** Contiene los archivos del proyecto dentro de `Assets/`.
- **Console:** Muestra mensajes, advertencias y errores (como los `Debug.Log(...)`).

---

## 2. Estructura objetivo de la Jerarquía

Al finalizar la práctica, la ventana **Hierarchy** de la escena deberá verse así:

```text
SampleScene
├── Main Camera
├── UI
│   ├── TextoJugador
│   ├── TextoEnemigo
│   ├── TextoLog
│   ├── BtnAtacar
│   └── BtnHabilidad
├── EventSystem
├── Jugador
├── Enemigo
└── BattleManager
```

---

## 3. Cómo crear cada elemento de la Jerarquía

### A. `Main Camera`
Viene creada por defecto en la escena 2D. Es la cámara encargada de renderizar lo que aparece en la pestaña **Game** (incluye `Camera`, `Audio Listener` y `Universal Additional Camera Data`).

---

### B. Crear el Canvas (`UI`) y el `EventSystem`

1. Haz clic derecho en un espacio vacío de la **Hierarchy** → **UI** → **Canvas**.
   - Si aparece la ventana **TMP Importer**, haz clic en **Import TMP Essentials** para habilitar TextMeshPro.
   - Al crear el Canvas, Unity genera automáticamente el objeto **`EventSystem`**. **No lo borres**: es necesario para detectar clics e interacción con botones y UI.
2. Renombra el `Canvas` a **`UI`** (clic derecho → *Rename* o tecla `F2`).
3. En el **Inspector** de `UI`, revisa sus componentes:
   - **Rect Transform:** Posición y tamaño del lienzo.
   - **Canvas:** Define cómo se dibuja la interfaz (*Screen Space - Overlay* por defecto).
   - **Canvas Scaler:** Cambia `UI Scale Mode` a **Scale With Screen Size** (por ejemplo, `1920 x 1080`) para que la UI se adapte a distintas resoluciones.
   - **Graphic Raycaster:** Permite detectar clics sobre los elementos de la UI.

---

### C. Crear los textos y botones dentro de `UI`

Todos estos elementos deben quedar como **hijos** del objeto `UI`:

1. **Textos (`Text - TextMeshPro`):**
   - Haz clic derecho sobre **`UI`** → **UI** → **Text - TextMeshPro**.
   - Renombra el objeto a **`TextoJugador`**.
   - Repite el proceso dos veces más para crear **`TextoEnemigo`** y **`TextoLog`**.
2. **Botones (`Button - TextMeshPro`):**
   - Haz clic derecho sobre **`UI`** → **UI** → **Button - TextMeshPro**.
   - Renombra el objeto a **`BtnAtacar`** (y cambia el texto de su hijo `Text (TMP)` a `"Atacar"`).
   - Repite el proceso para crear **`BtnHabilidad`** (cambiando su texto a `"Habilidad"`).
3. Usa la herramienta **Rect Tool (`T`)** o el **Rect Transform** en el Inspector para acomodar los textos y botones dentro del Canvas sin que se superpongan.

---

### D. Crear los objetos 2D (`Jugador` y `Enemigo`)

Estos objetos representan entidades en el mundo 2D (en la raíz de la Jerarquía, fuera de `UI`):

1. Haz clic derecho en un espacio vacío de la **Hierarchy** → **2D Object** → **Sprites** → **Square** (o **Create Empty** + **Add Component → Sprite Renderer**).
2. Renómbralo a **`Jugador`**.
3. Repite el paso para crear **`Enemigo`**.
4. Separa sus posiciones en la vista **Scene** (por ejemplo, `Jugador` en `X = -4` y `Enemigo` en `X = 4`) y cambia la propiedad **Color** de su `Sprite Renderer` para distinguirlos.

---

### E. Crear el objeto `BattleManager`

1. Haz clic derecho en un espacio vacío de la **Hierarchy** → **Create Empty**.
2. Renómbralo a **`BattleManager`**.
   - Este objeto vacío servirá como contenedor para nuestro script principal.

> **Nota:** Guarda la escena con `Ctrl + S` para conservar los cambios en `Assets/Scenes/SampleScene.unity`.

---

## 4. Crear e integrar el script básico `BattleManager` (no funcional)

El objetivo de esta parte es aprender:
- Cómo crear un script `MonoBehaviour`.
- Cómo funciona `[SerializeField]` para conectar objetos de la escena desde el **Inspector**.
- Cuál es el ciclo básico `Start()` y `Update()`.

### Paso 1: Crear el script
1. En la ventana **Project**, dentro de `Assets/`, crea la carpeta `Scripts` (si no existe).
2. Dentro de `Assets/Scripts`, haz clic derecho → **Create** → **Scripting** → **MonoBehaviour Script** (o **C# Script**).
3. Nómbralo exactamente **`BattleManager`** (el nombre del archivo debe coincidir con el nombre de la clase).

### Paso 2: Estructura básica con `[SerializeField]`
Abre `BattleManager.cs` y deja únicamente las referencias serializables y los métodos base de Unity (sin lógica de combate ni clases adicionales por ahora):

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;

public class BattleManager : MonoBehaviour
{
    [Header("Referencias de UI")]
    [SerializeField] private TMP_Text textoJugador;
    [SerializeField] private TMP_Text textoEnemigo;
    [SerializeField] private TMP_Text textoLog;
    [SerializeField] private Button btnAtacar;
    [SerializeField] private Button btnHabilidad;

    [Header("Sprites en escena (opcional)")]
    [SerializeField] private SpriteRenderer spriteJugador;
    [SerializeField] private SpriteRenderer spriteEnemigo;

    private void Start()
    {
        // Se ejecuta una sola vez cuando inicia la escena (al dar Play)
        Debug.Log("BattleManager iniciado correctamente.");
    }

    private void Update()
    {
        // Se ejecuta en cada frame mientras el juego está corriendo
    }
}
```

#### ¿Para qué sirve `[SerializeField]` y `[Header(...)]`?
- **`[SerializeField]`:** Permite que una variable `private` aparezca visible en el **Inspector** de Unity. Así protegemos el acceso desde otros scripts (encapsulamiento), pero podemos asignar referencias visuales arrastrando objetos desde la Jerarquía.
- **`[Header("...")]`:** Agrega un título separador en el Inspector para mantener ordenadas las variables.

### Paso 3: Conectar el script y sus referencias en Unity
1. Selecciona el objeto **`BattleManager`** en la **Hierarchy**.
2. Arrastra el script `BattleManager.cs` desde **Project** hacia el **Inspector** del objeto (o haz clic en **Add Component** → `BattleManager`).
3. En el **Inspector** del componente `BattleManager`, arrastra desde la **Hierarchy** cada objeto hacia su campo correspondiente:
   - `TextoJugador` → **Texto Jugador**
   - `TextoEnemigo` → **Texto Enemigo**
   - `TextoLog` → **Texto Log**
   - `BtnAtacar` → **Btn Atacar**
   - `BtnHabilidad` → **Btn Habilidad**
   - `Jugador` → **Sprite Jugador**
   - `Enemigo` → **Sprite Enemigo**
4. Presiona el botón **Play** en la parte superior del editor y abre la ventana **Console** (`Ctrl + Shift + C`) para confirmar que aparece el mensaje de `Start()`.
5. Presiona **Play** nuevamente para detener la ejecución.
