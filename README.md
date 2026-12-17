# ⏱️ FocusTimer — Cronómetro de Bloques Alternos (Trabajo / Pausa)

*Read this in English below.*

👉 **Usar la aplicación online aquí (Live Demo):** https://marinaga.github.io/Stopwatch/

Una aplicación web ligera, gratuita, multiidioma (**ES / EN / PT / FR**) y sin dependencias diseñada para medir jornadas de trabajo mediante bloques alternos de **Trabajo** y **Pausa**, con metas de concentración en tiempo real, racha continua teórica, filtrado inteligente de micro-pausas, gráficos interactivos ampliables y seguimiento histórico semanal y global.

---

## ✨ Funcionalidades principales

### 🎯 Medición, Racha Continua y Edición en Vivo
* **Contadores alternos independientes:** Alterna entre **Trabajo** y **Pausa** acumulando dos totales separados en pantalla.
* **Racha continua teórica:** Cuando hay pausas cortas ignoradas entre bloques de trabajo, el contador principal suma automáticamente los bloques anteriores unidos por esas micro-pausas para mostrar tu tiempo continuo real de concentración (mientras guarda cada tramo individual en el registro).
* **Atajos de teclado:**
  * `Espacio`: Inicia el cronómetro o alterna al instante entre Trabajo y Pausa.
  * `Enter`: Pausa o reanuda el tramo actual.
* **Edición y fusión inteligente de tramos:** Permite eliminar cualquier tramo accidental de hoy (`✕`). Si borras una pausa intermedia, los dos bloques de trabajo adyacentes se fusionan automáticamente en uno solo para no alterar tus récords de concentración.
* **Aviso de 90 minutos:** Al llegar a 90 minutos de racha continua de trabajo suena un aviso suave y aparece una alerta en pantalla (y en la mini ventana). <!-- CLAUDE -->
* **Mini Ventana Flotante (Picture-in-Picture):** Pulsando **🪟 Mini** (en Chrome o Edge) se abre una ventana compacta siempre visible encima de otras aplicaciones, mostrando tu racha activa, el tiempo total invertido en el día y el porcentaje de enfoque.
* **Indicador en pestaña:** El título del navegador se actualiza en tiempo real con el estado y el contador para verlo desde la barra de tareas, también con la mini ventana abierta. <!-- CLAUDE -->

<!-- CLAUDE -->
### 🛡️ Protección contra paradas
* **Sin paradas accidentales:** Los botones sueltan el foco tras el clic y se ignoran las teclas mantenidas y los atajos con `Ctrl`, `Alt` o `Cmd`.
* **Reanudación automática:** Si la página se recarga o se cierra con el reloj en marcha y vuelves en menos de 2 minutos, sigue contando solo. Si tardas más, queda en pausa.
* **Registro de paradas:** Anota la hora y el motivo cada vez que el reloj pasa de en marcha a detenido (guarda las últimas 100).

### 🎛️ Objetivo de Enfoque y Filtro de Micro-Pausas
* **Objetivo de Enfoque (%):** Define tu meta diaria (ej. `80%`). La aplicación calcula segundo a segundo cuánto tiempo continuo de **Trabajo** te falta para alcanzarla o cuánto **margen de Pausa** te puedes permitir sin bajar de tu objetivo.
* **Filtro inteligente de micro-pausas:** Configura una duración mínima en minutos (ej. `2 min`) y un límite máximo diario (ej. `5 uds`). Las primeras pausas cortas por debajo de ese umbral se marcan como *(ignorada)* y no restan enfoque; a partir del límite permitido, comienzan a contabilizarse con normalidad.

### 💾 Persistencia, CSV y Copias de Seguridad
* **Autoguardado automático:** Guarda cada segundo en `localStorage` todos los tiempos, tramos y preferencias, aunque recargues o cierres el navegador. Los tiempos de hoy solo se borran al confirmar el reinicio o al cerrar el día. <!-- CLAUDE -->
* **Cierre de jornada (`Cerrar Día`):** Archiva los totales reales del día en el historial semanal, guarda el detalle de cada tramo (hora de inicio, duración y pausas ignoradas) y deja el contador a cero. Con la opción **Descargar al cerrar (Sí / No)** baja además el CSV del día. <!-- CLAUDE -->
* **Recuperar un día (`↩`):** Desde la tabla semanal descarga el CSV detallado de cualquier día cerrado. De los días cerrados antes de esta función solo ofrece una reconstrucción aproximada a partir de sus totales. <!-- CLAUDE -->
* **Día de la sesión:** Al cerrar el día, los tiempos se guardan en el día en que empezó la sesión. Si es distinto de hoy, te avisa y puedes elegir entre ese día u hoy. <!-- CLAUDE -->
* **Mover un día (`📅`):** Desde la tabla semanal cambia un día cerrado a otra fecha (`AAAA-MM-DD`), con su detalle. Si la fecha de destino ya tiene datos, los suma. <!-- CLAUDE -->
* **Exportar / Importar CSV diario:** Descarga el desglose completo de tu jornada, incluido el bloque en curso, en `.csv` <!-- CLAUDE --> o sube un archivo previo para continuar desde ese punto. Al editar un CSV manualmente, basta con modificar la columna **Tiempo (`MM:SS.cc`)**; el sistema recalcula los segundos automáticamente.
* **Copia de Seguridad Completa (`.json`):** Exporta toda tu base de datos local (historial semanal, detalle de cada día, sesión en curso, registro de paradas y configuraciones) en un único archivo `.json` para migrar o restaurar todos tus datos en otro navegador o dispositivo. Al restaurar, los datos de la copia sustituyen a los que hubiera. <!-- CLAUDE -->

