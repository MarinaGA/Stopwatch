# ⏱️ FocusTimer — Cronómetro de Bloques Alternos (Trabajo / Pausa)

*Read this in English below.*

👉 **Usar la aplicación online aquí (Live Demo):** https://marinaga.github.io/Stopwatch/

Una aplicación web ligera, gratuita y sin dependencias diseñada para medir jornadas de trabajo mediante bloques alternos de **Trabajo** y **Pausa**, con métricas en tiempo real, modo ventana flotante y seguimiento histórico semanal y global.

---

## ✨ Funcionalidades principales

### 🎯 Medición y Controles Rápidos
* **Contadores alternos independientes:** Alterna entre **Trabajo** y **Pausa** acumulando dos totales separados en pantalla.
* **Atajos de teclado:**
  * `Espacio`: Inicia el cronómetro o alterna al instante entre Trabajo y Pausa.
  * `Enter`: Pausa o reanuda el tramo actual.
* **Mini Ventana Flotante (Picture-in-Picture):** Pulsando **🪟 Mini** (en Chrome o Edge) se abre una ventana compacta que permanece siempre visible por encima de otras aplicaciones, mostrando el tramo actual, el tiempo total acumulado del día y el porcentaje de enfoque.
* **Indicador en pestaña:** El título del navegador se actualiza en tiempo real con el estado y el contador para verlo desde la barra de tareas.

### 💾 Persistencia, Excel y Copias de Seguridad
* **Autoguardado automático:** Utiliza `localStorage` para conservar todos los tiempos, tramos y el estado en curso aunque recargues o cierres el navegador. Solo se borra al confirmar el reinicio o al cerrar el día.
* **Exportación diaria a Excel (`.csv`):** Descarga el desglose completo de cada tramo y los totales del día separados por comas. Si hay un tramo pausado sin cerrar al exportar, se incluye automáticamente en el cálculo.
* **Carga y continuación:** Permite subir un archivo `.csv` exportado previamente para restaurar una sesión y seguir sumando tiempo desde ese punto.
* **Copia de Seguridad Completa (`.json`):** Permite exportar toda la base de datos local (historial semanal, sesión en curso y preferencias de filtros) en un único archivo `.json` para migrar o restaurar todos tus datos en otro navegador o dispositivo al instante.

### 📊 Estadísticas en Tiempo Real e Histórico
* **Panel de Hoy:** Muestra en vivo el **% de Enfoque** de la jornada actual mediante una barra visual.
* **Estadísticas Generales con filtros:** Panel lateral con métricas globales (% de enfoque, totales acumulados, media diaria de trabajo, bloque máximo de concentración y media de pausas) filtrables por **Todo el historial**, **Último mes**, **3 meses**, **6 meses**, **1 año** o un **Rango de fechas personalizado**. Recordará automáticamente el último filtro seleccionado.
* **Resumen Semanal histórico:**
  * Agrupa automáticamente los días cerrados por semanas (de lunes a domingo) con un selector desplegable para consultar semanas anteriores.
  * **Importación masiva de CSVs:** Permite seleccionar múltiples archivos diarios a la vez y extrae la fecha directamente del nombre del archivo (`YYYY-MM-DD`) para organizarlos en su semana correspondiente.
  * **Registro manual y exportación:** Permite añadir días anteriores a mano y descargar el informe completo de cualquier semana en Excel.

---

## 🚀 Uso e Instalación

No requiere servidores ni bases de datos:
1. Entra directamente en el enlace de GitHub Pages: https://marinaga.github.io/Stopwatch/ o ejecuta el archivo `index.html` en cualquier navegador moderno.
2. Todos los datos se almacenan de forma privada en el navegador de cada usuario.

---
---

# ⏱️ FocusTimer — Alternating Work & Break Stopwatch

👉 **Launch Live App here (GitHub Pages):** https://marinaga.github.io/Stopwatch/

A lightweight, zero-dependency web application built to track work sessions using alternating **Work** and **Break** intervals, featuring live productivity metrics, a floating Picture-in-Picture mini window, and weekly/global historical analytics.

---

## ✨ Key Features

### 🎯 Time Tracking & Shortcuts
* **Dual Independent Counters:** Seamlessly switch between **Work** and **Break** intervals while tracking separate cumulative totals.
* **Keyboard Shortcuts:**
  * `Spacebar`: Starts the timer or toggles immediately between Work and Break.
  * `Enter`: Pauses or resumes the current session.
* **Floating Mini Window (Picture-in-Picture):** Click **🪟 Mini** (supported on Chrome and Edge) to pop out an always-on-top mini timer displaying the active interval, total daily time, and live focus percentage.
* **Dynamic Tab Title:** Updates the browser tab title in real time so you can monitor your active session from the taskbar.

### 💾 Auto-Save, Excel (CSV) & Full Backups
* **Automatic Persistence:** Uses browser `localStorage` to preserve active timers, split history, and settings across page reloads or accidental browser closures.
* **Daily CSV Export:** Exports a detailed breakdown of all intervals and daily totals in comma-separated `.csv` format (automatically including any paused, unclosed interval).
* **Session Resume:** Upload any previously exported daily `.csv` file to restore its state and continue tracking from where you left off.
* **Full Backup & Restore (`.json`):** Export your entire local database (weekly history, active session, and filter settings) into a single `.json` file to migrate or restore everything across browsers and devices effortlessly.

### 📊 Live & Historical Analytics
* **Today's Focus Panel:** Displays a real-time **Focus Ratio (%)** progress bar for your ongoing workday.
* **Filterable Global Statistics:** Tracks overall focus percentage, cumulative Work/Break totals, daily work average, longest uninterrupted work block, and daily break average. Filter by **All time**, **Last month**, **3 months**, **6 months**, **1 year**, or a **Custom date range** (remembers your last chosen filter).
* **Weekly History & Bulk Import:**
  * Automatically organizes closed workdays into Monday–Sunday weeks with a dropdown selector to browse past weeks.
  * **Bulk CSV Import:** Select multiple daily `.csv` files at once; the app automatically parses the `YYYY-MM-DD` date from each filename and assigns it to the right week.
  * **Manual Entry & Weekly Export:** Add past records manually and export any weekly summary directly to Excel.

---

## 🚀 Getting Started

No backend or installation required:
1. Open the live GitHub Pages link: https://marinaga.github.io/Stopwatch/ or open `index.html` locally in any modern web browser.
2. All tracking data remains 100% private inside each user's local browser storage.
