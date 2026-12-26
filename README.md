# Presupuesto del mes

Webapp en español para hacer el presupuesto del mes en base cero, dividido en semanas.

## Qué hace

- Arma el mes a partir de tus cheques: cada semana, cada dos semanas, dos veces al mes o una vez al mes.
- Muestra cuánto falta por asignar hasta llegar a $0.
- Divide el mes en semanas (4 o 5) con lo que entra, lo planificado, lo gastado y el cierre de cada una.
- Registra gastos y los descuenta de su renglón.
- Copia el mes anterior y recalcula los días de cobro semanales y cada dos semanas.
- Descarga el mes en CSV para abrirlo en Excel.

## Cómo abrirla

Es un solo archivo, `index.html`, sin instalación ni pasos de compilación. Ábrelo en el navegador o súbelo a cualquier hosting estático. Las tipografías se cargan de Google Fonts; sin internet usa las del sistema.

## Dónde se guardan los datos

- **En un sitio web o abierto como archivo:** en el `localStorage` del navegador de cada persona. No se envían a ningún servidor y no pasan a otros dispositivos. Se pierden si la persona borra los datos del navegador.
- **Como artefacto de Claude:** en la cuenta de quien la abre, en `data/users/<id>/<año-mes>`.

Este repositorio no contiene datos de ninguna persona. El mes de ejemplo usa datos inventados.

## Presupuesto base cero (`base-cero/`)

Segunda webapp, independiente de la anterior: un formulario mensual completo, sin división por semanas.

- 12 categorías con renglones de Plan y Gastado, y el saldo por asignar siempre a la vista.
- Sobres de efectivo: cuánto retirar y cuánto va en cada uno.
- Cierre del mes: plan contra gastado por categoría.
- Copia el plan del mes anterior y descarga en PDF o CSV.

Se abre en `base-cero/index.html`; en un hosting estático queda en la ruta `/base-cero/`. No necesita compilación. Sube la carpeta completa: `jspdf.umd.min.js` (licencia MIT) es la librería que genera el PDF.

Guarda igual que la otra: en el `localStorage` del navegador de cada persona, con claves `bc0:` (la app de semanas usa `ppto:`), así que las dos pueden vivir en el mismo dominio sin mezclarse. Una app no lee los datos de la otra.
