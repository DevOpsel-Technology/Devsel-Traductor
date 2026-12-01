# Cómo contribuir

Gracias por querer aportar a **Traductor PDF**. Este documento explica cómo
proponer cambios para que la revisión sea rápida.

## Antes de empezar

- Revisa las [incidencias](https://github.com/DevOpsel-Technology/Devsel-Traductor/issues)
  abiertas y cerradas para no duplicar trabajo.
- Para cambios grandes, abre antes una incidencia y comenta la idea.
- No incluyas claves de API, documentos personales ni datos reales en el
  código, los commits, las capturas o las pruebas.

## Entorno de desarrollo

Requisitos:

- **Node.js 24**
- **Rust estable** y los requisitos de compilación de
  [Tauri para Windows](https://tauri.app/start/prerequisites/), incluido
  Microsoft C++ Build Tools.
- Microsoft Edge WebView2 Runtime.

```sh
npm ci
npm test
npm run tauri dev
```

Para compilar:

```sh
npm run tauri build
```

Los paquetes de Windows se generan en `src-tauri/target/release/bundle/`.
Las versiones de `package.json`, `src-tauri/Cargo.toml` y
`src-tauri/tauri.conf.json` deben coincidir.

## Flujo de trabajo

1. Haz un fork del repositorio.
2. Crea una rama desde `main`:

   ```sh
   git switch -c feat/descripcion-corta
   ```

3. Realiza el cambio y añade o actualiza las pruebas.
4. Comprueba antes de abrir el Pull Request:

   ```sh
   npm test
   npm run build
   ```

5. Abre un Pull Request hacia `main` explicando **qué** cambias y **por qué**.

## Qué se agradece especialmente

- Correcciones de traducción y de interfaz.
- Mejoras de accesibilidad y de rendimiento.
- Compatibilidad con más proveedores de API.
- Pruebas en Windows, macOS o Android, indicando plataforma y versión.

## Estilo de commits

Se agradece [Conventional Commits](https://www.conventionalcommits.org/):

```text
feat: permitir elegir el idioma de destino por documento
fix: evitar que se pierda la posición de lectura al cambiar de página
docs: aclarar los requisitos de Tauri en Windows
```

## Revisión

- Un Pull Request debe pasar las comprobaciones automáticas.
- Los cambios se revisan antes de integrarse en `main`.
- Las compilaciones de Android son de depuración y no llevan firma de
  lanzamiento; no se aceptan APK con firma propia.

## Licencia

Al contribuir aceptas que tu aportación se publique bajo la licencia
[MIT](./LICENSE) del proyecto.
