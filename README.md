# Sistema de ventas e inventario entre centro de distribución y locales

Aplicación web desarrollada como trabajo práctico integrador de **Desarrollo de Aplicaciones con Objetos (TPI DAO)**. Permite gestionar operaciones entre un centro de distribución y distintos locales. La interfaz usa **Nexo** como nombre de demostración.

## Funcionalidades

- Gestión de compras, inventario y reposición de productos.
- Preparación y seguimiento de bultos y remitos, recepción de mercadería y devoluciones logísticas.
- Registro de ventas, cobros, comprobantes internos, devoluciones comerciales y operaciones de caja.
- Reportes de ingresos, margen, existencias y rechazos.

## Tecnologías y diseño

- **Backend:** Python y Django.
- **Interfaz:** plantillas HTML, CSS y JavaScript.
- **Base de datos:** SQLite.
- **Patrones de diseño:** DAO para el acceso a datos, State para los ciclos de bultos y remitos, y Strategy para los reportes.
- **Organización:** capas de dominio, aplicación, infraestructura y presentación.

## Requisitos

- Python 3.12 o superior.

## Ejecución local en Windows

Desde la carpeta del proyecto, ejecutá:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py datos_demo
.\.venv\Scripts\python.exe manage.py runserver 127.0.0.1:8000
```

Luego abrí http://127.0.0.1:8000/.

El comando `datos_demo` carga un escenario de prueba en una base vacía. No elimina ni reinicia información existente. Para definir otra contraseña para las cuentas de demostración, podés pasarla al comando:

```powershell
.\.venv\Scripts\python.exe manage.py datos_demo --password "TuClaveDePrueba"
```

La aplicación está configurada para desarrollo y demostración local; no está publicada como servicio en Internet.

## Estructura del proyecto

```text
config/                  Configuración de Django y composición de adaptadores
src/dominio/             Entidades y reglas del dominio
src/aplicacion/          Casos de uso, puertos y reportes
src/infraestructura/     DAO, mapeadores, persistencia y unidad de trabajo
src/presentacion/        Vistas, formularios, rutas, plantillas y estilos
tests/                   Pruebas de dominio, procesos, web y concurrencia
docs/                     Arquitectura, patrones, modelos y manual
```

## Documentación

- [Arquitectura](docs/arquitectura.md)
- [Patrones de diseño](docs/patrones.md)
- [Contratos de los casos de uso](docs/casos-de-uso.md)
- [Modelo de datos y diagramas](docs/modelo/README.md)
- [Manual de uso y recorrido de demostración](docs/manual.md)
- [Análisis del proyecto](docs/analisis.md)

## Alcance de la demostración

Los pagos electrónicos y comprobantes son registros internos de la aplicación. No se integra con bancos, tarjetas ni ARCA, y los comprobantes no tienen validez fiscal.