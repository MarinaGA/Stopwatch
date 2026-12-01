# ⏱️ FocusTimer — Cronómetro de Bloques Alternos (Trabajo / Pausa)

*Read this in English below.*

👉 **Usar la aplicación online aquí (Live Demo):** https://marinaga.github.io/Stopwatch/

Una aplicación web ligera, gratuita y sin dependencias diseñada para medir jornadas de trabajo mediante bloques alternos de **Trabajo** y **Pausa**, con métricas en tiempo real, metas de concentración, filtrado inteligente de pausas, ventana flotante y seguimiento histórico semanal y global.

---

## ✨ Funcionalidades principales

### 🎯 Medición, Atajos y Edición en Vivo
* **Contadores alternos independientes:** Alterna entre **Trabajo** y **Pausa** acumulando dos totales separados en pantalla.
* **Atajos de teclado:**
  * `Espacio`: Inicia el cronómetro o alterna al instante entre Trabajo y Pausa.
  * `Enter`: Pausa o reanuda el tramo actual.
* **Edición y fusión inteligente de tramos:** Permite eliminar cualquier tramo accidental de hoy (`✕`). Si borras una pausa intermedia, los dos bloques de trabajo adyacentes se fusionan automáticamente en uno solo para no alterar tus récords de concentración.
* **Mini Ventana Flotante (Picture-in-Picture):** Pulsando **🪟 Mini** (en Chrome o Edge) se abre una ventana compacta siempre visible encima de otras aplicaciones, mostrando el tramo actual, el tiempo total invertido en el día y el porcentaje de enfoque.
* **Indicador en pestaña:** El título del navegador se actualiza en tiempo real con el estado y el contador.

### 🎛️ Objetivo de Enfoque y Filtro de Pausas Cortas
* **Objetivo de Enfoque (%):** Define tu meta diaria (ej. `80%`). La aplicación calcula segundo a segundo cuánto tiempo continuo de **Trabajo** te falta para alcanzarla o cuánto **margen de Pausa** te puedes permitir sin bajar de tu objetivo.
* **Filtro de micro-pausas:** Configura una duración mínima en minutos (ej. `2 min`) y un límite máximo diario (ej. `10 uds`). Las primeras pausas cortas por debajo de ese umbral se perdonan y no restan enfoque; a partir del máximo permitido, comienzan a contabilizarse con normalidad.

### 💾 Persistencia, CSV y Copias de Seguridad
* **Autoguardado automático:** Utiliza `localStorage` para conservar todos los tiempos, tramos y preferencias aunque recargues o cierres el navegador.
* **Exportar / Importar CSV diario:** Descarga el desglose completo de tu jornada en `.csv` o sube un archivo previo para continuar desde ese punto. Al editar un CSV manualmente, basta con modificar la columna **Tiempo (`MM:SS.cc`)**; el sistema recalcula los segundos automáticamente.
* **Copia de Seguridad Completa (`.json`):** Exporta toda tu base de datos local (historial semanal, sesión en curso y configuraciones) en un único archivo `.json` para migrar o restaurar todos tus datos en otro navegador o dispositivo.

### 📊 Estadísticas en Tiempo Real e Histórico
* **Panel de Hoy:** Muestra en vivo el **% de Enfoque**, el tiempo total invertido (Trabajo + Pausa) y el cálculo hacia tu objetivo diario.
* **Estadísticas Generales con filtros:** Panel lateral con métricas globales (% de enfoque, totales acumulados, media diaria de trabajo, bloque máximo y media de pausas) filtrables por **Todo el historial**, **Última semana**, **Últimas 2 semanas**, **Último mes**, **3 meses**, **6 meses**, **1 año** o un **Rango de fechas personalizado**.
* **Resumen Semanal histórico:**
  * Agrupa los días cerrados de lunes a domingo con selector desplegable para consultar semanas anteriores.
  * **Importación masiva (`Importar CSVs`):** Permite seleccionar múltiples archivos diarios a la vez y extrae la fecha directamente del nombre (`YYYY-MM-DD`) para ubicarlos en su semana correspondiente.
  * **Registro manual y exportación:** Añade días anteriores a mano y exporta cualquier semana a CSV.
