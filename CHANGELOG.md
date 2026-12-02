# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según la política uniforme `<año-release.minor>` (`AAAA-L.M`).

## [2027-A.0] - 2026-12-02

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **silencioso**: cada fallo deja una línea P1_FALLO / P1_CRASH en stderr (Ola 12, QoL #1269) (`41b344d`)
- **fallos**: holden_reset() entre tests para que P1_FALLAR_EN no contamine al siguiente (Ola 22) (`6a5ff31`)
- **fallos**: P1_FALLAR_EN delega en los mocks de holden si está instalado (`a6b90b4`)
- **aserciones**: ASSERT_STR_EQ muestra dónde difieren las cadenas (QoL #1240) (`4376835`)
- **qol**: incorporar aserciones de memoria, mocks de stdio, archivos temporales, pistas pedagogicas y reporte markdown (`bee7647`)
- **lib_test**: compilar como libreria estatica estandar con soporte para gestor (`eeac9a4`)
- **test**: incorporar prueba.c en p1_test con suite de autoverificacion (`4769bd1`)
- **headers**: cabeceras modulares p1_arrays, p1_files y p1_stdio para aserciones avanzadas (`db1961e`)
- **ejemplos**: actualizacion del ejercicio 1 con aserciones y subcasos QoL (`d9d8c8b`)
- **tooling**: integracion de memcheck con valgrind y comando add-test en tp.sh (`e801bfc`)
- **core**: motor de ejecucion p1_test con CLI, senales, timeout, TAP y hooks (`f74c0bc`)
- **ejemplos**: proyecto de ejemplo completo basado en plantilla-TP con p1_test (`95256a1`)
- **core**: micro-framework de pruebas unitarias p1_test.h (`00cd7f3`)

### Cambiado

- **ejemplos**: alinear estructura de librerias de ejercicio1 al estandar plantilla-TP (`ec4bcae`)

### Corregido

- **windows**: use GCC builtin setjmp/longjmp on MinGW to avoid UCRT SEH crash (`03055dd`)
- **test**: use freopen on Windows to avoid UCRT dup2 stderr desync (`51d2276`)
- **test**: use tmpfile and fileno for stderr redirection in Windows (`385337c`)
- **test**: envolver funciones de test senales y timeout en #if _P1_HAS_POSIX (`976916a`)
- **test**: portabilidad Windows en holden (DEV_NULL) y saltear senales/timeout en plataformas no POSIX (`453293d`)
- **test**: rutas de archivos temporales compatibles con Windows (`9b66bc6`)
- **windows**: declarar funciones io (dup, dup2, close, fileno, isatty) en _WIN32 (`e72854f`)
- **signals**: _P1_SIG_VARS como (void)0 en plataformas no POSIX (`ad17bf8`)
- **ejemplo**: el proyecto de ejemplo usa el p1_test actual y el tp.sh de plantilla-TP (`a117524`)
- **core**: hook de limpieza automatica de mocks y soporte de frontera en arrays (`e620fb6`)

### Documentación

- **readme**: actualizar información de contacto (`1a9fa2d`)
- incorporar documentacion de contratos TDA, tracking de memoria y modulos satelite (`a15b470`)
- enlaces relativos en lugar de rutas de la máquina del docente (N-LIBRERIAS-01) (`ece75a5`)
- corregir nomenclatura reemplazando vector por arreglo (`9a78338`)
- **readme**: integrar branding de treadstone (`57bb03a`)
- **spec**: especificacion e interrogacion analitica de companion app en companion.md (`e8a7d23`)
- agregar seccion de toolchain externo en qol.md (`2127c80`)
- catalogo de 60 mejoras QoL en qol.md (`2638665`)
- **manual**: documentacion de cabeceras avanzadas en manual_uso y README (`364c18e`)
- **manual**: ampliacion del manual de uso y README con las 20 mejoras QoL (`4acfba9`)
- **manual**: manual de uso exhaustivo y documentacion general (`b7893e5`)

### Mantenimiento

- make test en Linux y en Windows con MSYS2 UCRT64 (N-LIBRERIAS-03) (`62c4929`)
- actualizar estandar de C a C11 en lib_test, configuraciones y documentacion (`e3c92d4`)
- **coverage**: incorporar test de timeout SIGALRM, aislamiento PID y migrar test_contracts a p1_test (`9ecc747`)
- **advanced**: suite de pruebas para arrays, archivos y simulacion stdio (`56c0ce1`)
- **core**: suites de autoverificacion para senales, CLI, timeout y diagnosticos QoL (`7985ba3`)
- **build**: configuracion de build, gitignore, spec y scripts de gestion (`d56eb34`)
- **core**: suites de autoverificacion de aserciones y recuperacion de fallos (`4b4e576`)

### Otros

- add trace outputs to locate Windows crash in test_p1_str_diff (`d6b217d`)
