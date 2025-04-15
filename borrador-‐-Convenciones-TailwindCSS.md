# Convención Temas Personalizados en Tailwind CSS

## 1. 🌀 TailwindCSS v4.0

Tailwind CSS v4.0 introduce nuevas funcionalidades que permiten crear sistemas de temas claros, oscuros y personalizados de forma dinámica. Esta guía unifica las mejores prácticas para configurar temas utilizando `@theme`, `@custom-variant`, `@layer theme` y variables CSS compatibles con la configuración de `tailwind.config.js`.

### 1.1 ⚙️ Configuración del `src/index.css`

Se define las variantes personalizadas y el bloque de variables globales dentro del archivo CSS principal:

```css
@import "tailwindcss";

/* Variantes personalizadas para detectar temas */
@custom-variant dark (&:where(.dark, .dark *));
@custom-variant light (&:where(.light, .light *));

/* Variables por defecto (modo neutro o base) */
@theme {
  --color-bgContrast: #f9f9f9;
  --color-complementary: #ff9800;
  --color-cuaternary: #8e44ad;
  --color-primary: #3498db;
  --color-secondary: #2ecc71;
  --color-tertiary: #e74c3c;
  --color-transparent: transparent;
}

/* Sobreescritura de variables por tema */
@layer theme {
  .light {
    --color-bgContrast: #ffffff;
    --color-complementary: #ffb74d;
    --color-cuaternary: #9b59b6;
    --color-primary: #5dade2;
    --color-secondary: #58d68d;
    --color-tertiary: #ec7063;
  }

  .dark {
    --color-bgContrast: #1e1e1e;
    --color-complementary: #e68900;
    --color-cuaternary: #6c3483;
    --color-primary: #217dbb;
    --color-secondary: #27ae60;
    --color-tertiary: #c0392b;
  }
}
```

## 2. TailwindCSS v3.4.x

### 2.1 ⚙️ Configuración del `tailwind.config.js` para Colores Dinámicos

Tailwind con Temas Dinámicos (3.4.xx): Se reemplazan los colores base por variables personalizables:

```css
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        complementary: {
          DEFAULT: 'var(--color-complementary)',
          dark: 'var(--tw-complementary-dark)',
          tienda: 'var(--tw-complementary-tienda)',
        },
        primary: {
          DEFAULT: 'var(--color-primary)',
          dark: 'var(--tw-primary-dark)',
          tienda: 'var(--tw-primary-tienda)',
        },
        secondary: {
          DEFAULT: 'var(--color-secondary)',
          dark: 'var(--tw-secondary-dark)',
          tienda: 'var(--tw-secondary-tienda)',
        },
        tertiary: {
          DEFAULT: 'var(--color-tertiary)',
          dark: 'var(--tw-tertiary-dark)',
        },
        transparent: 'transparent',
      },
    },
  },
};
```

## 3. 🧑‍💻 Buenas Prácticas

✅ Usa kebab-case para nombres de clases personalizadas: `primary-dark`, `bg-primary-tienda`, etc.

🌗 Aplica las clases `.light` o `.dark` en la etiqueta `<body>` o `<html>` para activar el tema correspondiente.

♻️ Utiliza variables CSS para permitir cambio de tema en tiempo real y facilitar el mantenimiento.

🎨 Evita valores de color fijos como `#000` o `#fff`, y utiliza clases de color basadas en las variables.

