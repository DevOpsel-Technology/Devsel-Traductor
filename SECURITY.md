# Seguridad

## Reportar una vulnerabilidad

No abras una incidencia pública para fallos de seguridad.

Puedes hacerlo por cualquiera de estas vías:

- **GitHub Security Advisories**:
  [Reportar de forma privada](https://github.com/DevOpsel-Technology/Devsel-Traductor/security/advisories/new)
- **Correo**: [jlmn85@outlook.es](mailto:jlmn85@outlook.es)

Incluye, si puedes:

- Descripción del problema y su impacto.
- Pasos para reproducirlo.
- Versión o commit afectado.
- Cualquier propuesta de solución.

## Alcance

Este proyecto es una aplicación de escritorio que se conecta a APIs de terceros.
Se agradecen los avisos sobre:

- Manejo y almacenamiento de claves de API.
- Fugas de datos hacia proveedores externos.
- Ejecución de contenido o PDF maliciosos.
- Vulnerabilidades en dependencias de Tauri, Rust o npm.

## Buenas prácticas para contribuir

- No subas claves de API ni archivos `.env`.
- No incluyas PDF ni datos personales reales en pruebas o capturas.
- Reporta cualquier dependencia vulnerable de forma privada.
