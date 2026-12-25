# Galaxia Peripheral Agent

Repositorio público de distribuciones y actualizaciones de **Galaxia Peripheral Agent** (agente de periféricos de Galaxia POS) para Windows y Linux.

- Vincula impresoras térmicas ESC/POS, cajón monedero y balanzas seriales con Galaxia POS Web/nube mediante conexión WebSocket saliente segura.
- Se instala como servicio del sistema (WinSW en Windows, systemd en Linux).
- En Windows el ejecutable incluye el logo de Galaxia POS, metadatos de versión/editor y firma digital GALAXIATECH S.A.S.
- Actualización automática: descarga el manifiesto `agent-update.json` desde la última release, valida SHA-256 y aplica el binario sin modificar la configuración del equipo.

## Releases

Cada release `vX.Y.Z` incluye:

- `agent-update.json` (manifiesto de versión, notas y URLs/SHA-256 por plataforma)
- `GalaxiaPeripheralAgent_windows_x64.exe` (a partir de v2.2.0; en v2.1.0 era `galaxia_peripheral_agent_windows_x64.exe`)
- `galaxia-peripheral-agent_linux_x64` (a partir de v2.2.0; en v2.1.0 era `galaxia_peripheral_agent_linux_x64`)
- `GalaxiaPeripheralAgent_Setup.exe` (instalador asistido Windows)
- `SHA256SUMS.txt`

## Configuración

No suba configuraciones, secretos de agentes, certificados ni credenciales a este repositorio.
La configuración de cada agente permanece local en el equipo del cliente.