### 📊 Gráfica Combinada, Estadísticas e Historial
* **Panel de Hoy:** Muestra en vivo el **% de Enfoque**, el tiempo total invertido (Trabajo + Pausa) y el cálculo en directo hacia tu objetivo diario.
* **Gráfica interactiva ampliable (🪟):** En el panel **General**, visualiza tu evolución mediante líneas de **Trabajo** (eje izquierdo en horas), **Pausa** (horas), **% de Enfoque** (eje derecho), **asteriscos violetas (`*`)** para el total diario combinado (Trabajo + Pausa) y **barras azules** para el número de pausas. Incluye ventana emergente maximizable a pantalla completa con ajuste manual de escalas en los ejes y cortes limpios en días sin actividad.
* **Estadísticas Generales con filtros:** Métricas globales (% de enfoque, totales acumulados, media diaria de trabajo, bloque máximo y media de pausas) filtrables por **Todo el historial**, **Última semana** (7 días naturales), **Últimas 2 semanas** (14 días naturales), **Último mes**, **3 meses**, **6 meses**, **1 año** o un **Rango de fechas personalizado**.
* **Resumen Semanal histórico:**
  * Agrupa automáticamente los días cerrados de lunes a domingo con selector desplegable para consultar semanas anteriores.
  * **Importación masiva (`Importar CSVs`):** Permite seleccionar múltiples archivos diarios a la vez y extrae la fecha directamente del nombre (`YYYY-MM-DD`) para ubicarlos en su semana correspondiente.
  * **Registro manual y exportación:** Añade días anteriores a mano y exporta cualquier semana a CSV.
* **Soporte Multiidioma y Guía integrada:** Selector instantáneo en **Español**, **English**, **Português** y **Français**, con ventana emergente de **❓ Guía** rápida y página de documentación completa (`info.html`).

---

## 🚀 Uso e Instalación

No requiere servidores ni bases de datos:
1. Entra directamente en el enlace de GitHub Pages: https://marinaga.github.io/Stopwatch/ o ejecuta el archivo `index.html` en cualquier navegador moderno.
2. Todos los datos se almacenan de forma local y privada en el navegador de cada usuario. Para pasarlos a otro ordenador, usa la copia `.json`. <!-- CLAUDE -->
3. En la versión online, las horas de inicio se ajustan con la hora del propio servidor; sin conexión se usa la del ordenador. <!-- CLAUDE -->

---
---

# ⏱️ FocusTimer — Alternating Work & Break Stopwatch

👉 **Launch Live App here (GitHub Pages):** https://marinaga.github.io/Stopwatch/

A lightweight, free, multilingual (**ES / EN / PT / FR**), zero-dependency web application built to track workdays using alternating **Work** and **Break** intervals, featuring live focus targets, continuous focus streak tracking, smart micro-break filtering, expandable multi-axis charts, and weekly/global historical analytics.

---

## ✨ Key Features

### 🎯 Time Tracking, Focus Streak & Live Editing
* **Dual Independent Counters:** Seamlessly switch between **Work** and **Break** intervals while tracking separate cumulative totals.
* **Theoretical Continuous Focus Streak:** When short ignored breaks occur between work intervals, the main timer automatically sums preceding work blocks bridged by those micro-breaks so you can see your true uninterrupted focus streak (while recording individual splits in the log).
* **Keyboard Shortcuts:**
  * `Spacebar`: Starts the timer or toggles immediately between Work and Break.
  * `Enter`: Pauses or resumes the current interval.
* **Smart Deletion & Merging:** Remove any accidental split (`✕`). Deleting an intermediate break automatically merges surrounding work blocks into a single continuous session to preserve accurate focus records.
* **90-Minute Alert:** When your continuous work streak reaches 90 minutes, a soft sound plays and an on-screen alert appears (also in the mini window). <!-- CLAUDE -->
* **Floating Mini Window (Picture-in-Picture):** Click **🪟 Mini** (Chrome & Edge) to pop out an always-on-top mini timer displaying your active streak, total daily time invested, and live focus percentage.
* **Dynamic Tab Title:** Updates the browser tab title in real time so you can monitor your session from the taskbar, even while the mini window is open. <!-- CLAUDE -->

