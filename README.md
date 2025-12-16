# Tienda Online - Frontend SvelteKit

Aplicación web frontend para una tienda online con áreas separadas para vendedores y clientes.

## 🚀 Tecnologías

- **SvelteKit** - Framework de Svelte
- **Vite** - Build tool
- **JavaScript** - Lenguaje de programación

## 📋 Requisitos Previos

- Node.js (v18 o superior)
- npm o yarn
- Backend API corriendo en `http://localhost:3000`

## 🔧 Instalación

1. Instalar dependencias:
```bash
npm install
```

2. Configurar variables de entorno:

El archivo `.env` ya está configurado para conectarse al backend en localhost:

```env
VITE_API_URL=http://localhost:3000
```

## 🏃‍♂️ Ejecutar la aplicación

### Modo desarrollo:
```bash
npm run dev
```

La aplicación estará disponible en: `http://localhost:5173`

### Build para producción:
```bash
npm run build
```

### Preview de producción:
```bash
npm run preview
```

## 📱 Funcionalidades

### Página Principal (`/`)
- Vista de bienvenida
- Navegación a área de vendedor o cliente

### Área de Vendedor (`/seller`)
- **Gestión de Artículos:**
  - Listar todos los artículos
  - Agregar nuevos artículos
  - Eliminar artículos
  - Ver stock disponible

- **Ver Pedidos:**
  - Lista de todos los pedidos recibidos
  - Información del cliente (nombre, dirección, teléfono)
  - Detalles del pedido (artículo, cantidad, fecha)

### Área de Cliente (`/customer`)
- **Catálogo de Productos:**
  - Ver artículos disponibles
  - Ver precios y stock
  - Seleccionar artículos

- **Realizar Pedidos:**
  - Seleccionar cantidad
  - Ingresar datos personales (nombre, dirección, teléfono)
  - Confirmar pedido
  - Ver total a pagar

## 🎨 Características de UI

- Diseño responsive
- Navegación intuitiva
- Formularios validados
- Mensajes de error y éxito
- Actualización en tiempo real del stock
- Grid de productos
- Tarjetas de pedidos

## 🌐 Despliegue

### Opciones de despliegue gratuito:

1. **Vercel** (Recomendado para SvelteKit)
   ```bash
   npm install -g vercel
   vercel
   ```

2. **Netlify**
   ```bash
   npm install -g netlify-cli
   netlify deploy
   ```

3. **Cloudflare Pages**
   - Conectar repositorio de GitHub
   - Configurar build: `npm run build`
   - Configurar directorio de salida: `build`

### Configuración para producción:

Actualizar `.env` o configurar variables de entorno en la plataforma de despliegue:

```env
VITE_API_URL=https://tu-api-backend.com
```

**Importante:** Si el backend está en localhost, solo funcionará localmente. Para despliegue completo, el backend también debe estar publicado.

## 📝 Estructura del Proyecto

```
src/
├── routes/
│   ├── +layout.svelte        # Layout principal con navegación
│   ├── +page.svelte          # Página de inicio
│   ├── seller/
│   │   └── +page.svelte      # Área del vendedor
│   └── customer/
│       └── +page.svelte      # Área del cliente
├── lib/
│   └── assets/               # Recursos estáticos
└── app.html                  # Template HTML base
```

## 🔗 API Integration

El frontend se comunica con el backend a través de fetch API:

- `GET /items` - Cargar productos
- `POST /items` - Crear producto
- `DELETE /items/:id` - Eliminar producto
- `GET /orders` - Cargar pedidos
- `POST /orders` - Crear pedido

## 🐛 Troubleshooting

**Error de conexión con la API:**
- Verificar que el backend esté corriendo
- Verificar la URL en `.env`
- Verificar CORS en el backend

**El build falla:**
- Limpiar cache: `rm -rf .svelte-kit node_modules`
- Reinstalar: `npm install`
- Intentar build nuevamente: `npm run build`

## 📦 Adapter

El proyecto usa `@sveltejs/adapter-auto` que detecta automáticamente la plataforma de despliegue. Para plataformas específicas, puedes cambiar el adapter en `svelte.config.js`:

- `@sveltejs/adapter-vercel` - Para Vercel
- `@sveltejs/adapter-netlify` - Para Netlify
- `@sveltejs/adapter-cloudflare` - Para Cloudflare Pages
- `@sveltejs/adapter-node` - Para servidor Node.js
