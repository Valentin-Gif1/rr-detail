# RR Detail: gestión para un lavadero de autos

Aplicación web para llevar los turnos, los cobros y la caja de un lavadero. Funciona en la computadora y en el celular, se puede instalar como app y sigue andando sin internet.

**[Probar la demo](https://valentin-gif1.github.io/rr-detail/?demo)**. No pide usuario y usa datos inventados.

![Panel principal](capturas/panel-pc.png)

## Qué hace

- **Turnos:** alta, edición, búsqueda y filtros por fecha y estado (pendiente, en proceso, terminado, cancelado).
- **Cobros:** calculadora con lista de precios propia, unidades (hora, litro, kilo), descuentos en porcentaje o en pesos y medio de pago.
- **Panel:** facturación del día, del mes y de los últimos 7 días, caja por medio de pago y servicios más vendidos.
- **Historial:** turnos por mes, registro de actividad y copia de seguridad en un archivo JSON.
- **Sincronización:** los datos se comparten entre dispositivos y los cambios hechos sin conexión se suben al volver internet.

| Turnos en el celular | Cobro en la computadora |
|---|---|
| <img src="capturas/turnos-celular.png" width="240" alt="Turnos en el celular"> | <img src="capturas/cobrar-pc.png" width="560" alt="Calculadora de cobro"> |

## Tecnologías

- HTML, CSS y JavaScript, sin frameworks ni paso de compilación.
- Firebase Authentication para el ingreso y Cloud Firestore para los datos.
- Service worker y manifest para la instalación y el uso sin conexión.

## Cómo está resuelto

- Cada turno es un documento de Firestore. Después de cada cambio se compara el estado con lo último sincronizado y se sube solo lo distinto.
- Cada cobro guarda una copia de los precios usados. Si después cambia la lista, los turnos ya cobrados no se modifican.
- La demo guarda sus datos en una clave aparte del navegador y nunca se conecta a Firebase, así que no toca los datos del negocio.

## Cómo ejecutarlo

Con Python instalado, desde la carpeta del proyecto:

```
python -m http.server 8000
```

Después abrí `http://localhost:8000/?demo`. Sin `?demo` la app pide el usuario del negocio.

## Archivos

- `index.html`: interfaz, estilos y lógica.
- `sw.js`: funcionamiento sin conexión.
- `manifest.webmanifest` e íconos: instalación como app.
- `capturas/`: imágenes de este README.
