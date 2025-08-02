# Guía Detallada de Animaciones - Todo App

## Tipos de Animaciones Implementadas

### 1. Animaciones de Entrada y Salida

#### 1.1 Fade In/Out

```javascript
// Para nuevas tareas que aparecen
const fadeInAnimation = {
  from: { opacity: 0 },
  to: { opacity: 1 },
  duration: 300,
  easing: "easeOut",
};

// Para tareas que se eliminan
const fadeOutAnimation = {
  from: { opacity: 1 },
  to: { opacity: 0 },
  duration: 200,
  easing: "easeIn",
};
```

#### 1.2 Slide In/Out

```javascript
// Slide desde abajo para nuevas tareas
const slideInFromBottom = {
  from: { translateY: 50, opacity: 0 },
  to: { translateY: 0, opacity: 1 },
  duration: 400,
  easing: "spring",
};

// Slide hacia la derecha para eliminar
const slideOutToRight = {
  from: { translateX: 0, opacity: 1 },
  to: { translateX: 300, opacity: 0 },
  duration: 300,
  easing: "easeInOut",
};
```

### 2. Micro-interacciones

#### 2.1 Button Press Animation

```javascript
// Efecto de presión en botones
const buttonPressAnimation = {
  pressed: {
    scale: 0.95,
    duration: 100,
    easing: "easeOut",
  },
  released: {
    scale: 1.0,
    duration: 150,
    easing: "spring",
  },
};
```

#### 2.2 Checkbox Animation

```javascript
// Animación al marcar/desmarcar tarea
const checkboxAnimation = {
  check: {
    scale: [1, 1.2, 1],
    duration: 300,
    easing: "bounce",
  },
  uncheck: {
    scale: [1, 0.8, 1],
    duration: 200,
    easing: "easeOut",
  },
};
```

### 3. Animaciones de Lista

#### 3.1 Staggered List Animation

```javascript
// Animación escalonada para cargar lista
const staggeredListAnimation = {
  container: {
    staggerChildren: 100, // 100ms entre cada item
  },
  item: {
    from: { opacity: 0, translateY: 20 },
    to: { opacity: 1, translateY: 0 },
    duration: 300,
    easing: "easeOut",
  },
};
```

#### 3.2 Reorder Animation

```javascript
// Para reordenar tareas (drag & drop futuro)
const reorderAnimation = {
  duration: 300,
  easing: "easeInOut",
  layout: true, // Anima cambios de posición automáticamente
};
```

### 4. Animaciones de Estado

#### 4.1 Task Completion Animation

```javascript
// Cuando se completa una tarea
const taskCompletionAnimation = {
  sequence: [
    {
      // Primero escala
      scale: 1.05,
      duration: 150,
      easing: "easeOut",
    },
    {
      // Luego vuelve a normal con color
      scale: 1.0,
      backgroundColor: "success",
      duration: 200,
      easing: "easeIn",
    },
    {
      // Finalmente aplica strikethrough
      textDecorationLine: "line-through",
      opacity: 0.7,
      duration: 100,
    },
  ],
};
```

#### 4.2 Edit Mode Animation

```javascript
// Cuando entra en modo edición
const editModeAnimation = {
  borderColor: "primary",
  borderWidth: 2,
  backgroundColor: "surface",
  duration: 200,
  easing: "easeOut",
};
```

### 5. Animaciones de Tema

#### 5.1 Theme Switch Animation

```javascript
// Transición suave entre temas
const themeSwitchAnimation = {
  backgroundColor: {
    from: "currentTheme.background",
    to: "newTheme.background",
    duration: 400,
    easing: "easeInOut",
  },
  textColor: {
    from: "currentTheme.text",
    to: "newTheme.text",
    duration: 400,
    easing: "easeInOut",
  },
};
```

#### 5.2 Toggle Switch Animation

```javascript
// Animación del switch de tema
const toggleSwitchAnimation = {
  thumb: {
    translateX: isLight ? 0 : 20,
    duration: 200,
    easing: "easeOut",
  },
  track: {
    backgroundColor: isLight ? "lightColor" : "darkColor",
    duration: 200,
    easing: "easeOut",
  },
};
```

