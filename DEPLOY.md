# 🚀 Desplegar en Vercel

## ⚠️ Nota sobre el Build Local en Windows

Si ves un error de permisos al hacer `npm run build` localmente:
```
Error: EPERM: operation not permitted, symlink
```

**Esto es normal en Windows** y no afecta el despliegue en Vercel. El build funcionará correctamente en los servidores de Vercel.

## Opción 1: Desde la Web (Recomendado y Más Fácil)

1. Ve a [vercel.com](https://vercel.com) y crea una cuenta
2. Click en "Add New Project"
3. Importa tu repositorio de GitHub (o sube los archivos)
4. Vercel detectará automáticamente que es un proyecto SvelteKit
5. Configura las **Variables de Entorno**:
   - Nombre: `VITE_API_URL`
   - Valor: `http://localhost:3000` (o la URL de tu backend si lo despliegas)
6. Click en "Deploy"

## Opción 2: Desde la CLI

### Instalación de Vercel CLI

```bash
npm install -g vercel
```

### Desplegar

```bash
# Desde la carpeta examen2parcialweb
vercel

# O para producción directamente
vercel --prod
```

Durante el proceso te pedirá:
- **Set up and deploy?** → Yes
- **Which scope?** → Tu cuenta
- **Link to existing project?** → No
- **Project name?** → `examen2parcialweb` (o el nombre que quieras)
- **Directory?** → `./` (presiona Enter)
- **Override settings?** → No

### Configurar Variables de Entorno

Después del primer despliegue:

```bash
# Agregar variable de entorno
vercel env add VITE_API_URL

# Valor: http://localhost:3000 (o URL de tu backend)
# Scope: Production (selecciona todas las opciones)
```

Luego redespliega:

```bash
vercel --prod
```

## 📝 Notas Importantes

### Backend en localhost

Si tu backend está en `localhost:3000`, la aplicación web desplegada **NO podrá conectarse** porque:
- Localhost solo funciona en tu computadora
- Vercel está en la nube

**Opciones:**
1. **Solo frontend público**: Los usuarios pueden ver la interfaz pero no hacer pedidos reales
2. **Desplegar también el backend**: Usar Railway, Render o similar para el backend
3. **Usar ngrok temporalmente**: Exponer tu localhost con `ngrok http 3000`

### Si despliegas el backend

Actualiza la variable de entorno en Vercel:

1. Ve a tu proyecto en vercel.com
2. Settings → Environment Variables
3. Edita `VITE_API_URL` con la URL de tu backend desplegado
4. Redespliega desde la web o con `vercel --prod`

## 🔗 Obtener la URL Pública

Después del despliegue:
- Vercel te dará una URL como: `https://examen2parcialweb.vercel.app`
- Copia esa URL para compartir tu aplicación

## ✅ Verificar el Despliegue

1. Abre la URL de Vercel
2. Navega a las diferentes páginas (/, /seller, /customer)
3. Si ves errores de conexión, verifica la variable `VITE_API_URL`

## 🐛 Troubleshooting

**Error: Failed to load resource**
- El backend no está accesible desde internet
- Verifica la URL en las variables de entorno

**Página en blanco**
- Revisa los logs en Vercel Dashboard
- Verifica que el build fue exitoso

**No se cargan los datos**
- El backend debe estar corriendo y ser accesible desde internet
- Verifica CORS en el backend (debe permitir el origen de Vercel)
