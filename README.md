<p align="center">
  <img src="https://raw.githubusercontent.com/AndyCG03/andy_clemente_portfolio/main/public/projects/card-lupi-pet.webp" alt="Lupi Pet" width="100%">
</p>

<h1 align="center">Lupi Pet</h1>

<p align="center">Tienda para mascotas con pedidos por WhatsApp</p>

Tienda en línea para mascotas con catálogo, blog y panel de administración. El carrito termina el pedido por WhatsApp.

**Stack:** Node.js, Express, Handlebars y SQLite (sql.js).

## Ejecutar

```bash
npm install
npm run dev    # desarrollo, http://localhost:3000
npm start      # producción
```

## Configuración

- **WhatsApp:** el número está en `routes/api.js`, con el formato `521` más 10 dígitos (México).
- **Panel:** está en `/backoffice`. Cambia la contraseña desde `/backoffice/password` antes de publicar.

## Estructura

```
Lupi-Pet/
├── server.js             # Entrada principal
├── db/
│   ├── database.js       # Acceso a SQLite
│   └── lupi.db           # Base de datos
├── routes/
│   ├── index.js          # Páginas
│   ├── api.js            # Carrito y pedido por WhatsApp
│   └── backoffice.js     # Administración
├── views/                # Plantillas Handlebars
├── uploads/              # Imágenes de productos
└── public/               # CSS y JavaScript
```

## Páginas

| Ruta | Descripción |
|---|---|
| `/` | Inicio |
| `/tienda` | Catálogo |
| `/producto/:id` | Detalle del producto |
| `/blog` | Blog |
| `/contacto` | Contacto |
| `/backoffice` | Administración |
| `/api/checkout` | Pedido por WhatsApp |

Los productos se agregan desde **Panel → Productos → Nuevo producto**. Las tablas son `products`, `categories` y `blog_posts`.

---

<p align="center">
  <sub>Desarrollado por <a href="https://andyclemente.com"><b>Andy Clemente Gago</b></a><br>
  <a href="https://andyclemente.com">andyclemente.com</a> · <a href="https://github.com/AndyCG03">GitHub</a> · <a href="https://www.linkedin.com/in/andy-clemente-gago/">LinkedIn</a></sub>
</p>