### 6. Animaciones de Carga

#### 6.1 Loading Skeleton

```javascript
// Skeleton loading para datos
const skeletonAnimation = {
  opacity: [0.3, 0.7, 0.3],
  duration: 1500,
  repeat: -1, // Infinito
  easing: "easeInOut",
};
```

#### 6.2 Pull to Refresh

```javascript
// Animación de pull to refresh
const pullToRefreshAnimation = {
  pullDown: {
    translateY: [0, 60],
    duration: 300,
    easing: "easeOut",
  },
  release: {
    rotate: "360deg",
    duration: 500,
    easing: "linear",
  },
};
```

### 7. Animaciones Avanzadas

#### 7.1 Floating Action Button (FAB)

```javascript
// FAB con animaciones complejas
const fabAnimations = {
  // Aparición inicial
  entrance: {
    scale: [0, 1.2, 1],
    rotate: [0, 180, 360],
    duration: 600,
    easing: "spring",
  },

  // Hover/Press
  press: {
    scale: 0.9,
    elevation: 8,
    duration: 100,
  },

  // Floating effect
  float: {
    translateY: [-2, 2, -2],
    duration: 2000,
    repeat: -1,
    easing: "easeInOut",
  },
};
```

#### 7.2 Swipe Actions

```javascript
// Animaciones para swipe actions
const swipeAnimations = {
  // Revelar acciones al hacer swipe
  revealActions: {
    translateX: [-80, 0],
    duration: 200,
    easing: "easeOut",
  },

  // Acción de eliminar
  deleteAction: {
    backgroundColor: "error",
    scale: [1, 1.1, 0],
    duration: 400,
    easing: "easeInOut",
  },
};
```

## Implementación Técnica

### Librerías Utilizadas

1. **React Native Animated API**: Para animaciones básicas
2. **React Native Reanimated**: Para animaciones complejas y performantes
3. **React Native Gesture Handler**: Para gestos y swipes

### Estructura de Archivos de Animación

```
styles/
├── animations.js          // Configuraciones base
├── transitions.js         // Transiciones entre pantallas
├── microInteractions.js   // Micro-interacciones
└── themeAnimations.js     // Animaciones específicas de tema
```

### Configuración de Performance

```javascript
// Configuración para optimizar rendimiento
const animationConfig = {
  useNativeDriver: true, // Usar driver nativo cuando sea posible
  isInteraction: false, // No bloquear interacciones
  duration: 300, // Duración estándar
  easing: Easing.out(Easing.ease),
};
```

## Cronología de Implementación

### Fase 1: Animaciones Básicas

- [x] Fade in/out para tareas
- [x] Button press animations
- [x] Basic transitions

### Fase 2: Micro-interacciones

- [x] Checkbox animations
- [x] Swipe gestures
- [x] Loading states

### Fase 3: Animaciones Avanzadas

- [x] Theme transitions
- [x] Staggered animations
- [x] Complex FAB animations

### Fase 4: Optimización

- [x] Performance tuning
- [x] Reduced motion support
- [x] Battery optimization

## Consideraciones de Accesibilidad

### Reduced Motion

```javascript
// Respetar preferencias de movimiento reducido
const respectsReducedMotion = AccessibilityInfo.isReduceMotionEnabled();

const animationDuration = respectsReducedMotion ? 0 : 300;
```

### Focus Management

```javascript
// Mantener focus durante animaciones
const maintainFocusDuringAnimation = {
  onAnimationStart: () => {
    // Preservar estado de focus
  },
  onAnimationEnd: () => {
    // Restaurar focus si es necesario
  },
};
```

## Testing de Animaciones

### Unit Tests

- Verificar que las animaciones se ejecuten
- Comprobar duraciones y valores finales
- Testear interrupciones de animaciones

### Performance Tests

- Medir FPS durante animaciones
- Verificar uso de memoria
- Comprobar tiempo de respuesta

---

Esta guía proporciona un framework completo para implementar animaciones fluidas y profesionales en la aplicación Todo.
