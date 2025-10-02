# 🏨 Análisis de Pymes Hoteleras

Sistema de análisis de sostenibilidad y calidad para hoteles en Barranquilla, desarrollado con React, TypeScript y Vite.

## 🚀 Inicio Rápido

### Requisitos del Sistema
- Node.js 16+ 
- npm 8+
- Git configurado
- Editor de código (VS Code recomendado)

### Instalación en 3 pasos

#### 1. Instalar dependencias
```bash
npm install --force
```

#### 2. Ejecutar aplicación
```bash
npm run dev
```

#### 3. Abrir navegador
Ir a: `http://localhost:3000`

## 📊 Estructura del Proyecto

### Carpetas de Datos

#### `src/data/` - Datos de Configuración
- `config.json` - Configuraciones de la aplicación
- `hotels.json` - Datos de prueba de hoteles (no utilizado actualmente)
- `reviews.json` - Reseñas de prueba (no utilizado actualmente)

#### `src/data-scraping/` - Datos Reales
- `reseñas_google.json` - Reseñas reales de Google Maps (2.5MB)
- `reseñas_booking.json` - Reseñas reales de Booking.com (3.6MB)
- `reseñas_airbnb.json` - Reseñas reales de Airbnb (3.1MB)

### Configuración de Datos

#### `src/data/config.json`
```json
{
  "app": {
    "name": "Análisis de Pymes Hoteleras",
    "version": "1.0.0",
    "description": "Sistema de análisis de sostenibilidad y calidad para hoteles en Barranquilla"
  },
  "scraping": {
    "platforms": ["tripadvisor", "booking", "google"],
    "delay": 3000,
    "maxRetries": 3
  },
  "filters": {
    "sustainabilityMin": 0,
    "qualityMin": 0,
    "defaultPlatforms": ["tripadvisor", "booking", "google"]
  },
  "export": {
    "csvFilename": "analisis_hoteles_barranquilla.csv",
    "pdfFilename": "analisis_hoteles_barranquilla.pdf"
  },
  "ui": {
    "defaultTab": "control",
    "autoSwitchToResults": true
  }
}
```

## 🔧 Solución de Problemas

### Error: "vite no se reconoce"
```bash
npx vite
```

### Error: Dependencias no se instalan
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install --force
```

### Error: Puerto ocupado
La aplicación automáticamente usará el siguiente puerto disponible.

### Error: Módulos no se resuelven
Si aparece:
```
Module not found: Can't resolve '@radix-ui/react-tabs@1.1.3'
```

**Solución:** Quitar las especificaciones de versiones en las importaciones:
```typescript
// ❌ Incorrecto
import * as TabsPrimitive from "@radix-ui/react-tabs@1.1.3";

// ✅ Correcto
import * as TabsPrimitive from "@radix-ui/react-tabs";
```

### Error: No se puede descargar PDF
```bash
npm install jspdf html2canvas
```

Si aparece error de dependencias conflictivas:
```bash
npm install date-fns@3.6.0 jspdf html2canvas
```

### Error: Errores de TypeScript
```bash
npm install @types/react @types/react-dom --save-dev
```

## 📈 Funcionalidades

### Características Principales
- ✅ Análisis de sostenibilidad hotelera
- ✅ Evaluación de calidad de servicios
- ✅ Integración con múltiples plataformas (Google, Booking, Airbnb)
- ✅ Exportación a CSV y PDF
- ✅ Filtros avanzados
- ✅ Visualizaciones interactivas

### Plataformas Soportadas
- 🗺️ Google Maps
- 🏨 Booking.com
- 🏠 Airbnb

## 🛠️ Desarrollo

### Scripts Disponibles
```bash
npm run dev          # Desarrollo
npm run build        # Build de producción
npm run preview      # Preview del build
npm run lint         # Linter
```

### Estructura de Componentes
```
src/
├── components/          # Componentes React
│   ├── ui/             # Componentes de UI (shadcn/ui)
│   ├── ChartsSection.tsx
│   ├── ControlPanel.tsx
│   ├── Header.tsx
│   └── ResultsTable.tsx
├── data/               # Datos de configuración
├── data-scraping/       # Datos reales extraídos
├── utils/              # Utilidades
└── App.tsx             # Componente principal
```

## 🚀 Despliegue

### Build de Producción
```bash
npm run build
```

Los archivos estarán en la carpeta `dist/` y pueden servirse desde cualquier servidor web estático.

### Servidores Recomendados
- **Nginx** - Para producción
- **Apache** - Alternativa
- **Vercel/Netlify** - Para despliegue automático

## 📊 Monitoreo y Mantenimiento

### Verificar Estado
```bash
# Verificar que esté ejecutándose
curl http://localhost:3000

# Ver logs de la aplicación
# (Los logs aparecen en la terminal donde ejecutaste npm run dev)
```

### Actualizar Datos
1. Editar archivos JSON en `src/data/`
2. Los cambios se reflejan automáticamente (hot reload)
3. No se requiere reiniciar la aplicación

### Backup de Datos
```bash
# Crear backup de los datos
cp -r src/data/ backup/data-$(date +%Y%m%d)/
```

## ✅ Verificación de Funcionamiento

### Checklist de Verificación
- [ ] Aplicación carga sin errores
- [ ] Se ven los datos de hoteles
- [ ] Las pestañas funcionan correctamente
- [ ] No hay errores en consola del navegador
- [ ] Los filtros funcionan
- [ ] La exportación a PDF/CSV funciona

## 👥 Gestión del Equipo

### Onboarding de Nuevos Desarrolladores
1. Compartir este README
2. Verificar que tengan Node.js instalado
3. Guiarlos en la instalación de dependencias
4. Verificar que la aplicación funcione en su máquina

### Control de Versiones
- Usar ramas para features: `feature/nueva-funcionalidad`
- Merge a main solo después de testing
- Tag de versiones: `v1.0.0`, `v1.1.0`, etc.

## 📞 Soporte

### En caso de problemas:
1. Revisar esta documentación primero
2. Verificar logs de la aplicación
3. Consultar con el equipo
4. Documentar el problema para futuras referencias

### Recursos Adicionales:
- [Documentación de Vite](https://vitejs.dev/)
- [Documentación de React](https://react.dev/)
- [Documentación de TypeScript](https://www.typescriptlang.org/)
- [shadcn/ui Components](https://ui.shadcn.com/)

---

**Última actualización:** $(date)  
**Versión del proyecto:** 1.0.0  
**Desarrollado para:** Análisis de Pymes Hoteleras en Barranquilla

"# Panel-administrativo---Pymes-hoteleras" 
