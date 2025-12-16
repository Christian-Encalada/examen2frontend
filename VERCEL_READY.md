# 📦 Proyecto Listo para Vercel

Tu aplicación frontend está completamente configurada para Vercel.

## ✅ Lo que ya está hecho:

- ✅ Adapter de Vercel instalado y configurado
- ✅ Archivo `vercel.json` con configuración
- ✅ Variables de entorno configuradas
- ✅ Build optimizado para producción

## 🚀 Para Desplegar:

### Opción más fácil: Desde la web de Vercel

1. Ve a [vercel.com](https://vercel.com)
2. Inicia sesión o crea cuenta (gratis)
3. Click en "Add New Project"
4. Sube la carpeta `examen2parcialweb` (o conecta GitHub)
5. Configura la variable de entorno:
   - **Nombre:** `VITE_API_URL`
   - **Valor:** `http://localhost:3000`
6. Click en "Deploy"

### Alternativa: CLI de Vercel

```bash
npm install -g vercel
cd examen2parcialweb
vercel
```

## 📝 Después del Despliegue:

Vercel te dará una URL como:
```
https://examen2parcialweb-xxxxx.vercel.app
```

**Esa es tu URL pública para compartir** ✨

## 💡 Nota sobre el Backend:

El backend está configurado para localhost (`http://localhost:3000`), así que:
- La aplicación web se verá perfecta
- Los datos solo funcionarán si el backend está corriendo localmente
- Para datos reales en producción, necesitarías desplegar el backend también

Pero para propósitos de demostración, el frontend público es suficiente.

Ver [DEPLOY.md](./DEPLOY.md) para instrucciones detalladas.
