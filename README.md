# ¡Regresa! - Plataforma de Mascotas Perdidas

Una aplicación web para ayudar a encontrar mascotas perdidas en tu comunidad.

## 🚀 Despliegue Rápido

### Opción 1: Vercel (Recomendado)

1. **Instalar Vercel CLI**
```bash
npm i -g vercel
```

2. **Login en Vercel**
```bash
vercel login
```

3. **Desplegar**
```bash
vercel
```

4. **Despliegue de Producción**
```bash
vercel --prod
```

### Opción 2: Netlify

1. **Crear build de producción**
```bash
npm run build
```

2. **Subir carpeta `out` a Netlify**

### Opción 3: Railway/Render

1. **Conectar tu repositorio GitHub**
2. **Configurar variables de entorno**
3. **Desplegar automáticamente**

## ⚙️ Configuración de Variables de Entorno

Crea un archivo `.env.local` para desarrollo:

```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=tu-secreto-aqui
DATABASE_URL="file:./dev.db"
```

Para producción:

```env
NEXTAUTH_URL=https://tu-dominio.vercel.app
NEXTAUTH_SECRET=tu-secreto-seguro-aqui
DATABASE_URL=tu-base-de-datos-produccion
```

## 🏃‍♂️ Ejecutar Localmente

1. **Instalar dependencias**
```bash
npm install
```

2. **Iniciar base de datos**
```bash
npm run db:push
```

3. **Iniciar desarrollo**
```bash
npm run dev
```

Visita `http://localhost:3000`

## 📱 Características

- 🐕 Reporte de mascotas perdidas
- 📍 Mapa interactivo de avistamientos
- 👥 Perfiles de usuarios
- 💬 Sistema de mensajería
- 📊 Estadísticas de la comunidad
- 🌙 Modo oscuro/claro
- 📱 Diseño responsive

## 🛠️ Stack Tecnológico

- **Frontend**: Next.js 15, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, Prisma ORM
- **Base de Datos**: SQLite (desarrollo) / PostgreSQL (producción)
- **Autenticación**: NextAuth.js
- **UI**: shadcn/ui, Lucide Icons
- **Mapas**: Leaflet
- **Estado**: Zustand, TanStack Query

## 📁 Estructura del Proyecto

```
src/
├── app/                 # App Router de Next.js
│   ├── api/            # Rutas de API
│   ├── components/     # Componentes de UI
│   ├── lib/            # Utilidades y configuración
│   └── types/          # Tipos de TypeScript
├── components/         # Componentes reutilizables
├── hooks/             # Custom hooks
└── styles/            # Estilos globales
```

## 🤝 Contribuir

1. Fork el proyecto
2. Crear una rama (`git checkout -b feature/nueva-funcionalidad`)
3. Commit cambios (`git commit -am 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Crear Pull Request

## 📄 Licencia

MIT License - ver archivo LICENSE para detalles