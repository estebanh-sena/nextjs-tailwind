# 📱 Tema 3

## **Diseño Responsive Paso a Paso con Tailwind CSS v4**

> **Objetivo:** aplicar el diseño _mobile-first_ utilizando las utilidades responsivas de Tailwind CSS v4, comprendiendo el funcionamiento de los breakpoints, flexbox, grid y las nuevas capacidades de container queries.

---

## 🧭 1) Fundamentos del Diseño Responsive

El diseño responsive permite que una interfaz se **adapte automáticamente** a diferentes tamaños de pantalla (móvil, tablet, desktop).  
Tailwind CSS está diseñado bajo el principio **mobile-first**, es decir:

- Las clases **sin prefijo** se aplican a móviles por defecto.
- Las clases con **prefijos (`sm:`, `md:`, `lg:`, `xl:`...)** se aplican desde ese tamaño hacia arriba.

**Ejemplo:**

```html
<p class="text-center md:text-left lg:text-lg">
  Este texto se centra en móvil y se alinea a la izquierda en pantallas grandes.
</p>
```

---

## 📏 2) Breakpoints en Tailwind CSS v4

Tailwind define breakpoints predeterminados (pueden personalizarse con `@theme`):
| Prefijo | Tamaño mínimo | Dispositivo típico |
|----------|----------------|--------------------|
| `sm:` | 640px | Teléfonos grandes |
| `md:` | 768px | Tablets |
| `lg:` | 1024px | Laptops |
| `xl:` | 1280px | Monitores grandes |
| `2xl:` | 1536px | Pantallas extra grandes |

**Ejemplo práctico:**

```html
<div class="bg-gray-100 p-4 sm:p-6 md:p-8 lg:p-12">
  Contenedor con padding adaptativo según pantalla.
</div>
```

---

## 🧱 3) Construcción de Layouts Adaptativos

### A. Usando Flexbox

```html
<div class="flex flex-col md:flex-row gap-4">
  <div class="flex-1 bg-gray-200 p-4">Columna 1</div>
  <div class="flex-1 bg-gray-300 p-4">Columna 2</div>
</div>
```

➡️ En móvil, las columnas se apilan (`flex-col`). En pantallas medianas, se alinean horizontalmente (`md:flex-row`).

### B. Usando Grid

```html
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
  <div class="bg-white p-6 shadow rounded">Card 1</div>
  <div class="bg-white p-6 shadow rounded">Card 2</div>
  <div class="bg-white p-6 shadow rounded">Card 3</div>
</div>
```

➡️ En móvil se muestra una columna, en tablet dos, y en desktop tres.

---

## 🧩 4) Container Queries (Novedad v4)

Tailwind v4 introduce soporte nativo para _container queries_, que permiten aplicar estilos basados en el tamaño del contenedor, no del viewport.

**Ejemplo:**

```html
<div class="@container">
  <div class="bg-blue-500 text-white p-4 @sm:bg-green-500">
    Cambia de color si el contenedor es >= 640px.
  </div>
</div>
```

Para usarlas, asegúrate de incluir `@container` en el contenedor padre.

---

## 🎨 5) Ejemplo Completo: Página Responsive

```tsx
// app/page.tsx
export default function HomePage() {
  return (
    <main className="flex flex-col items-center px-4 sm:px-8 lg:px-16 py-12">
      <section className="text-center max-w-3xl">
        <h1 className="text-4xl sm:text-5xl lg:text-6xl font-bold mb-6">
          Diseños Responsivos con Tailwind v4
        </h1>
        <p className="text-gray-600 text-base sm:text-lg lg:text-xl">
          Aprende a construir interfaces que se adaptan perfectamente a
          cualquier dispositivo.
        </p>
      </section>

      <section className="mt-12 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 w-full max-w-6xl">
        {Array.from({ length: 3 }).map((_, i) => (
          <div
            key={i}
            className="bg-white p-6 rounded-lg shadow hover:shadow-lg transition"
          >
            <h3 className="font-semibold text-xl mb-2">Tarjeta {i + 1}</h3>
            <p className="text-gray-600">
              Contenido adaptable al tamaño de pantalla.
            </p>
          </div>
        ))}
      </section>
    </main>
  );
}
```

---

## 🧠 6) Buenas Prácticas Responsive

- Diseña **mobile-first**, luego amplía hacia pantallas grandes.
- Usa escalas de espaciado (`p-`, `m-`, `gap-`) coherentes.
- Aprovecha las utilidades `max-w-`, `min-h-`, `flex-1` para layouts fluidos.
- Verifica legibilidad: tipografía y contraste deben adaptarse.
- Usa `dark:` o `@container` para contextos específicos.
- Prueba tu app en herramientas como DevTools (modo responsive).

---

## 🧪 7) Laboratorio Sugerido

**Actividad:** Crea una sección _Hero_ y una cuadrícula de tarjetas responsive.

1. Sección Hero con título, subtítulo y botón (centrados en móvil, alineados en desktop).
2. Cuadrícula de 3 tarjetas adaptables: 1 columna en móvil, 2 en tablet, 3 en desktop.
3. Aplica transiciones suaves (`transition`, `hover:`) y sombras coherentes.
4. Verifica la responsividad en tamaños reales (360px, 768px, 1024px, 1440px).

**Resultado esperado:** una página completamente responsive, estética y coherente con el sistema de diseño definido en el Tema 2.

---

## 📚 Referencias Oficiales

- [Tailwind CSS Responsive Design](https://tailwindcss.com/docs/responsive-design)
- [Tailwind CSS Flexbox](https://tailwindcss.com/docs/flex)
- [Tailwind CSS Grid](https://tailwindcss.com/docs/grid-template-columns)
- [Container Queries (v4)](https://tailwindcss.com/blog/tailwindcss-v4)
- [Next.js Styling Docs](https://nextjs.org/docs/app/building-your-application/styling)

---

**✅ Resultado esperado:** Comprender y aplicar el diseño responsive _mobile-first_, construir layouts flexibles con Tailwind CSS v4 y verificar su adaptabilidad en múltiples dispositivos.
