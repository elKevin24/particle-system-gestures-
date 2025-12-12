# 🌌 Interactive 3D Particle System with Hand Gestures

Sistema de partículas 3D interactivo controlado por gestos de manos en tiempo real usando Three.js y MediaPipe Hands.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Three.js](https://img.shields.io/badge/Three.js-0.150.0-black.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-orange.svg)

## 🎯 Características

- ✨ **10,000 partículas** renderizadas en tiempo real
- 👋 **8 gestos detectables** por cada mano
- 🎨 **4 esquemas de color** dinámicos (Normal, Arcoiris, Fuego, Océano)
- 🔄 **Control de rotación** en 3 ejes (X, Y, Z)
- 📏 **Escala y expansión** ajustables en tiempo real
- 📊 **Dashboard en vivo** con métricas del sistema
- 🎥 **Vista previa de cámara** con detección visual

## 🖐️ Gestos Disponibles

### **Mano Izquierda (Control de Rotación)**

| Gesto | Acción |
|-------|--------|
| ✊ **Puño** | Resetear rotación a valores por defecto |
| 👍 **Pulgar Arriba** | Aumentar velocidad de rotación |
| 👎 **Pulgar Abajo** | Reducir velocidad de rotación |
| ✌️ **Victoria** | Invertir dirección de rotación |
| 🤘 **Rock** | Activar/desactivar rotación en eje Z |
| ☝️ **Apuntar** | Pausar/reanudar rotación automática |
| 🖐️ **Mano Abierta** | Controlar escala del sistema (0.5x - 2.5x) |

### **Mano Derecha (Control de Partículas)**

| Gesto | Acción |
|-------|--------|
| 👍 **Pulgar Arriba** | Aumentar tamaño de partículas |
| 👎 **Pulgar Abajo** | Reducir tamaño de partículas |
| ✌️ **Victoria** | Cambiar esquema de color |
| 👌 **OK** | Resetear todo el sistema |
| 🖐️ **Mano Abierta** | Controlar expansión (1x - 4x) |

## 🚀 Inicio Rápido

### Opción 1: Abrir directamente
```bash
# Simplemente abre el archivo en tu navegador
open particle-system.html
```

### Opción 2: Servidor local (recomendado)
```bash
# Python 3
python -m http.server 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

Luego accede a `http://localhost:8000/particle-system.html`

### Opción 3: Live Server (VS Code)
1. Instala la extensión "Live Server"
2. Click derecho en `particle-system.html`
3. Selecciona "Open with Live Server"

## 📋 Requisitos

- Navegador moderno con soporte para:
  - WebGL
  - getUserMedia API
  - ES6+
- Cámara web funcional
- Conexión a internet (para cargar CDN)

### Navegadores Compatibles
- ✅ Chrome 80+
- ✅ Firefox 75+
- ✅ Safari 13+
- ✅ Edge 80+

## 🛠️ Tecnologías

- **Three.js** (0.150.0) - Renderizado 3D
- **MediaPipe Hands** - Detección de manos y landmarks
- **WebGL** - Aceleración por GPU
- **JavaScript ES6+** - Lógica de la aplicación

## 📊 Arquitectura

```
┌─────────────────┐
│   WebCam Input  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  MediaPipe API  │ ──► Hand Landmarks (21 puntos por mano)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Gesture Engine  │ ──► Detecta 8 gestos diferentes
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Three.js Scene │ ──► Actualiza 10,000 partículas
└─────────────────┘
```

## 🎨 Esquemas de Color

1. **Normal**: Colores vibrantes cyan/magenta
2. **Arcoiris**: Gradiente de espectro completo
3. **Fuego**: Tonos naranja/rojo
4. **Océano**: Azules y cyan

## 🔧 Configuración Avanzada

### Modificar cantidad de partículas
```javascript
const particleCount = 10000; // Línea 143
```

### Ajustar sensibilidad de gestos
```javascript
// Línea 500 - Umbral de debounce
if (now - lastGestureTime < 500) return; // Reducir para más sensibilidad
```

### Cambiar velocidad de rotación por defecto
```javascript
let rotationSpeedX = 0.001; // Línea 187
let rotationSpeedY = 0.002; // Línea 188
```

## 🐛 Solución de Problemas

### La cámara no se activa
- Verifica permisos del navegador
- Usa HTTPS o localhost
- Comprueba que no esté siendo usada por otra app

### Gestos no se detectan
- Mejora la iluminación
- Mantén las manos en el encuadre
- Calibra la distancia (40-80cm de la cámara)

### Bajo rendimiento
- Reduce `particleCount`
- Cierra otras pestañas del navegador
- Actualiza drivers de GPU

## 📝 Estructura del Proyecto

```
.
├── particle-system.html    # Aplicación completa (standalone)
├── README.md              # Este archivo
├── LICENSE                # Licencia MIT
└── .gitignore            # Archivos ignorados
```

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios mayores:

1. Fork el proyecto
2. Crea una rama (`git checkout -b feature/amazing-feature`)
3. Commit cambios (`git commit -m 'Add amazing feature'`)
4. Push a la rama (`git push origin feature/amazing-feature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

**Kevin** - [SAT Guatemala](https://portal.sat.gob.gt)

## 🙏 Agradecimientos

- [Three.js](https://threejs.org/) - Por el increíble framework 3D
- [MediaPipe](https://google.github.io/mediapipe/) - Por la detección de manos
- Comunidad open source

## 📸 Screenshots

### Panel de Control
El dashboard muestra en tiempo real:
- Estado de detección de cada mano
- Gesto actual reconocido
- Métricas de escala y expansión
- Estado de rotación
- Modo de color activo

### Vista de Cámara
Miniatura en vivo mostrando el feed de la webcam para facilitar el posicionamiento de las manos.

---

⭐ Si te gusta este proyecto, dale una estrella en GitHub!
