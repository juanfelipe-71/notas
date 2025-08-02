# Sistema de Diseño - Todo App

## Paleta de Colores

### Tema Claro

```javascript
const lightTheme = {
  // Colores principales
  primary: "#6366F1", // Indigo vibrante
  primaryLight: "#818CF8", // Indigo claro
  primaryDark: "#4F46E5", // Indigo oscuro

  // Colores de fondo
  background: "#FFFFFF", // Blanco puro
  surface: "#F8FAFC", // Gris muy claro
  card: "#FFFFFF", // Blanco para cards

  // Colores de texto
  textPrimary: "#1E293B", // Gris oscuro
  textSecondary: "#64748B", // Gris medio
  textMuted: "#94A3B8", // Gris claro

  // Colores de estado
  success: "#10B981", // Verde
  warning: "#F59E0B", // Amarillo
  error: "#EF4444", // Rojo
  info: "#3B82F6", // Azul

  // Gradientes
  gradientPrimary: ["#6366F1", "#8B5CF6"], // Indigo a Púrpura
  gradientSuccess: ["#10B981", "#059669"], // Verde
  gradientCard: ["#FFFFFF", "#F8FAFC"], // Sutil para cards
};
```

### Tema Oscuro

```javascript
const darkTheme = {
  // Colores principales
  primary: "#818CF8", // Indigo más claro
  primaryLight: "#A5B4FC", // Indigo muy claro
  primaryDark: "#6366F1", // Indigo medio

  // Colores de fondo
  background: "#0F172A", // Azul muy oscuro
  surface: "#1E293B", // Azul oscuro
  card: "#334155", // Azul gris

  // Colores de texto
  textPrimary: "#F1F5F9", // Blanco suave
  textSecondary: "#CBD5E1", // Gris claro
  textMuted: "#94A3B8", // Gris medio

  // Colores de estado
  success: "#34D399", // Verde claro
  warning: "#FBBF24", // Amarillo claro
  error: "#F87171", // Rojo claro
  info: "#60A5FA", // Azul claro

  // Gradientes
  gradientPrimary: ["#818CF8", "#A78BFA"], // Indigo a Púrpura claro
  gradientSuccess: ["#34D399", "#10B981"], // Verde claro
  gradientCard: ["#334155", "#475569"], // Sutil para cards
};
```

## Tipografía

### Fuentes

- **Principal**: System font (San Francisco en iOS, Roboto en Android)
- **Monospace**: Para códigos o elementos técnicos

### Escalas de Texto

```javascript
const typography = {
  // Títulos
  h1: { fontSize: 32, fontWeight: "bold", lineHeight: 40 },
  h2: { fontSize: 24, fontWeight: "bold", lineHeight: 32 },
  h3: { fontSize: 20, fontWeight: "600", lineHeight: 28 },

  // Cuerpo
  body: { fontSize: 16, fontWeight: "normal", lineHeight: 24 },
  bodySmall: { fontSize: 14, fontWeight: "normal", lineHeight: 20 },

  // Elementos especiales
  button: { fontSize: 16, fontWeight: "600", lineHeight: 24 },
  caption: { fontSize: 12, fontWeight: "normal", lineHeight: 16 },
};
```

## Espaciado

### Sistema de Espaciado (múltiplos de 4)

```javascript
const spacing = {
  xs: 4, // 4px
  sm: 8, // 8px
  md: 16, // 16px
  lg: 24, // 24px
  xl: 32, // 32px
  xxl: 48, // 48px
};
```

## Componentes de UI

### Botones

```javascript
const buttonStyles = {
  // Botón principal
  primary: {
    backgroundColor: "primary",
    paddingVertical: 12,
    paddingHorizontal: 24,
    borderRadius: 12,
    elevation: 2,
    shadowColor: "primary",
    shadowOpacity: 0.3,
    shadowRadius: 8,
  },

  // Botón secundario
  secondary: {
    backgroundColor: "transparent",
    borderWidth: 2,
    borderColor: "primary",
    paddingVertical: 10,
    paddingHorizontal: 22,
    borderRadius: 12,
  },

  // Botón flotante (FAB)
  fab: {
    width: 56,
    height: 56,
    borderRadius: 28,
    backgroundColor: "primary",
    elevation: 6,
    shadowColor: "primary",
    shadowOpacity: 0.4,
    shadowRadius: 12,
  },
};
```

### Cards

```javascript
const cardStyles = {
  container: {
    backgroundColor: "card",
    borderRadius: 16,
    padding: 16,
    marginVertical: 8,
    elevation: 2,
    shadowColor: "#000",
    shadowOpacity: 0.1,
    shadowRadius: 8,
    shadowOffset: { width: 0, height: 2 },
  },

  // Card con gradiente
  gradient: {
    borderRadius: 16,
    padding: 16,
    marginVertical: 8,
    elevation: 4,
    shadowColor: "primary",
    shadowOpacity: 0.2,
    shadowRadius: 12,
  },
};
```

## Iconos

### Librería: @expo/vector-icons

- **Feather**: Para iconos de interfaz general
- **MaterialIcons**: Para acciones específicas
- **Ionicons**: Para navegación y estados

### Iconos Principales

```javascript
const icons = {
  // Acciones de tareas
  add: "plus",
  edit: "edit-2",
  delete: "trash-2",
  check: "check",
  uncheck: "square",

  // Navegación y UI
  menu: "menu",
  settings: "settings",
  theme: "moon", // o 'sun'
  search: "search",

  // Estados
  completed: "check-circle",
  pending: "clock",
  priority: "star",
};
```

## Animaciones

### Tipos de Animaciones

1. **Entrada/Salida**: FadeIn, SlideIn
2. **Interacción**: Scale, Bounce
3. **Transiciones**: Smooth transitions entre temas
4. **Micro-interacciones**: Ripple effects, button press

### Configuración de Animaciones

```javascript
const animations = {
  // Duración
  fast: 200,
  normal: 300,
  slow: 500,

  // Easing
  easeOut: 'easeOut',
  easeIn: 'easeIn',
  spring: 'spring',

  // Valores comunes
  scalePress: 0.95,
  fadeIn: { opacity: 0 } to { opacity: 1 },
  slideUp: { translateY: 50 } to { translateY: 0 },
}
```

## Layout y Estructura

### Contenedores Principales

```javascript
const layout = {
  container: {
    flex: 1,
    backgroundColor: "background",
    paddingHorizontal: 16,
  },

  header: {
    paddingTop: 60, // StatusBar + padding
    paddingBottom: 20,
    paddingHorizontal: 16,
  },

  content: {
    flex: 1,
    paddingHorizontal: 16,
  },

  footer: {
    paddingVertical: 20,
    paddingHorizontal: 16,
  },
};
```

## Estados de Componentes

### Estados Interactivos

- **Normal**: Estado por defecto
- **Pressed**: Al tocar (scale: 0.95)
- **Disabled**: Opacidad reducida (0.5)
- **Loading**: Spinner o skeleton

### Estados de Tareas

- **Pendiente**: Color normal
- **Completada**: Tachado + color success
- **Editando**: Borde destacado
- **Eliminando**: Animación de salida

## Responsive Design

### Breakpoints

```javascript
const breakpoints = {
  mobile: 0,
  tablet: 768,
  desktop: 1024,
};
```

### Adaptaciones

- **Mobile**: Layout vertical, FAB
- **Tablet**: Posible layout de dos columnas
- **Web**: Centrado con max-width

---

Este sistema de diseño garantiza una experiencia visual consistente y moderna con soporte completo para temas claro/oscuro.
