# 🧭 Tema 1

## ✅ 0) Requisitos y Verificación Rápida

### Versiones Recomendadas

- Node ≥ **18**
- Next.js **15** (App Router, carpeta `app/`)
- Tailwind CSS **v4** (`@import "tailwindcss";` en `globals.css`)

### Comandos Útiles

```bash
npm run dev         # Inicia el servidor de desarrollo
npm run build       # Compila para producción
npm run start       # Ejecuta el build
npm run lint        # Revisión con ESLint
npm run typecheck   # Verifica los tipos con TypeScript
```

### Estructura Base del Proyecto

```text
app/
├─ layout.tsx        # Root layout (html, body, UI global)
├─ page.tsx          # Página raíz '/'
├─ (marketing)/      # Segmentos opcionales
├─ globals.css       # Tailwind v4 + tokens de diseño
public/
```

---

## 🏗️ 1) Estructura del App Router — Verificación

### Checklist

-

### Ejemplo de `app/layout.tsx`

```tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "My App",
  description: "Next.js App Router + Tailwind v4",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="es">
      <body className="min-h-screen bg-white antialiased text-gray-900">
        {/* Navbar global */}
        <header className="border-b">
          <nav className="mx-auto max-w-7xl px-4 py-3">
            <ul className="flex items-center gap-4">
              <li>
                <a className="hover:underline" href="/">
                  Home
                </a>
              </li>
              <li>
                <a className="hover:underline" href="/about">
                  About
                </a>
              </li>
              <li>
                <a className="hover:underline" href="/products">
                  Products
                </a>
              </li>
            </ul>
          </nav>
        </header>
        <main id="main" className="mx-auto max-w-7xl px-4 py-8">
          {children}
        </main>
        <footer className="mt-16 border-t">
          <div className="mx-auto max-w-7xl px-4 py-6 text-sm text-gray-500">
            © {new Date().getFullYear()} My App
          </div>
        </footer>
      </body>
    </html>
  );
}
```

### Ejemplo de Página

```tsx
// app/page.tsx
export default function HomePage() {
  return (
    <section className="space-y-4">
      <h1 className="text-3xl md:text-4xl font-bold">Welcome</h1>
      <p className="text-gray-600">App Router + Tailwind v4 baseline.</p>
    </section>
  );
}
```

---

## 🔗 2) Navegación — `next/link` y Navegación Programática

### Checklist

-

### Navbar con Ruta Activa

```tsx
"use client";
import Link from "next/link";
import { usePathname } from "next/navigation";

const nav = [
  { href: "/", label: "Home" },
  { href: "/about", label: "About" },
  { href: "/products", label: "Products" },
];

export function Navbar() {
  const pathname = usePathname();
  return (
    <nav aria-label="Primary" className="mx-auto max-w-7xl px-4 py-3">
      <ul className="flex items-center gap-4">
        {nav.map((item) => {
          const active = pathname === item.href;
          return (
            <li key={item.href}>
              <Link
                href={item.href}
                className={`px-2 py-1 rounded hover:underline ${
                  active ? "bg-gray-900 text-white" : "text-gray-700"
                }`}
                aria-current={active ? "page" : undefined}
              >
                {item.label}
              </Link>
            </li>
          );
        })}
      </ul>
    </nav>
  );
}
```

### Navegación Programática

```tsx
"use client";
import { useRouter } from "next/navigation";

export function GoToCartButton() {
  const router = useRouter();
  return (
    <button
      onClick={() => router.push("/cart")}
      className="inline-flex items-center justify-center px-4 py-2 rounded-md bg-black text-white"
    >
      Go to Cart
    </button>
  );
}
```

---

## ⚙️ 3) Props y Comunicación entre Componentes

### Checklist

-

### Ejemplo: Card Reutilizable (Server Component)

```tsx
import { ReactNode } from "react";

export function Card({
  title,
  children,
}: {
  title: string;
  children: ReactNode;
}) {
  return (
    <section className="rounded-lg border bg-white p-6 shadow-sm">
      <h3 className="text-lg font-semibold">{title}</h3>
      <div className="mt-2 text-gray-700">{children}</div>
    </section>
  );
}
```

### Ejemplo: Client Component Interactivo

```tsx
"use client";
import { useState } from "react";

export function Counter({ initial = 0 }: { initial?: number }) {
  const [count, setCount] = useState(initial);
  return (
    <div className="inline-flex items-center gap-3">
      <button
        className="px-3 py-1 rounded bg-gray-200"
        onClick={() => setCount((c) => c - 1)}
      >
        -
      </button>
      <span className="tabular-nums">{count}</span>
      <button
        className="px-3 py-1 rounded bg-gray-900 text-white"
        onClick={() => setCount((c) => c + 1)}
      >
        +
      </button>
    </div>
  );
}
```

---

## 🎨 4) Tailwind CSS v4 — Configuración Base Correcta

### Checklist

-

### Ejemplo: `globals.css`

```css
@import "tailwindcss";

@theme {
  --font-display: "Poppins", ui-sans-serif, system-ui;
  --color-brand-500: hsl(210 90% 55%);
  --color-brand-600: hsl(210 90% 45%);
}

html {
  color-scheme: light dark;
}

:root {
  --background: white;
  --foreground: #0a0a0a;
}

body {
  font-family: var(--font-display);
}

@layer utilities {
  .focus-ring {
    @apply focus:outline-2 focus:outline-offset-2 focus:outline-[var(--color-brand-500)];
  }
}
```

---

## 🧪 5) Pruebas Funcionales (Smoke Tests)

1. **Rutas:** visita `/`, `/about`, `/products`, `/products/42` → deben renderizar correctamente.
2. **Prefetch:** pasa el mouse sobre los enlaces del navbar → observa `prefetch` en la pestaña Network.
3. **Accesibilidad:** navega con `Tab` → el foco debe ser visible.
4. **Props:** la `Card` y el `Counter` deben funcionar correctamente.
5. **Build:** ejecuta `npm run build` sin errores.

---

## 📚 Referencias Oficiales

- **Next.js** · [Layouts & Pages (App Router)](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- **Next.js** · [Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- **Next.js** · [useRouter (App)](https://nextjs.org/docs/app/api-reference/functions/use-router)
- **Next.js** · [Metadata y OG Images](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)
- **Tailwind CSS v4** · [Guía para Next.js](https://tailwindcss.com/docs/guides/nextjs)
- **Tailwind CSS v4** · [Theme & Tokens](https://tailwindcss.com/docs/theme)

---

**✅ Resultado esperado:** Un proyecto funcional, accesible y bien estructurado con App Router, navegación fluida, componentes tipados y Tailwind CSS v4 correctamente configurado.
