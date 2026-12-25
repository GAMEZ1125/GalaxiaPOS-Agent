# Galaxia POS - Agente de Periféricos

Repositorio público de distribuciones y actualizaciones del **Agente de Periféricos de Galaxia POS** para Windows y Linux.

- Vincula impresoras térmicas ESC/POS, cajón monedero y balanzas seriales con Galaxia POS Web/nube mediante conexión WebSocket saliente segura.
- Se instala como servicio del sistema (WinSW en Windows, systemd en Linux).
- Actualización automática: descarga el manifiesto `agent-update.json` desde la última release, valida SHA-256 y aplica el binario sin modificar la configuración del equipo.
- Los binarios publicados en Releases se firman con SimplySign/Certum en Windows cuando la sesión de firma está activa.

## Releases

Cada release `vX.Y.Z` incluye:

- `agent-update.json` (manifiesto de versión, notas y URLs/SHA-256 por plataforma)
- `galaxia_peripheral_agent_windows_x64.exe`
- `galaxia_peripheral_agent_linux_x64`
- `GalaxiaPeripheralAgent_Setup.exe` (instalador asistido Windows)

## Configuración

No suba configuraciones, secretos de agentes, certificados ni credenciales a este repositorio.
La configuración de cada agente permanece local en el equipo del cliente.
