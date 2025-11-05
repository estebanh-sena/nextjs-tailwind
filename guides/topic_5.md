# ♿ Tema 5

## **Accesibilidad y Estructura Semántica en Next.js + Tailwind CSS v4**

> **Objetivo:** aplicar principios de accesibilidad (a11y) y semántica HTML para crear interfaces inclusivas, usables y optimizadas en proyectos construidos con **Next.js** y **Tailwind CSS v4**.

---

## 🧭 1) Fundamentos de la Accesibilidad Web

La **accesibilidad (a11y)** busca que cualquier persona —independientemente de sus capacidades o limitaciones— pueda usar y entender tu sitio web.  
Esto incluye navegación por teclado, lectores de pantalla, contraste visual y estructura semántica correcta.

### Beneficios principales

- Mayor **usabilidad** para todos los usuarios.
- Mejor **SEO**, ya que los buscadores interpretan mejor tu contenido.
- Cumplimiento de los estándares **WCAG 2.2** (Web Content Accessibility Guidelines).

---

## 🧩 2) Estructura Semántica HTML Correcta

Usar etiquetas semánticas facilita que los usuarios y los lectores de pantalla comprendan la jerarquía del contenido.

### Estructura base recomendada

```html
<header>
  <nav>...</nav>
</header>
<main>
  <section>
    <h1>Título principal</h1>
    <p>Contenido...</p>
  </section>
</main>
<footer>© 2025 Mi Sitio</footer>
```

### Principales etiquetas semánticas

| Etiqueta    | Uso recomendado                            |
| ----------- | ------------------------------------------ |
| `<header>`  | Encabezado de página o sección             |
| `<nav>`     | Navegación principal o secundaria          |
| `<main>`    | Contenido único de la página               |
| `<section>` | Bloques temáticos de contenido             |
| `<article>` | Contenido independiente (post, card, etc.) |
| `<aside>`   | Contenido complementario                   |
| `<footer>`  | Pie de página global o de sección          |

---

## 🎯 3) Roles, Atributos ARIA y Buenas Prácticas

Los **atributos ARIA** (Accessible Rich Internet Applications) complementan la semántica cuando HTML por sí solo no es suficiente.

### Ejemplo de uso

```html
<button
  aria-label="Abrir menú principal"
  aria-expanded="false"
  aria-controls="menu"
>
  ☰
</button>
<nav id="menu" role="navigation">...</nav>
```

### Reglas básicas

- Usa **ARIA solo cuando sea necesario**.
- Asegúrate de que cada **input** tenga su **label**.
- Usa `role` para clarificar propósito si la etiqueta no lo define.
- Evita duplicar roles o atributos innecesarios.

---

## 🎨 4) Accesibilidad con Tailwind CSS v4

Tailwind incluye utilidades que ayudan a mejorar la accesibilidad visual y de interacción.

### Foco visible y navegación por teclado

```html
<button
  class="px-4 py-2 bg-brand-500 text-white rounded focus:outline-2 focus:outline-brand-300"
>
  Enviar
</button>
```

### Visibilidad solo para lectores de pantalla

```html
<a href="#main" class="sr-only focus:not-sr-only p-2 bg-brand-500 text-white">
  Saltar al contenido principal
</a>
```

### Control de contraste y modo oscuro

- Usa variables CSS para mantener contraste adecuado.
- Aplica clases `dark:` para temas oscuros.

**Ejemplo:**

```html
<p class="text-gray-700 dark:text-gray-300">
  Este texto es accesible en modo claro y oscuro.
</p>
```

---

## 🧱 5) Ejemplo Completo: Layout Accesible en Next.js

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="es">
      <body className="min-h-screen bg-white text-gray-900">
        <a
          href="#main"
          className="sr-only focus:not-sr-only p-2 bg-brand-500 text-white"
        >
          Saltar al contenido principal
        </a>
        <header className="border-b">
          <nav
            aria-label="Navegación principal"
            className="mx-auto max-w-7xl px-4 py-3"
          >
            <ul className="flex items-center gap-4">
              <li>
                <a href="/" className="hover:underline">
                  Inicio
                </a>
              </li>
              <li>
                <a href="/about" className="hover:underline">
                  Nosotros
                </a>
              </li>
              <li>
                <a href="/contact" className="hover:underline">
                  Contacto
                </a>
              </li>
            </ul>
          </nav>
        </header>
        <main id="main" className="mx-auto max-w-7xl px-4 py-8">
          {children}
        </main>
        <footer className="mt-16 border-t py-6 text-center text-sm text-gray-500">
          © {new Date().getFullYear()} Mi Sitio Accesible
        </footer>
      </body>
    </html>
  );
}
```

---

## 🧪 6) Checklist de Accesibilidad

✅ Todos los enlaces y botones son accesibles con `Tab`.  
✅ El foco es **visible** en todos los elementos interactivos.  
✅ El contenido tiene una jerarquía de encabezados correcta (`h1 > h2 > h3`).  
✅ Cada imagen incluye un atributo `alt`.  
✅ Los colores mantienen un contraste mínimo de **4.5:1**.  
✅ El sitio puede navegarse sin ratón.  
✅ Usa `lang="es"` en `<html>` para lectores de pantalla.

---

## 🧠 7) Buenas Prácticas Generales

- Escribe HTML semántico antes de pensar en estilos.
- Usa Tailwind solo para complementar la estructura semántica, no para reemplazarla.
- Evita el uso de `<div>` o `<span>` para elementos interactivos.
- Verifica la accesibilidad con herramientas como **Lighthouse**, **axe DevTools** o **WAVE**.
- Realiza pruebas de teclado en cada nuevo componente.

---

## 📚 8) Recursos Recomendados

- [A11y Project Checklist](https://www.a11yproject.com/checklist)
- [Tailwind CSS Screen Readers](https://tailwindcss.com/docs/screen-readers)
- [WAI-ARIA Roles](https://www.w3.org/WAI/ARIA/apg/)
- [Next.js Accessibility Guide](https://nextjs.org/docs/app/building-your-application/accessibility)

---

**✅ Resultado esperado:** comprender y aplicar principios de accesibilidad y estructura semántica en tu proyecto, asegurando que sea usable, inclusivo y cumpla con estándares web modernos.
