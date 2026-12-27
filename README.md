# Dr. Canencio · Clínica 3D

Simulación 3D en español con Three.js 0.170.0 incluido localmente. El avatar del doctor es estilizado. Las visitas y transacciones son ficticias y no constituyen instrucciones médicas.

## Actualización del 26 de septiembre de 2026

- Nuevo módulo 3D de productos con estantes, mostrador y entrega animada.
- Catálogo de 11 productos, con fotografías extraídas de las páginas 4–14 del archivo aportado `BROCHURE 3.pdf`.
- Nombres, presentaciones y página de origen en `dist/catalog.js`. El brochure no contiene precios; `price` es null en todos los registros. No se inventan precios ni beneficios médicos.
- Venta simulada de una unidad, obsequio a clientes con al menos 3 visitas simuladas e historial de sesión. No hay cobros ni pedidos reales.
- Seis perfiles: persona en silla de ruedas, persona con cojera, adulta mayor con bastón y gafas, niño acompañado, joven y adulto.
- Silla de ruedas, bastones y marcha permanecen durante toda la visita y el recorrido hacia la tienda. El acompañante adulto recibe las entregas correspondientes al niño.
- El recorrido automático combina atención y entrega. Se puede elegir manualmente producto, destinatario y tipo de entrega.

## Controles

- **Catálogo** abre productos y obsequios. Seleccionar producto, cliente y Vender o Regalar.
- **Tienda** centra la cámara en el nuevo módulo.
- **Explorar** activa WASD, flechas, controles táctiles y clic sobre el suelo.
- Arrastrar gira la cámara; rueda acerca; se conservan seguimiento, día/noche, pausa, reinicio y pantalla completa.
- Voz utiliza la síntesis del navegador, sin clonar la voz del doctor.
- Reiniciar limpia el historial y repone las visitas iniciales. La repetición automática conserva el historial de la sesión.

## Datos y almacenamiento

Los nombres, edades y visitas pertenecen a personajes ficticios. Estado e historial residen en memoria del navegador y se pierden al recargar. No se almacenan datos personales de visitantes. La fidelidad es una regla de ejemplo del juego, no una política comercial aprobada de la clínica.

## Estructura y licencia

Servir `dist` mediante HTTP. `app.js` contiene escena y estados; `catalog.js` contiene la transcripción del catálogo; `assets/products` contiene recortes fieles del PDF. Three.js y su licencia MIT están en `vendor`. El código se conserva en el repositorio del Site.

## Verificación

Comprobadas sintaxis, referencias DOM y existencia de las 11 fotografías. Pruebas sin WebGL ejecutan la misma máquina de estados: seis visitas y entregas automáticas, venta a acompañante, obsequio elegible, rechazo por falta de fidelidad, protección contra registro duplicado, pausa, reinicio y movilidad conservada. Cámara calculada para 1440×900, 1100×760 y 390×844. No se realizó inspección visual en navegador ni validación WebMCP en un navegador compatible.

## Cenaida y detalle de productos

- Cenaida es la cajera y encargada de las ventas, representada con un personaje ficticio estilizado, puesto de caja, terminal y etiqueta visible. No se ha aportado una fotografía suya.
- Ventas registradas y entregadas por Cenaida; obsequios por el Dr. Canencio. El historial identifica a quien atiende.
- Envases 3D más grandes, con tapas, anillos, cuello y elementos de etiqueta más definidos. Son modelos estilizados; las fotografías originales se consultan en el catálogo.
- Fotografías del catálogo renderizadas desde el PDF a mayor resolución. El visor independiente permite ampliar del 100 al 300 %, desplazarse por la fotografía y ajustar a pantalla.
- Tres ampolletas y seis goteros extraídos individualmente del PDF, además de sus imágenes de conjunto. No se generaron ni inventaron etiquetas. La nitidez máxima depende del PDF.
- Comprobadas la asignación de ventas a Cenaida, conservación de obsequios del doctor, seis recorridos, referencias de imágenes y controles/variantes del visor con la lógica real en pruebas sin WebGL. Se mantiene pendiente la revisión gráfica en un navegador.

## Ejecutar en tu computadora

Requiere Python 3 y un navegador con WebGL. No requiere npm ni claves de API.

```bash
git clone https://github.com/KingDei/canencio-mundo-3d.git
cd canencio-mundo-3d
python3 iniciar.py
```

En Windows puedes usar `py iniciar.py`. Se abre el navegador automáticamente;
mantén la terminal abierta y presiona Ctrl+C para terminar. No abras `index.html`
con doble clic, porque los módulos JavaScript necesitan un servidor HTTP local.

Three.js y las imágenes están incluidos. Las fuentes externas tienen alternativas
locales; la voz depende de las voces disponibles en el navegador o sistema.

Esta copia corresponde a la versión con Cenaida y el visor de productos del
proyecto original, commit `fb3df6d9b9de9625cef0168145951dc9f90b1005`.