<!-- CLAUDE -->
### 🛡️ Stop Protection
* **No Accidental Stops:** Buttons drop focus after a click, and held keys and `Ctrl`, `Alt` or `Cmd` shortcuts are ignored.
* **Automatic Resume:** If the page is reloaded or closed while the timer is running and you return within 2 minutes, it keeps counting. Otherwise it stays paused.
* **Stop Log:** Records the time and reason every time the timer goes from running to stopped (keeps the last 100).

### 🎛️ Focus Target & Micro-Break Filtering
* **Daily Focus Target (%):** Set your target focus ratio (e.g., `80%`). Calculates in real time how much continuous **Work** time is needed to reach your goal or how much **Break buffer** remains before dropping below it.
* **Smart Micro-Break Filter:** Set a minimum break duration in minutes (e.g., `2 min`) and a daily allowance (e.g., `5`). Short breaks within the limit are marked as *(ignored)* and excluded from totals; once the daily cap is exceeded, subsequent short breaks are counted normally.

### 💾 Auto-Save, CSV & Full Backups
* **Automatic Persistence:** Saves active timers, split history, and settings to browser `localStorage` every second, across page reloads or accidental browser closures. Today's times are only cleared upon confirmed reset or closing the day. <!-- CLAUDE -->
* **Close Day (`Cerrar Día`):** Archives today's totals into your weekly history, stores every split in detail (start time, duration and ignored breaks) and resets the daily timer. With **Download on close (Yes / No)** it also downloads that day's CSV. <!-- CLAUDE -->
* **Recover a Day (`↩`):** Download the detailed CSV of any closed day from the weekly table. For days closed before this feature, only an approximate reconstruction from their totals is available. <!-- CLAUDE -->
* **Session Day:** When you close the day, the times are saved under the day the session started. If that is not today, you get a prompt to choose between that day and today. <!-- CLAUDE -->
* **Move a Day (`📅`):** From the weekly table, change a closed day to another date (`AAAA-MM-DD`), keeping its detail. If the target date already has data, they are added together. <!-- CLAUDE -->
* **Daily CSV Export / Import:** Export your daily breakdown, including the block in progress, to `.csv` <!-- CLAUDE --> or upload a previous file to resume tracking. When editing a CSV manually, you only need to update the **Time (`MM:SS.cc`)** column—seconds are recalculated automatically.
* **Full Backup & Restore (`.json`):** Export your entire local database (weekly history, daily detail, active session, stop log, and settings) into a single `.json` file to migrate or restore everything across browsers and devices. Restoring replaces the existing data with the backup's. <!-- CLAUDE -->

### 📊 Multi-Axis Charts, Analytics & History
* **Today's Panel:** Displays live **Focus Ratio (%)**, total time invested (Work + Break), and real-time progress toward your daily goal.
* **Expandable Interactive Chart (🪟):** Inside the **Global** panel, track your progress with lines for **Work** (left axis in hours), **Break** (hours), **Focus %** (right axis), **purple asterisks (`*`)** for daily combined totals (Work + Break), and **blue bars** for break counts. Pop it out into a resizable full-screen window with custom Y-axis scale controls and clean gaps on inactive calendar days.
* **Filterable Global Statistics:** Tracks overall focus percentage, cumulative totals, daily work average, longest uninterrupted work block, and daily break average. Filter by **All time**, **Last week** (7 calendar days), **Last 2 weeks** (14 calendar days), **Last month**, **3 months**, **6 months**, **1 year**, or a **Custom date range**.
* **Weekly History & Bulk Import:**
  * Automatically organizes closed workdays into Monday–Sunday weeks with a dropdown selector to browse past weeks.
  * **Bulk CSV Import (`Importar CSVs`):** Select multiple daily `.csv` files at once; the app automatically parses the `YYYY-MM-DD` date from each filename and assigns it to the right week.
  * **Manual Entry & Weekly Export:** Add past records manually and export any weekly summary to CSV.
  * **Multilingual UI & Built-in Guide:** Instant language switcher (**Español**, **English**, **Português**, **Français**) with a quick **❓ Help** modal and full documentation page (`info.html`).

---

## 🚀 Getting Started

No backend or installation required:
1. Open the live GitHub Pages link: https://marinaga.github.io/Stopwatch/ or open `index.html` locally in any modern web browser.
2. All tracking data remains 100% private inside each user's local browser storage. To move it to another computer, use the `.json` backup. <!-- CLAUDE -->
3. In the online version, start times are adjusted using the server's clock; offline, the computer's clock is used. <!-- CLAUDE -->
