# POS local

Punto de venta para operar desde un equipo de caja. Permite administrar el inventario, registrar cobros en dólares y bolívares, imprimir tickets y exportar cierres de caja en PDF.

El servidor Express 5 sirve la interfaz y la API desde la misma dirección y guarda el inventario y las ventas en SQLite mediante `node:sqlite`. Después de instalar las dependencias, el servidor entrega los estilos, los iconos y las bibliotecas de reportes desde el equipo de la caja.

## Requisitos

- [Node.js 24 LTS](https://nodejs.org/) con npm.
- Un navegador web de escritorio.
- Conexión a Internet para instalar las dependencias y para consultar la tasa BCV.

## Puesta en marcha en Windows

En PowerShell, ejecuta esto desde la carpeta del proyecto.

```powershell
npm.cmd ci
Copy-Item -LiteralPath .env.example -Destination .env
```

Edita `.env` y asigna dos contraseñas diferentes a `POS_CLAVE_CAJA` y `POS_CLAVE_DEPOSITO`. La primera abre la caja y la segunda permite cambiar el inventario. Luego inicia el servidor.

```powershell
npm.cmd start
```

Abre [el POS local](http://127.0.0.1:3000). Si eliges otro `PORT`, usa ese puerto en la dirección. El servidor escucha en `127.0.0.1` y la sesión de ocho horas vuelve a solicitar acceso al reiniciar el servidor.

En Linux o macOS, usa `npm` en lugar de `npm.cmd` y crea la configuración con `cp .env.example .env`.

## Estructura

| Ruta | Contenido |
|---|---|
| `index.html`, `css/`, `js/` | Interfaz, estilos y módulos del navegador. Tailwind genera `css/app.css` al ejecutar `npm run build` o `npm start`. |
| `server/` | API Express, operaciones de caja y esquema y migraciones de SQLite. |
| `test/` | Pruebas de caja, persistencia y regresiones de fecha comercial. |
| `.github/` | Integración continua, Dependabot y plantillas de colaboración. |

## Datos y operación

- La base se crea en `data/pos.sqlite`. Puedes configurar otra ruta con `POS_DB_PATH`. Para respaldarla mediante copia de archivo, detén el servidor con Ctrl+C y copia la base con sus archivos `-wal` y `-shm` si están presentes. Restaura el conjunto con el servidor detenido.
- En **Inicio**, pulsa **Actualizar desde el BCV** para consultar y guardar la tasa oficial USD/VES. El servidor usa [el histórico oficial de DolarApi](https://dolarapi.com/docs/venezuela/operations/get-historicos-dolar-oficial), elige la fecha valor más reciente aplicable en Caracas y redondea a dos decimales. La consulta requiere internet en el equipo de la caja. Si falla, se conserva la tasa guardada y puedes ingresarla manualmente.
- La venta se confirma junto con el descuento de stock. El servidor valida la tasa, los precios y los importes en centavos. Si cambia la tasa, revisa los nuevos totales. Si cambia un precio, vuelve a agregar ese producto al carrito.
- El cierre de caja usa la fecha de Caracas. Los tickets y cierres usan los precios, montos y datos que se registraron al confirmar la venta.
- La anulación retira la venta del cierre y conserva el registro en SQLite. Cualquier reposición física se registra ajustando las existencias desde el depósito.

## Migración desde la versión anterior

Si usabas el POS abriendo `index.html` directamente, abre ese mismo archivo desde la misma ruta, navegador y perfil. Pulsa **Exportar los datos de esta copia**. El archivo JSON exportado contiene el inventario, la tasa y el historial de ese navegador.

Antes de registrar ventas en el backend, ejecuta la importación con una base que todavía esté vacía.

```powershell
npm.cmd run importar -- "C:\ruta\pos-legado.json"
```

Comprueba existencias y totales del historial después de importar. La migración conserva la fecha registrada de las ventas antiguas y toma el stock exportado como saldo inicial. Si una fila es inválida, se revierte la importación y el comando señala dónde revisar el JSON.

## Pruebas

```powershell
npm.cmd test
```

Las pruebas crean sus propias bases y abren puertos locales temporales. GitHub Actions instala, compila y prueba el proyecto en Windows y Ubuntu con Node.js 24.

## Contribuciones y licencia

- Consulta la [guía de contribución](CONTRIBUTING.md), el [código de conducta](CODE_OF_CONDUCT.md) y la [política de seguridad](SECURITY.md).
- Si vas a crear el repositorio remoto, sigue la [guía de publicación en GitHub](docs/publicacion.md).
- El código del proyecto se distribuye con [licencia MIT](LICENSE).
