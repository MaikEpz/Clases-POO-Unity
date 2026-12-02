# Introducción a Unity: Jerarquía, Canvas (UI) y Script Básico

Guía paso a paso para la clase introductoria sobre cómo funciona **Unity**, cómo se organiza la **Jerarquía (Hierarchy)**, cómo crear un **Canvas** con textos de interfaz (**TextMeshPro**) y cómo integrar un **script básico** en un `GameObject`.

---

## 1. Conceptos básicos de Unity

Antes de crear elementos, es importante entender las 4 ventanas principales del editor:

- **Hierarchy (Jerarquía):** Lista todos los objetos (`GameObject`) que existen actualmente en la escena abierta.
- **Scene / Game:**
  - **Scene:** Vista de edición donde mueves y acomodas objetos.
  - **Game:** Lo que realmente verá el jugador al presionar **Play**.
- **Inspector:** Muestra los **Componentes** del `GameObject` seleccionado (por ejemplo: `Transform`, `Sprite Renderer`, `Canvas`, o tus propios **Scripts**). Todo en Unity funciona agregando componentes a objetos.
- **Project:** Contiene los archivos del proyecto (escenas, scripts, sprites, etc. dentro de `Assets/`).
- **Console:** Muestra mensajes, advertencias y errores (como los `Debug.Log(...)` de tus scripts).

---

## 2. Estructura objetivo de la Jerarquía

Al finalizar la práctica, la ventana **Hierarchy** de la escena deberá verse así:

```text
SampleScene
├── Main Camera
├── UI
│   ├── TextoJugador
│   ├── TextoEnemigo
│   └── TextoLog
├── EventSystem
├── Jugador
└── Enemigo
```

---

## 3. Cómo crear cada elemento de la Jerarquía

### A. `Main Camera`
Viene creada por defecto en la escena 2D. Es el objeto encargado de renderizar lo que aparece en la vista **Game** (incluye los componentes `Camera`, `Audio Listener` y `Universal Additional Camera Data`).

---

### B. Crear el Canvas (`UI`) y el `EventSystem`

1. Haz clic derecho en un espacio vacío de la **Hierarchy** → **UI** → **Canvas**.
   - Si Unity te muestra una ventana emergente de **TMP Importer**, haz clic en **Import TMP Essentials** para habilitar los textos con TextMeshPro.
   - Al crear el Canvas, Unity crea automáticamente otro objeto llamado **`EventSystem`** en la raíz de la Jerarquía. **No lo borres**: se encarga de detectar clics, teclado y eventos sobre la interfaz.
2. Selecciona el objeto `Canvas` recién creado y renómbralo a **`UI`** (clic derecho → *Rename* o tecla `F2`).
3. En el **Inspector** de `UI`, puedes revisar sus componentes principales:
   - **Rect Transform:** Posición y tamaño dentro de la interfaz.
   - **Canvas:** Define cómo se dibuja la UI (por defecto *Screen Space - Overlay*).
   - **Canvas Scaler:** Recomendado cambiar `UI Scale Mode` a **Scale With Screen Size** (por ejemplo, `1920 x 1080`) para que la interfaz se adapte a distintas resoluciones.
   - **Graphic Raycaster:** Permite que el Canvas detecte clics del mouse/táctil.

---

### C. Crear los textos dentro de `UI`

Todos los textos deben quedar como **hijos** del objeto `UI`:

1. Haz clic derecho sobre **`UI`** → **UI** → **Text - TextMeshPro**.
2. Renombra el objeto creado a **`TextoJugador`**.
3. Repite el mismo proceso dos veces más (clic derecho sobre **`UI`** → **UI** → **Text - TextMeshPro**) para crear:
   - **`TextoEnemigo`**
   - **`TextoLog`**
4. Selecciona cada uno y, usando la herramienta **Rect Tool (`T`)** o el **Rect Transform** en el Inspector, ubícalos en la pantalla dentro del Canvas (por ejemplo: `TextoJugador` a la izquierda, `TextoEnemigo` a la derecha y `TextoLog` en la parte inferior o superior).
5. En el componente **TextMeshPro - Text (UI)** de cada uno puedes cambiar el texto inicial, tamaño de fuente y alineación para previsualizar cómo se verá en la pestaña **Game**.

---

### D. Crear los objetos 2D (`Jugador` y `Enemigo`)

Estos objetos representan entidades dentro del mundo 2D (fuera del Canvas `UI`):

1. Haz clic derecho en un espacio vacío de la **Hierarchy** → **2D Object** → **Sprites** → **Square** (o cualquier otra forma básica, o **Create Empty** + **Add Component → Sprite Renderer**).
2. Renómbralo a **`Jugador`**.
3. Repite el paso anterior para crear otro objeto y renómbralo a **`Enemigo`**.
4. Separa sus posiciones en la vista **Scene** (por ejemplo, `Jugador` a la izquierda con `Position X = -4` y `Enemigo` a la derecha con `Position X = 4`) y cambia la propiedad **Color** en su componente **Sprite Renderer** para distinguirlos visualmente.

> **Nota:** Recuerda guardar la escena con `Ctrl + S` para que los cambios en la Jerarquía queden guardados en `Assets/Scenes/SampleScene.unity`.

---

## 4. Crear e integrar un script básico (no funcional)

El objetivo de este paso es entender **cómo se conecta un archivo C# con un `GameObject`** en Unity y cuál es el ciclo de vida básico de `MonoBehaviour`.

### Paso 1: Crear el script
1. En la ventana **Project**, entra a la carpeta `Assets/` y crea una carpeta llamada `Scripts` (si no existe).
2. Dentro de `Assets/Scripts`, haz clic derecho → **Create** → **Scripting** → **MonoBehaviour Script** (o **C# Script**).
3. Nómbralo **`ScriptBasico`** (importante: el nombre del archivo debe coincidir exactamente con el nombre de la `class` en C#).

### Paso 2: Código de ejemplo (estructura básica)
Ábrelo en tu editor de código y deja una estructura simple sin lógica de juego, solo para probar cómo ejecuta Unity sus métodos:

```csharp
using UnityEngine;

public class ScriptBasico : MonoBehaviour
{
    // Se ejecuta una sola vez cuando inicia la escena (al dar Play)
    void Start()
    {
        Debug.Log("¡Hola Unity! El script se ejecutó en Start().");
    }

    // Se ejecuta automáticamente en cada frame mientras el juego está activo
    void Update()
    {
        // Aquí irá lógica que necesite revisarse continuamente (por ejemplo, inputs)
    }
}
```

### Paso 3: Integrar el script en la escena
Un script guardado en la carpeta `Assets/Scripts` **no hace nada por sí solo** hasta que se asigna como componente a un `GameObject` de la **Hierarchy**:

1. Crea un objeto vacío en la raíz de la Jerarquía: clic derecho en **Hierarchy** → **Create Empty** y llámalo, por ejemplo, **`Controlador`** (o también puedes probar asignándolo directamente a `Jugador`).
2. Selecciona ese objeto en la **Hierarchy**.
3. Arrastra el archivo `ScriptBasico.cs` desde **Project** hacia el **Inspector** del objeto (o haz clic en **Add Component** y busca `ScriptBasico`).
4. Presiona el botón **Play** en la parte superior del editor.
5. Abre la ventana **Console** (`Window -> General -> Console` o `Ctrl + Shift + C`) y verifica que aparezca el mensaje:
   `¡Hola Unity! El script se ejecutó en Start().`
6. Presiona **Play** nuevamente para detener la ejecución antes de seguir editando la escena.
