# API Hooking - KeyLogger & Mouse Logger

## Descripción

Implementación de un keylogger combinado con un mouse logger usando **Windows Hooks API** (`SetWindowsHookExW`). Captura las teclas presionadas por el usuario y los clicks del mouse, incluyendo las coordenadas y la ventana activa en el momento del click.

---

## Técnicas utilizadas

- **WH_KEYBOARD_LL** — Hook de teclado de bajo nivel para capturar todas las teclas del sistema
- **WH_MOUSE_LL** — Hook de mouse de bajo nivel para capturar clicks del mouse
- **SetWindowsHookExW** — API de Windows para instalar hooks globales del sistema
- **CallNextHookEx** — Pasa el evento al siguiente hook en la cadena para no interrumpir el flujo normal
- **Message Loop** — Mantiene el thread activo para recibir eventos del sistema

---

## Funcionamiento

### Teclado

- Captura todas las teclas presionadas por el usuario
- Acumula los caracteres en un buffer hasta que el usuario presiona **Enter**
- Maneja correctamente **CapsLock** y **Shift** para distinguir mayúsculas y minúsculas
- Soporta **Backspace** para borrar el último caracter del buffer
- Ignora teclas modificadoras (Shift, Control, Alt)

### Mouse

- Captura clicks izquierdo, derecho y central del mouse
- Registra las coordenadas X e Y del click en píxeles
- Obtiene el título de la ventana activa en el momento del click usando `GetForegroundWindow`

---

## Flujo del programa

```
main()
  └── CreateThread → KeyLogger()
        ├── SetWindowsHookExW(WH_KEYBOARD_LL) → HookCallBack()
        ├── SetWindowsHookExW(WH_MOUSE_LL)    → MouseCallBack()
        └── GetMessageW() → Message Loop (20 segundos)

HookCallBack()
  ├── VK_RETURN  → imprime buffer acumulado y lo resetea
  ├── VK_BACK    → borra el último caracter
  ├── Modificadoras → ignora
  └── Otras teclas → convierte vkCode a caracter con ToUnicode y acumula

MouseCallBack()
  ├── WM_LBUTTONDOWN → imprime coordenadas y ventana activa
  ├── WM_RBUTTONDOWN → imprime coordenadas y ventana activa
  └── WM_MBUTTONDOWN → imprime coordenadas y ventana activa
```

---

## APIs utilizadas

| API | Descripción |
|---|---|
| `SetWindowsHookExW` | Instala el hook en el sistema |
| `CallNextHookEx` | Pasa el evento al siguiente hook |
| `UnhookWindowsHookEx` | Desinstala el hook |
| `GetMessageW` | Message loop para recibir eventos |
| `GetKeyboardState` | Obtiene el estado actual de todas las teclas |
| `GetAsyncKeyState` | Lee el estado de Shift directamente del hardware |
| `GetKeyState` | Lee el estado toggle de CapsLock |
| `ToUnicode` | Convierte vkCode al caracter real considerando modificadoras |
| `GetForegroundWindow` | Obtiene la ventana activa actual |
| `GetWindowTextA` | Obtiene el título de una ventana |

---

## Parámetros

| Define | Valor | Descripción |
|---|---|---|
| `MONITOR_TIME` | 20000 ms | Tiempo de monitoreo (20 segundos) |

---

## Output de ejemplo

```
Click en X: 960 Y: 540 - Ventana: Google Chrome
Click en X: 1200 Y: 300 - Ventana: Bloc de notas
Input capturado: Password123
```

---

## Notas

- El programa monitorea durante **20 segundos** y luego se detiene
- Ambos hooks corren en el **mismo thread** con un único message loop
- Diseñado con fines educativos en el contexto del curso **MalDev Academy**
