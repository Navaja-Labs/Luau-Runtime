# Contributing to Luau Runtime

Thank you for considering a contribution to **Luau Runtime**, an independent project maintained by **Navaja Labs**. Contributions to code, tests, documentation, bug reports, and focused feature proposals are welcome.

[Español](#contribuir-a-luau-runtime)

## Project scope

Luau Runtime is an independent runtime and simulation project built around the official Luau command-line interpreter. It is **not an official Roblox runtime**, does not reproduce the full Roblox engine, and does not guarantee complete compatibility with Roblox APIs or behavior. Please preserve this distinction in code, documentation, and feature descriptions.

Before proposing a substantial change, read the [README](README.md) and open an issue or discussion to agree on the intended behavior.

## Development environment

Requirements:

- Python 3
- Git
- CMake
- Make or Ninja
- A C/C++ compiler toolchain supported by the official Luau build
- The official Luau CLI

Clone the project:

```bash
git clone -b Runtime https://github.com/Navaja-Labs/Luau-Runtime.git
cd Luau-Runtime
```

The repository provides a build-and-test script. From the project root, run:

```bash
bash scripts/build_and_test.sh
```

The script builds or updates the official Luau CLI (by default under `~/luau`), checks Python syntax, runs the Python unit tests, and executes the Luau Super Test. It uses two parallel build jobs by default. You can override paths or the job count:

```bash
LUAU_SOURCE_DIR="$HOME/src/luau" BUILD_JOBS=2 bash scripts/build_and_test.sh
```

You can also run the project tests separately after the Luau executable is available:

```bash
python3 -m compileall -q config.py main.py gui.py engine interface tests
python3 -m unittest discover -s tests -v
~/luau/build/luau scripts/test.luau
```

If you use a different Luau build location, set `LUAU_EXECUTABLE` or update the path in `config.py` as appropriate.

## Contribution workflow

1. Fork the repository and create a focused branch from `Runtime`.
2. Keep changes scoped to one bug fix or feature.
3. Follow the existing Python and Luau conventions and preserve compatibility with the project's supported Python version.
4. Add regression tests for bug fixes and tests for new behavior whenever practical.
5. Update the README or other documentation when user-visible behavior, setup, commands, or limitations change.
6. Run the full build-and-test script before submitting.
7. Review the diff for unrelated files, generated artifacts, local paths, secrets, and personal information.
8. Open a pull request targeting the `Runtime` branch. Explain the motivation, implementation, test results, and any known limitations.

For larger changes to core runtime behavior, services, scheduling, memory management, physics simulation, or the GUI simulator, discuss the design before implementation.

## Runtime behavior and compatibility

- Do not describe simulated behavior as a complete implementation of Roblox engine behavior.
- Keep differences from the official Luau VM and Roblox APIs explicit.
- Avoid silently changing established API behavior; document breaking changes and provide tests.
- Keep sandbox boundaries and error handling intentional. Do not add functionality that executes arbitrary host-system commands from Luau scripts.
- Keep tests deterministic and avoid relying on network access or machine-specific state unless the test explicitly covers that behavior.
- Do not claim that logical memory statistics represent the native Luau VM heap.

## Bug reports

Include a minimal reproducible example where possible, the command used, expected and actual results, Python version, operating system, Luau CLI version or commit, and relevant output. Remove usernames, tokens, local private paths, and other sensitive information before posting logs.

## Security reports

Do not disclose exploitable vulnerabilities, sandbox escapes, or sensitive security issues in public issues. Use GitHub's **Report a vulnerability** feature on the repository's Security tab when available. Otherwise, contact the maintainers privately through an official channel listed on the Navaja Labs GitHub organization.

## Licensing

By submitting a contribution, you agree that it may be distributed under the license specified in this repository. You retain copyright to your work and are responsible for ensuring that you have the right to contribute all submitted material. Check the repository's license file for the applicable terms.

---

# Contribuir a Luau Runtime

Gracias por considerar contribuir a **Luau Runtime**, un proyecto independiente mantenido por **Navaja Labs**. Son bienvenidas las contribuciones de código, pruebas, documentación, reportes de errores y propuestas concretas de nuevas funciones.

## Alcance del proyecto

Luau Runtime es un proyecto independiente de runtime y simulación que utiliza el intérprete oficial de Luau para línea de comandos. **No es un runtime oficial de Roblox**, no reproduce el motor completo de Roblox ni garantiza compatibilidad total con sus APIs o comportamientos. Mantén esta distinción en el código, la documentación y las descripciones de funciones.

Antes de proponer un cambio importante, lee el [README](README.md) y abre un issue o una discusión para acordar el comportamiento esperado.

## Entorno de desarrollo

Requisitos:

- Python 3
- Git
- CMake
- Make o Ninja
- Toolchain de compilación C/C++ compatible con la compilación oficial de Luau
- CLI oficial de Luau

Clona el proyecto:

```bash
git clone -b Runtime https://github.com/Navaja-Labs/Luau-Runtime.git
cd Luau-Runtime
```

El repositorio incluye un script de compilación y pruebas. Desde la raíz del proyecto, ejecuta:

```bash
bash scripts/build_and_test.sh
```

El script compila o actualiza la CLI oficial de Luau (por defecto en `~/luau`), comprueba la sintaxis de Python, ejecuta las pruebas unitarias de Python y finalmente ejecuta la Super Test de Luau. Utiliza dos trabajos de compilación en paralelo por defecto. Puedes cambiar las rutas o la cantidad de trabajos:

```bash
LUAU_SOURCE_DIR="$HOME/src/luau" BUILD_JOBS=2 bash scripts/build_and_test.sh
```

También puedes ejecutar las pruebas por separado cuando el ejecutable de Luau ya esté disponible:

```bash
python3 -m compileall -q config.py main.py gui.py engine interface tests
python3 -m unittest discover -s tests -v
~/luau/build/luau scripts/test.luau
```

Si utilizas otra ubicación para Luau, configura `LUAU_EXECUTABLE` o actualiza la ruta correspondiente en `config.py`.

## Flujo de contribución

1. Crea un fork y abre una rama enfocada a partir de `Runtime`.
2. Limita los cambios a una corrección o función concreta.
3. Sigue las convenciones existentes de Python y Luau y conserva la compatibilidad con la versión de Python admitida por el proyecto.
4. Añade pruebas de regresión para errores corregidos y pruebas para nuevos comportamientos cuando sea posible.
5. Actualiza el README u otra documentación cuando cambien funciones visibles, instalación, comandos o limitaciones.
6. Ejecuta el script completo de compilación y pruebas antes de enviar tu contribución.
7. Revisa los cambios para eliminar archivos ajenos, artefactos generados, rutas locales, secretos y datos personales.
8. Abre un pull request dirigido a la rama `Runtime`. Explica el motivo, la implementación, los resultados de las pruebas y las limitaciones conocidas.

Para cambios grandes en el comportamiento central del runtime, servicios, planificación de tareas, administración de memoria, simulación física o simulador GUI, discute primero el diseño.

## Comportamiento y compatibilidad del runtime

- No presentes comportamientos simulados como una implementación completa del motor Roblox.
- Deja claras las diferencias respecto a la VM oficial de Luau y las APIs de Roblox.
- Evita cambiar silenciosamente comportamientos de APIs existentes; documenta los cambios incompatibles y añade pruebas.
- Mantén intencionales los límites del sandbox y el manejo de errores. No agregues funciones que permitan ejecutar comandos arbitrarios del sistema anfitrión desde scripts Luau.
- Mantén las pruebas deterministas y evita depender de la red o del estado específico de un equipo, salvo que la prueba evalúe explícitamente ese comportamiento.
- No afirmes que las estadísticas de memoria lógica representan el heap nativo de la VM de Luau.

## Reportar errores

Incluye un ejemplo mínimo reproducible cuando sea posible, el comando utilizado, el resultado esperado y el obtenido, la versión de Python, el sistema operativo, la versión o commit de la CLI de Luau y la salida relevante. Elimina nombres de usuario, tokens, rutas privadas locales y cualquier otro dato sensible antes de publicar registros.

## Reportes de seguridad

No divulgues en issues públicos vulnerabilidades explotables, escapes del sandbox ni problemas de seguridad sensibles. Utiliza la opción **Report a vulnerability** de la pestaña Security del repositorio cuando esté disponible. De lo contrario, contacta en privado con los mantenedores mediante un canal oficial publicado en la organización Navaja Labs.

## Licencia

Al enviar una contribución, aceptas que pueda distribuirse bajo la licencia especificada en este repositorio. Conservas los derechos de autor de tu trabajo y eres responsable de tener permiso para contribuir todo el material enviado. Consulta el archivo de licencia del repositorio para conocer los términos aplicables.
