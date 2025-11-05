# 🎨 Tema 6

## **Buenas Prácticas Visuales con Tailwind CSS v4 y shadcn/ui**

> **Objetivo:** aprender a mantener coherencia visual, escalabilidad y accesibilidad en el diseño mediante la correcta aplicación de tipografía, color, espaciado, jerarquía y componentes reutilizables.

---

## 🧭 1) Importancia de las Buenas Prácticas Visuales

Las buenas prácticas visuales permiten construir interfaces **claras, profesionales y consistentes**.  
Tailwind CSS v4 y shadcn/ui facilitan mantener una identidad visual coherente basada en **tokens de diseño** y **componentes reutilizables**.

### Beneficios principales

- Mejora la **experiencia del usuario (UX)**.
- Facilita la **escalabilidad del proyecto**.
- Aumenta la **legibilidad** y **accesibilidad**.
- Refuerza la identidad de marca.

---

## 🔤 2) Consistencia Tipográfica

### Recomendaciones

- Define tus fuentes y escalas en `@theme` (Tailwind v4):

  ```css
  @theme {
    --font-display: "Poppins", ui-sans-serif, system-ui;
    --font-body: "Inter", ui-sans-serif, system-ui;
  }
  ```

- Mantén jerarquía clara entre títulos y texto base:
  ```html
  <h1 class="text-4xl md:text-6xl font-bold tracking-tight font-display">
    Bienvenido a EcoStore
  </h1>
  <p class="text-base md:text-lg text-gray-600 font-body">
    Productos sostenibles con estilo.
  </p>
  ```

### Tip

Usa utilidades como `tracking-tight`, `leading-relaxed`, `text-balance` para mejorar la legibilidad.

---

## 📐 3) Espaciado y Ritmo Visual

- Usa escalas coherentes: `4, 8, 12, 16, 24, 32px`.
- Evita medidas arbitrarias como `mt-[13px]`.
- Usa clases `space-y-` y `gap-` para separar elementos:
  ```html
  <section class="py-16 md:py-24 space-y-8">
    <h2 class="text-3xl font-bold">Nuestros Valores</h2>
    <p class="max-w-prose text-gray-600">
      Creamos productos éticos y duraderos.
    </p>
  </section>
  ```

### Tip

El **ritmo vertical** (espaciado entre secciones) es clave para un diseño armónico.

---

## 🎨 4) Paleta de Colores y Contraste

Define los colores de marca con variables CSS en `@theme`:

```css
@theme {
  --color-brand-500: hsl(210 90% 55%);
  --color-brand-600: hsl(210 90% 45%);
}
```

Usa las variables en tus componentes:

```html
<button
  class="bg-[var(--color-brand-500)] hover:bg-[var(--color-brand-600)] text-white px-6 py-3 rounded-lg"
>
  Comprar
</button>
```

📏 **Contraste mínimo recomendado:** 4.5:1 (según WCAG AA)

Verifica tu paleta en [https://contrast-ratio.com/](https://contrast-ratio.com/)

---

## 🧱 5) Jerarquía Visual y Composición

Establece una jerarquía clara mediante **tamaño, peso y color**.  
Agrupa contenido visualmente con **Card**, **Section** y **Container**.

```tsx
import { Card, CardContent } from "@/components/ui/card";

export function FeatureSection() {
  return (
    <section className="grid grid-cols-1 md:grid-cols-3 gap-6 max-w-6xl mx-auto">
      {[1, 2, 3].map((i) => (
        <Card key={i}>
          <CardContent className="p-6 space-y-2">
            <h3 className="text-xl font-semibold">Característica {i}</h3>
            <p className="text-gray-600">
              Descripción breve de la característica.
            </p>
          </CardContent>
        </Card>
      ))}
    </section>
  );
}
```

---

## 💡 6) Diseño Limpio y Mantenible

### Organización de clases

Agrupa las utilidades por tipo:

```html
<button
  class="inline-flex items-center justify-center px-6 py-3 rounded-lg
         font-semibold text-white bg-[var(--color-brand-500)] hover:bg-[var(--color-brand-600)]
         focus:outline-2 focus:outline-brand-300 transition"
>
  Comprar Ahora
</button>
```

### Uso de `@layer components`

Crea clases personalizadas para mantener consistencia:

```css
@layer components {
  .btn-primary {
    @apply px-6 py-3 rounded-lg font-semibold text-white bg-[var(--color-brand-500)] hover:bg-[var(--color-brand-600)];
  }
}
```

---

## 🧩 7) Accesibilidad Visual

- Asegura foco visible con `focus:` y `focus-visible:`.
- Usa tamaños de texto adecuados (`text-base` o más grandes).
- No dependas solo del color: usa iconos o texto adicional.
- Verifica contraste en modo claro y oscuro.

```html
<input
  type="text"
  placeholder="Buscar"
  class="border border-gray-300 focus:ring-2 focus:ring-brand-500 rounded-md p-2"
/>
```

---

## 🧪 8) Ejercicio Práctico

**Objetivo:** aplicar coherencia visual a una landing page.

1. Define fuentes y colores en `@theme`.
2. Crea una sección _Hero_, una cuadrícula de _Cards_ y un _Footer_.
3. Usa componentes `Button` y `Card` de shadcn/ui.
4. Asegura jerarquía visual y contraste adecuado.
5. Prueba en móvil, tablet y desktop.

**Resultado esperado:** una página visualmente consistente, accesible y responsive.

---

## 📚 9) Recursos Oficiales

- [Tailwind CSS v4 Theme](https://tailwindcss.com/docs/theme)
- [Next.js Styling Guide](https://nextjs.org/docs/app/building-your-application/styling)
- [shadcn/ui Documentation](https://ui.shadcn.com/docs)
- [A11y Project Checklist](https://www.a11yproject.com/checklist)

---

**✅ Resultado esperado:** dominar las buenas prácticas visuales para mantener coherencia, legibilidad y accesibilidad en proyectos construidos con Next.js, Tailwind CSS v4 y shadcn/ui.
