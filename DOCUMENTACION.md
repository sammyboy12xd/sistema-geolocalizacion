# Documentación Técnica - Grupo Moss geolocalización

## 1. Resumen del Proyecto

Plataforma web desarrollada para Grupo Moss que permite visualizar y gestionar en tiempo real la ubicación de practicantes y proyectos en Arequipa, Perú.

---

## 2. Tecnologías Utilizadas

| Categoría | Tecnología |
|-----------|-------------|
| Frontend | Next.js 16, React 19, TypeScript |
| Estilos | Tailwind CSS v4 |
| Componentes | shadcn/ui (Base UI + Radix) |
| Mapas | Leaflet + React-Leaflet |
| Charts | Recharts |
| Backend | Supabase (PostgreSQL + Auth) |
| Iconos | Lucide React |

---

## 3. Estructura del Proyecto

```
senati-mapas/
├── src/
│   ├── app/                    # Páginas Next.js
│   │   ├── dashboard/          # Panel principal
│   │   │   ├── page.tsx      # Dashboard con stats
│   │   │   ├── mapa/         # Mapa de geolocalización
│   │   │   ├── grupos/      # Lista de proyectos
│   │   │   └── configuracion/ # Ajustes
│   │   ├── login/            # Página de login
│   │   └── layout.tsx       # Layout global
│   ├── components/         # Componentes reutilizables
│   │   ├── ui/             # Componentes shadcn
│   │   ├── map-view.tsx     # Componente de mapa
│   │   └── theme/          # Toggle dark mode
│   └── lib/                # Utilidades
│       └── supabase.ts     # Cliente Supabase
├── public/                 # Archivos estáticos
├── package.json
└── next.config.*
```

---

## 4. Funcionalidades Implementadas

### 4.1 Autenticación
- Login con correo y contraseña
- Integración con Supabase Auth
- Tema oscuro/claro (persistido)

### 4.2 Dashboard
- Tarjetas de estadísticas (total proyectos, activos, practicantes, finalizados)
- Gráficos de evolución (barras y área)
- Mini mapa preview

### 4.3 Mapa de Geolocalización
- Mapa interactivo con Leaflet
- Marcadores personalizados por estado
- Panel flotante con filtros
- Modo pantalla completa

### 4.4 Proyectos Asignados
- Tabla con lista de proyectos
- Estados: Activo, En Desarrollo, Finalizado, Inactivo
- Modal para agregar nuevos proyectos
- Menú de acciones por fila

### 4.5 Configuración
- Cambio de perfil (nombre, email)
- Cambio de contraseña

---

## 5. Diseño

### 5.1 Estilo Visual
- Glassmorphism en elementos flotantes
- Bordes sutiles con transparência
- Tema oscuro por defecto
- Gradientes suaves

### 5.2 Paleta de Colores
- Primario: Azul/violeta (configurable en variables CSS)
- Fondos: Grises con opacidad
- Estados: Verde (activo), Naranja (desarrollo), Gris (finalizado)

---

## 6. Base de Datos (Supabase)

### Tabla: proyectos
| Columna | Tipo | Descripción |
|---------|------|-------------|
| id | uuid | Identificador único |
| nombre | text | Nombre del proyecto |
| practicante | text | Nombre del practicante |
| tipo | text | Tipo (Fullstack, Frontend, etc.) |
| direccion | text | Dirección física |
| estado | text | Estado del proyecto |
| latitud | numeric | Latitud GPS |
| longitud | numeric | Longitud GPS |
| created_at | timestamp | Fecha de creación |

---

## 7. Instalación y Ejecución

```bash
# Clonar el proyecto
git clone <repo-url>
cd senati-mapas

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env.local
# Editar .env.local con credenciales de Supabase

# Ejecutar en desarrollo
npm run dev

# Generar build de producción
npm run build
npm start
```

### Variables de entorno (.env.local)
```
NEXT_PUBLIC_SUPABASE_URL=tu_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=tu_supabase_key
```

---

## 8. Capturas [AÑADIR IMÁGENES AQUÍ]

### 8.1 Pantalla de Login
[Insertar screenshot de login aquí]

### 8.2 Dashboard
[Insertar screenshot del dashboard aquí]

### 8.3 Mapa
[Insertar screenshot del mapa aquí]

### 8.4 Proyectos
[Insertar screenshot de la lista de proyectos aquí]

---

## 9. Problemas Conocidos y Soluciones

- **Error de hidratación (button nested)**: Los componentes de Base UI (Dialog, Sheet, DropdownMenu) no soportan `asChild`. Solución: Pasar className directamente al Trigger en lugar de envolver un button.

- ** SSR con Leaflet**: El mapa requiere cliente. Usar dynamic import con ssr: false o componente wrapper.

---

## 10. Trabajo Futuro

- [ ] Integrar GPS real de los practicantes
- [ ] Notificaciones en tiempo real
- [ ] Reportes PDF/Excel
- [ ] App móvil progresiva (PWA)
- [ ] Chat interno
- [ ] Historial de ubicaciones

---

## 11. Referencias

- [Documentación Next.js](https://nextjs.org)
- [Base UI](https://base-ui.com)
- [Supabase](https://supabase.com)
- [Leaflet](https://leafletjs.com)

---

*Proyecto desarrollado para Grupo Moss - Arequipa, Perú*
*2026*