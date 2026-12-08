# Kusi - Catálogo Virtual de Peluches y Regalos (Avance de Proyecto)

**Curso:** Construcción y Evolución de Software  
**Tecnologías:** JavaScript (Node.js/Express, Vue.js 3), HTML5, CSS3  
**Ubicación:** `D:\catalogo-peluches`

---

## 📌 1. Estructura del Proyecto

El proyecto está diseñado bajo una arquitectura desacoplada en dos capas (Frontend y Backend) para facilitar la mantenibilidad y evolución continua solicitada en el curso:

```text
D:\catalogo-peluches\
│
├── backend\
│   ├── data\
│   │   └── peluches.json    # Fuente de datos inicial (fácil de evolucionar a SQL/NoSQL)
│   ├── server.js            # API REST con Express (endpoints de catálogo y filtros)
│   └── package.json         # Dependencias del servidor (express, cors)
│
├── frontend\
│   ├── index.html           # Estructura del catálogo con Vue 3 CDN
│   ├── css\
│   │   └── styles.css       # Estilos limpios, modernos y responsivos
│   └── js\
│       └── app.js           # Lógica reactiva en Vue 3 y consumo de la API
│
└── README.md                # Documentación del avance
```

---

## 🚀 2. Cómo Ejecutar el Avance

### Paso 1: Iniciar el Backend (Node.js)
Abre una terminal (PowerShell o CMD) en la carpeta del backend:
```bash
cd D:\catalogo-peluches\backend
npm install
npm start
```
*El servidor se iniciará en `http://localhost:3000` y mostrará los endpoints disponibles.*

### Paso 2: Ver el Frontend
Tienes dos opciones:
1. **Con el backend encendido:** Abre tu navegador y ve a `http://localhost:3000`.
2. **Sin el backend encendido:** Simplemente haz doble clic sobre el archivo [index.html](file:///D:/catalogo-peluches/frontend/index.html). El frontend cargará automáticamente los datos de respaldo (sincronizados con `backend/data/peluches.json`).

---

## 🧸 3. Características Desarrolladas en este Avance

- **Presentación de Peluches:**
  - Imagen del producto.
  - Nombre y descripción.
  - **Dimensiones:** Alto, Ancho y Profundidad (especificado en los requisitos).
  - **Costo:** Precio regular y cálculo automático con descuento.
  - **Disponibilidad/Stock:** Indicador visual de existencias.

- **Backend (API REST):**
  - `GET /api/peluches`: Lista general y permite filtros por query params (`?categoria=...` o `?conDescuento=true`).
  - `GET /api/peluches/:id`: Consulta individual por ID.
  - `GET /api/categorias`: Retorna las categorías activas.

- **Frontend con Vue 3:**
  - Reactividad pura y directa mediante CDN (sin configuraciones complejas de build).
  - Filtrado por secciones en tiempo real. Secciones principales: **Peluches**, **Regalos** y **Navidad** (además de "Todas las secciones").
  - Switch para filtrar únicamente productos en oferta.
  - **Carrito de compras:** botón "Agregar al carrito" en cada tarjeta, contador en el encabezado y panel del carrito con cantidades editables, precios con descuento, subtotales y total.
  - **Pedido por WhatsApp:** botón "Finalizar compra por WhatsApp" que abre `https://wa.me/51999400862?text=...` (mostrado como +51 999400862) con el detalle del pedido: productos, cantidades, precios y total. El número se configura en la constante `NUMERO_WHATSAPP` de `frontend/js/app.js`.
  - **Nuestras Referencias:** sección antes del pie de página con una pasarela horizontal (auto-desplazamiento continuo, deslizable y con botones anterior/siguiente) de fotos de entregas reales. Se prepararon 8 espacios con rutas `img/ref-1.jpeg` … `img/ref-8.jpeg` en `frontend/img/`; mientras no existan los archivos, se muestra un placeholder limpio.
  - **Contacto / redes sociales:** un único pie de página con "Contáctanos" y logos clicables de WhatsApp (`https://wa.me/51999400862`) y Facebook. La URL de Facebook es de ejemplo y se reemplaza en la constante `URL_FACEBOOK` de `frontend/js/app.js`.

---

## 📈 4. Puntos Clave de Evolución (Para sustentar al Docente)

Para el curso de **Construcción y Evolución de Software**, puedes sustentar cómo este avance inicial fue pensado para escalar:

1. **Evolución de la Persistencia (Base de Datos):**
   - Actualmente los datos residen en `data/peluches.json`. Gracias al desacoplamiento en `server.js`, la función `obtenerPeluches()` puede reemplazarse por consultas a **PostgreSQL / MySQL / MongoDB** sin tocar el frontend.

2. **Evolución Funcional (Próximos Sprints):**
   - **Secciones dinámicas:** El frontend consume `/api/categorias`, por lo que agregar una nueva categoría en la base de datos se refleja de inmediato en los filtros.
   - **Descuentos y Ofertas:** Cada producto ya cuenta con el atributo `descuento` en porcentaje y lógica de cálculo.
   - **Carrito de compras:** Ya implementado con un array reactivo en el frontend (`carrito` en `app.js`); el pedido se envía por WhatsApp.
   - **Autenticación y CRUD:** Endpoints `POST`, `PUT`, `DELETE` protegidos por tokens JWT para un panel de administración.
