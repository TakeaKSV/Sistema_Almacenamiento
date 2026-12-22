# Almacén de Riego para Windows

[**Descargar la última versión para Windows x64**](https://github.com/TakeaKSV/Sistema_Almacenamiento/releases/latest/download/AlmacenRiego.exe) · [Ver versiones](https://github.com/TakeaKSV/Sistema_Almacenamiento/releases)

Gestiona productos, existencias, movimientos y tickets. Puedes escanear códigos de barras, importar y exportar Excel e imprimir tickets en impresoras térmicas compatibles.

## Instalación

1. En Windows 10 u 11 de 64 bits con Microsoft Edge WebView2 Runtime, descarga y abre **AlmacenRiego.exe**. No necesitas instalar Python ni descargar los archivos ZIP de GitHub. Windows puede indicar que el editor es desconocido. Comprueba que el archivo provenga de este repositorio.
2. Si ya usabas la versión web, ciérrala, elige **Sí** y selecciona el archivo anterior `data\almacen.db`. La aplicación importa una copia y mantiene intacto el original. Usa tus credenciales anteriores.
3. Para empezar con un almacén vacío, elige **No**. Las cuentas iniciales son `admin` con contraseña `admin123` y `operador` con contraseña `operador123`. **Cambia ambas contraseñas antes de registrar datos** desde **Mi cuenta** y **Usuarios**.
4. En adelante usa el acceso **Almacén de Riego** del escritorio. Cada usuario de Windows tiene su propio almacén. Los equipos no sincronizan existencias.

## Primeros pasos

- En **Configuración** revisa la empresa, el impuesto y la impresora.
- En **Productos** registra los artículos o usa **Importar / Exportar Excel** para descargar la plantilla.
- En **Escaneo rápido** registra entradas y salidas. Revisa el historial en **Movimientos**.

## Actualizar

Guarda los formularios abiertos y selecciona **Aplicación → Buscar actualizaciones**. Confirma para descargar la versión y reiniciar. Si usas la versión 1.0.0, configura primero **Aplicación → Configurar GitHub** con `TakeaKSV/Sistema_Almacenamiento`. Desde la versión 1.0.1 ya viene configurado.

La aplicación comprueba la firma de la publicación y la integridad de la descarga mediante `version.json`. No necesitas descargar ese archivo manualmente. Puedes trabajar sin internet y buscar actualizaciones cuando vuelvas a conectarte.

## Proteger los datos

Antes de abrir una versión nueva, la aplicación crea un respaldo local. También puedes elegir **Aplicación → Crear respaldo** y después **Abrir carpeta de datos**. Guarda copias periódicas de la carpeta `respaldos` en otro disco seguro.

La base se encuentra en `%LOCALAPPDATA%\AlmacenRiego\data\almacen.db`. Para restaurar, cierra la aplicación, conserva la carpeta `data` actual con otro nombre y crea una carpeta `data` nueva. Copia dentro el respaldo elegido con el nombre `almacen.db`. Al abrir la aplicación verás los datos de la fecha del respaldo.
