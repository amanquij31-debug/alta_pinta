# Alta Pinta — Catálogo web

Catálogo web de gorros, morrales, mochilas, billeteras y bandoleras, con **190 productos publicados**. El cliente explora, busca y consulta por WhatsApp. No tiene carrito, pagos ni backend.

**Demo:** https://altapinta-ivory.vercel.app

## Funcionalidades

- Catálogo general y páginas por categoría
- Buscador de productos
- Carga progresiva con botón “Cargar más”
- Consulta por WhatsApp desde cada producto, con enlace propio y vista previa de la foto
- Sección de contacto

## Tecnologías

| Área | Herramienta |
| --- | --- |
| Interfaz | React 18, React Router |
| Build | Vite |
| Procesamiento de imágenes | Node.js, Sharp |
| Despliegue | Vercel |

## Automatización de la carga de productos

Un script propio del proyecto genera el catálogo a partir de un CSV y carpetas de fotos, sin editar componentes:

1. Lee `productos.csv` (`categoria`, `nombre`, `descripcion`).
2. Empareja cada fila con las fotos de su categoría, según el orden.
3. Reduce las fotos nuevas a un máximo de 1000 px y las convierte a WebP.
4. Genera los datos del catálogo y una página por producto para compartir.

### Agregar productos

1. Agrega las filas al final de su categoría en `productos.csv`.
2. Coloca las fotos en `fotos-originales/<categoria>/`, en el mismo orden. Si la carpeta aún no existe, incluye también las fotos anteriores de esa categoría.
3. Ejecuta `npm run generar-productos`.
4. Revisa el resultado con `npm run dev`.

## Ejecución local

Requiere Node.js 18 o superior.

```bash
git clone https://github.com/amanquij31-debug/alta_pinta.git
cd alta_pinta
npm install
npm run dev
```

Abre http://localhost:5173

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Versión de producción en `dist/` |
| `npm run preview` | Vista previa de la versión de producción |
| `npm run generar-productos` | Regenera el catálogo |

## Estructura

```
src/
  components/   Componentes de la interfaz
  pages/        Inicio, catálogo, categoría y búsqueda
  data/         Configuración, textos y productos generados
public/         Fotos y páginas de producto
scripts/        Generador del catálogo
productos.csv   Lista de productos
```

## Configuración

- `src/data/config.js`: WhatsApp, Instagram y dirección del sitio.
- `src/data/content.js`: textos informativos y horario.

## Autor

**Junior Amanqui** — [GitHub](https://github.com/amanquij31-debug)
