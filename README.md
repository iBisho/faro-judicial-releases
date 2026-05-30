# Faro Judicial

  Aplicación de escritorio para Windows que monitorea causas judiciales del
  **Poder Judicial de Chile** a través de la Oficina Judicial Virtual (PJUD).

  > Este repositorio contiene únicamente las **versiones publicadas** (binarios).
  > El código fuente es privado.

  ## Descargar

  Descarga la última versión desde la página de **[Releases](../../releases/latest)**:

  - **`faro-judicial.exe`** — ejecutable independiente (un solo archivo).
  - **`faro-judicial-<versión>-windows-amd64.zip`** — el mismo ejecutable, comprimido.

  No requiere instalación: descarga el `.exe` y ejecútalo.

  ## Requisitos

  - **Windows 10 o 11** (64 bits).
  - **Microsoft Edge WebView2 Runtime** — viene preinstalado en Windows
    actualizado. Si falta, se instala gratis desde
    [Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).

  ## Primer uso

  El ejecutable **no está firmado digitalmente**, por lo que Windows SmartScreen
  puede mostrar una advertencia la primera vez:

  > *Windows protegió tu PC* → **Más información** → **Ejecutar de todas formas**.

  Es seguro: la advertencia aparece solo porque el binario no tiene un
  certificado de firma de código.

  ## Qué hace

  - Sigue causas de PJUD por **rol/RIT** en múltiples competencias: civil,
    laboral, penal, cobranza, Corte de Apelaciones y Corte Suprema.
  - **Sincronización en segundo plano**: revisa periódicamente las causas seguidas.
  - **Notificaciones nativas** ante nuevos movimientos o cambios de estado.
  - Vista previa de documentos, cuadernos vinculados y notas privadas por causa.
  - Alertas consolidadas y exportación de datos (CSV/JSON).

  ## Versiones

  El registro de cambios de cada versión está en las notas de cada
  [Release](../../releases).

  ## Privacidad
Los datos de las causas se almacenan **localmente** en tu equipo
  (`%AppData%\faro-judicial\`). La aplicación se comunica únicamente con los
  servidores de PJUD.
  Los datos de las causas se almacenan **localmente** en tu equipo
  (`%AppData%\faro-judicial\`). La aplicación se comunica únicamente con los
  servidores de PJUD.