* **Guía integrada:** Incluye un botón **❓ Guía / Help** con resumen rápido bilingüe y enlace a la documentación completa (`info.html`).

---

## 🚀 Uso e Instalación

No requiere servidores ni bases de datos:
1. Entra directamente en el enlace de GitHub Pages: https://marinaga.github.io/Stopwatch/ o ejecuta el archivo `index.html` en cualquier navegador moderno.
2. Todos los datos se almacenan de forma local y privada en el navegador de cada usuario.

---
---

# ⏱️ FocusTimer — Alternating Work & Break Stopwatch

👉 **Launch Live App here (GitHub Pages):** https://marinaga.github.io/Stopwatch/

A lightweight, zero-dependency web application built to track work sessions using alternating **Work** and **Break** intervals, featuring live productivity targets, smart micro-break filtering, a floating Picture-in-Picture mini window, and weekly/global historical analytics.

---

## ✨ Key Features

### 🎯 Time Tracking, Shortcuts & Live Editing
* **Dual Independent Counters:** Seamlessly switch between **Work** and **Break** intervals while tracking separate cumulative totals.
* **Keyboard Shortcuts:**
  * `Spacebar`: Starts the timer or toggles immediately between Work and Break.
  * `Enter`: Pauses or resumes the current interval.
* **Smart Interval Deletion & Merging:** Delete any accidental split (`✕`). Removing an intermediate break automatically merges the two surrounding work blocks into a single continuous session to preserve accurate focus records.
* **Floating Mini Window (Picture-in-Picture):** Click **🪟 Mini** (Chrome & Edge) to pop out an always-on-top mini timer displaying the active split, total daily time invested, and live focus percentage.
* **Dynamic Tab Title:** Updates the browser tab title in real time so you can monitor your session from the taskbar.

### 🎛️ Focus Target & Micro-Break Filtering
* **Daily Focus Target (%):** Set your target focus ratio (e.g., `80%`). Calculates in real time how much continuous **Work** time is needed to reach your goal, or how much **Break buffer** you have left before dropping below it.
* **Smart Micro-Break Filter:** Set a minimum break threshold in minutes (e.g., `2 min`) and a daily allowance (e.g., `10`). Short breaks within the limit are forgiven and excluded from totals; once the daily cap is exceeded, subsequent short breaks are counted normally.

### 💾 Auto-Save, CSV & Full Backups
* **Automatic Persistence:** Uses browser `localStorage` to preserve active timers, split history, and settings across page reloads or accidental browser closures.
* **Daily CSV Export / Import:** Export your daily breakdown to `.csv` or upload a previous file to resume tracking. When editing a CSV manually, you only need to update the **Time (`MM:SS.cc`)** column—seconds are recalculated automatically.
* **Full Backup & Restore (`.json`):** Export your entire local database (weekly history, active session, and filter settings) into a single `.json` file to migrate or restore everything across browsers and devices.

### 📊 Live & Historical Analytics
* **Today's Panel:** Displays live **Focus Ratio (%)**, total time invested (Work + Break), and progress toward your daily goal.
* **Filterable Global Statistics:** Tracks overall focus percentage, cumulative totals, daily work average, longest uninterrupted work block, and daily break average. Filter by **All time**, **Last week**, **Last 2 weeks**, **Last month**, **3 months**, **6 months**, **1 year**, or a **Custom date range**.
* **Weekly History & Bulk Import:**
  * Organizes closed workdays into Monday–Sunday weeks with a dropdown selector to browse past weeks.
  * **Bulk CSV Import (`Importar CSVs`):** Select multiple daily `.csv` files at once; the app automatically parses the `YYYY-MM-DD` date from each filename and assigns it to the right week.
  * **Manual Entry & Weekly Export:** Add past records manually and export any weekly summary to CSV.
* **Built-in Guide:** Includes a **❓ Guía / Help** modal with a bilingual quick reference and a link to the full documentation page (`info.html`).

---

## 🚀 Getting Started

No backend or installation required:
1. Open the live GitHub Pages link: https://marinaga.github.io/Stopwatch/ or open `index.html` locally in any modern web browser.
2. All tracking data remains 100% private inside each user's local browser storage.
