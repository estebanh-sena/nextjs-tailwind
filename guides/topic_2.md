# 🎨 Tema 2

## **Introducción a la Filosofía de Tailwind CSS v4**

> **Objetivo:** comprender la filosofía _utility-first_, las novedades de Tailwind CSS v4 y la nueva configuración **CSS-first**, incluyendo el uso de `@theme`, variables de diseño y personalización visual.

---

## 🧩 1) Filosofía _Utility-First_

Tailwind CSS está diseñado bajo la filosofía **utility-first**, lo que significa que los estilos se construyen mediante **pequeñas clases de utilidad** directamente en el HTML o JSX, en lugar de escribir reglas CSS personalizadas.

### Ventajas del enfoque _utility-first_

- **Rapidez:** se construyen interfaces sin escribir CSS adicional.
- **Consistencia:** las utilidades provienen del mismo sistema de diseño.
- **Escalabilidad:** se evita la duplicación de estilos.
- **Mantenimiento:** no es necesario buscar reglas CSS dispersas, todo está visible en el markup.

**Ejemplo:**

```html
<button class="bg-blue-500 text-white px-4 py-2 rounded-md hover:bg-blue-600">
  Guardar
</button>
```

➡️ Este botón se compone de utilidades: color de fondo, color de texto, padding, borde redondeado y estado hover.

---

## 🧱 2) Cambios Clave en Tailwind CSS v4

La versión 4 introduce un cambio profundo en la configuración: ahora la filosofía es **CSS-first**.

### 🔄 Nuevo sistema de configuración

- Ya **no se requiere** `tailwind.config.js` o `tailwind.config.ts` de forma predeterminada.
- La personalización se realiza **dentro del CSS** usando la directiva `@theme`.
- El archivo JS de configuración puede seguir usándose, pero debe importarse explícitamente con `@config` si se necesita.

**Ejemplo:**

```css
@import "tailwindcss";

@theme {
  --color-brand-500: hsl(210, 90%, 55%);
  --color-brand-600: hsl(210, 90%, 45%);
  --font-display: "Poppins", ui-sans-serif, system-ui;
}
```

Esto define tus tokens visuales (colores, fuentes, espaciados) directamente en el CSS global.

### 📁 Estructura típica en v4

```text
app/
├─ globals.css  # contiene @import y @theme
├─ layout.tsx
└─ page.tsx
```

### 🧠 Importante

Si aún necesitas `tailwind.config.js`, debes indicarlo manualmente:

```css
@import "tailwindcss";
@config "./tailwind.config.js";
```

---

## 🎨 3) Uso de Variables de Diseño (Design Tokens)

Tailwind v4 convierte todas las escalas de diseño en **variables CSS** accesibles, por ejemplo:

- `--color-blue-500`
- `--spacing-4`
- `--font-sans`

Puedes crear tus propias variables para colores, tipografía y espaciado, como:

```css
@theme {
  --color-brand-500: hsl(200, 90%, 50%);
  --radius-lg: 1.25rem;
  --font-body: "Inter", ui-sans-serif, system-ui;
}
```

Y usarlas dentro de tus clases:

```html
<div
  class="bg-[var(--color-brand-500)] rounded-[var(--radius-lg)] p-6 text-white"
>
  Tarjeta de Marca
</div>
```

---

## ⚙️ 4) Ventajas del Sistema CSS-First

1. **Menos archivos y configuración**: todo vive en el CSS global.
2. **Tokens globales**: variables accesibles en todo el proyecto.
3. **Mejor compatibilidad con temas (dark mode, branding)**.
4. **Mayor rendimiento** gracias al motor nuevo (Tailwind Oxide).
5. **Soporte nativo para container queries y variables dinámicas.**

---

## 💡 5) Buenas Prácticas

- Usa `@theme` para centralizar tu sistema de diseño.
- Evita definir colores o tamaños fijos repetidamente.
- Utiliza variables (`var(--color-brand-500)`) para consistencia.
- Define tipografías, breakpoints y colores en el mismo bloque.
- Mantén `globals.css` como fuente única de verdad.

---

## 🧪 6) Ejemplo Práctico Completo

**globals.css**

```css
@import "tailwindcss";

@theme {
  --color-brand-500: hsl(210, 90%, 55%);
  --color-brand-600: hsl(210, 90%, 45%);
  --font-display: "Poppins", ui-sans-serif, system-ui;
  --radius-lg: 1.5rem;
}

html {
  color-scheme: light dark;
}
body {
  font-family: var(--font-display);
}
```

**Button.tsx**

```tsx
export function Button({ children }: { children: React.ReactNode }) {
  return (
    <button className="bg-[var(--color-brand-500)] hover:bg-[var(--color-brand-600)] text-white px-6 py-3 rounded-[var(--radius-lg)] transition">
      {children}
    </button>
  );
}
```

**Resultado:** un botón estilizado, coherente con tu sistema de marca, sin CSS adicional.

---

## 📚 Referencias Oficiales

- **Tailwind CSS v4 Blog (Novedades):** [tailwindcss.com/blog/tailwindcss-v4](https://tailwindcss.com/blog/tailwindcss-v4)
- **Configuración y Tokens:** [tailwindcss.com/docs/theme](https://tailwindcss.com/docs/theme)
- **Guía Next.js + Tailwind v4:** [tailwindcss.com/docs/guides/nextjs](https://tailwindcss.com/docs/guides/nextjs)

---

**✅ Resultado esperado:**
Comprender y aplicar la filosofía _utility-first_, crear un sistema visual personalizado con `@theme`, y configurar Tailwind CSS v4 sin depender de archivos de configuración externos.
