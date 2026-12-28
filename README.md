# Dr. Canencio · Clínica 3D

Simulación 3D en español con Three.js 0.170.0 incluido localmente. El avatar del doctor es estilizado. Las visitas y transacciones son ficticias y no constituyen instrucciones médicas.

## Imágenes del videojuego

### Vista general de la clínica

![Vista general del videojuego: Dr. Canencio, seis pacientes, recepción y tienda atendida por Cenaida](docs/screenshots/clinica-3d.jpg)

La escena reúne los consultorios, la sala de espera, la recepción y el módulo de productos con Cenaida. A la izquierda aparecen los seis perfiles de pacientes y, en la parte inferior, los controles del recorrido automático y la exploración.

*Captura guardada de la versión 3 publicada del proyecto.*

### Productos del catálogo interactivo

| Ampolletas | Goteros |
| --- | --- |
| ![Fotografía de las ampolletas utilizada en el catálogo del juego](dist/assets/products/ampollas.jpg) | ![Fotografía de los goteros utilizada en el catálogo del juego](dist/assets/products/goteros.jpg) |
| Tres presentaciones que pueden examinarse individualmente en el visor. | Seis presentaciones con fotografías individuales de sus envases. |

Fotografías originales del brochure utilizadas dentro del juego. El catálogo permite seleccionar un producto y abrir su visor con ampliación del 100 al 300 %.

## Tecnologías utilizadas

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js 0.170.0](https://img.shields.io/badge/Three.js-0.170.0-000000?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white)
![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

**Arquitectura actual:** aplicación web estática con lógica y gráficos ejecutados en el navegador. Python sirve los archivos durante la ejecución local. No hay backend de negocio ni base de datos.

### Arquitectura visual

```mermaid
flowchart TB
    server["Servidor estático HTTP · Python en ejecución local"]
    subgraph browser["Navegador del usuario"]
        ui["Interfaz · HTML5 y CSS3"]
        logic["Lógica de la simulación · JavaScript · app.js"]
        catalog["Catálogo fijo · catalog.js e imágenes"]
        graphics["Mundo 3D · Three.js y WebGL"]
        voice["Voz sintética · Web Speech API"]
        state["Estado temporal en memoria · Visitas y entregas"]
        ui -->|"Acciones del usuario"| logic
        logic -->|"Actualiza la interfaz"| ui
        catalog -->|"Productos y fotografías"| logic
        logic -->|"Dibuja y anima"| graphics
        logic -->|"Lee textos programados"| voice
        logic <-->|"Consulta y actualiza"| state
    end
    server -->|"Entrega los archivos de dist"| ui
    classDef frontend fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e;
    classDef engine fill:#dcfce7,stroke:#15803d,color:#14532d;
    classDef data fill:#fef3c7,stroke:#b45309,color:#78350f;
    classDef infrastructure fill:#f1f5f9,stroke:#475569,color:#0f172a;
    class ui,logic frontend;
    class graphics,voice engine;
    class catalog,state data;
    class server infrastructure;
```

### Tecnologías y su uso en el proyecto

| Área | Tecnología | Descripción y uso concreto | Archivo de referencia |
| --- | --- | --- | --- |
| Frontend · estructura | **HTML5** | Define la interfaz: panel de pacientes, controles, catálogo y ventanas de detalle mediante elementos `dialog`. | [index.html](dist/index.html) |
| Frontend · presentación | **CSS3** | Diseña la interfaz con Flexbox, Grid y media queries para adaptar los controles a distintos tamaños de pantalla. Incluye estilos para la preferencia de movimiento reducido. | [style.css](dist/style.css) |
| Frontend · programación | **JavaScript con módulos ES** | Implementa el recorrido del doctor, los perfiles de pacientes, la atención, las ventas de Cenaida, los obsequios y el visor con zoom. Manipula el DOM directamente. | [app.js](dist/app.js) |
| Motor gráfico | **Three.js 0.170.0** | Construye la escena mediante geometrías, materiales, luces, sombras y una cámara ortográfica. Los personajes y envases se generan con código. La biblioteca está incluida en el repositorio. | [app.js](dist/app.js) · [three.module.js](dist/vendor/three.module.js) |
| Renderizado | **WebGL, a través de Three.js** | Dibuja la clínica 3D utilizando la aceleración gráfica del navegador mediante `THREE.WebGLRenderer`. | [app.js](dist/app.js) |
| Animación e interacción | **APIs del navegador** | `requestAnimationFrame` actualiza la escena; los eventos de teclado y puntero permiten caminar, girar la cámara y seleccionar elementos. | [app.js](dist/app.js) |
| Voz | **Web Speech API** | `speechSynthesis` y `SpeechSynthesisUtterance` reproducen mensajes programados en español. Prioriza una voz `es-CO` cuando está disponible. | [app.js](dist/app.js) |
| Servidor local | **Python 3 · biblioteca estándar** | `ThreadingHTTPServer` y `SimpleHTTPRequestHandler` sirven `dist/` en `127.0.0.1`; `webbrowser` abre el juego. No procesa la lógica de ventas ni de pacientes. | [iniciar.py](iniciar.py) |
| Catálogo y recursos | **Objetos JavaScript, PNG y JPG** | El arreglo `CATALOG` define los 11 productos, sus presentaciones, páginas del brochure y rutas a fotografías. Los precios permanecen en `null` porque no se aportaron. | [catalog.js](dist/catalog.js) · [productos](dist/assets/products) |
| Tipografía | **Google Fonts: DM Sans y Manrope** | Aporta las familias tipográficas de la interfaz mediante una importación CSS. Hay fuentes alternativas si el servicio no está disponible. | [style.css](dist/style.css) |
| Integración opcional | **WebMCP · `document.modelContext`** | Registra herramientas para consultar el estado, controlar la simulación e iniciar entregas únicamente cuando el navegador expone esa API. Su funcionamiento en un navegador compatible está pendiente de validación. | [app.js](dist/app.js) |
| Versionado | **Git y GitHub** | Conservan el código, los recursos y el historial de cambios de este repositorio. | [Repositorio](https://github.com/KingDei/canencio-mundo-3d) |

### Backend y base de datos

| Componente | Estado actual | Implicación |
| --- | --- | --- |
| Backend de negocio | **No implementado** | La atención, las reglas de fidelidad y las entregas se resuelven en el navegador. |
| API de negocio | **No implementada** | No hay endpoints para registrar pacientes, inventarios o pagos. |
| Base de datos | **No implementada** | No se utiliza MySQL, PostgreSQL, SQLite ni otro motor de BD. |
| Persistencia local | **No implementada** | No se utiliza `localStorage`, `sessionStorage` ni IndexedDB. |
| Estado de la simulación | **Memoria JavaScript** | Las visitas y transacciones simuladas se pierden al recargar la página. |
| Datos del catálogo | **Archivo estático** | Los productos se modifican editando `dist/catalog.js` y sus imágenes. |

La voz es síntesis del navegador y los personajes siguen reglas programadas; no hay un modelo conversacional de IA conectado. La aplicación se ejecuta sin npm, compilación ni claves de API.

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
