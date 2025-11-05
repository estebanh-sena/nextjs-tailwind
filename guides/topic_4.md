# 🧩 Tema 4

## **Creación de Componentes UI con shadcn/ui y Tailwind CSS v4**

> **Objetivo:** aprender a integrar y personalizar componentes reutilizables usando **shadcn/ui** junto con **Tailwind CSS v4**, manteniendo coherencia visual, accesibilidad y diseño responsive.

---

## 🎯 1) ¿Qué es shadcn/ui?

**shadcn/ui** es un sistema de componentes **open-source** basado en **Radix UI** y estilizado con **Tailwind CSS**, diseñado para que **tú construyas tu propia librería de componentes**, en lugar de depender de una librería externa cerrada.

**Características principales:**

- Código abierto y editable (no un paquete, sino componentes que copias a tu proyecto).
- Basado en buenas prácticas de accesibilidad (ARIA, roles, foco visible, teclado).
- Compatible con **Next.js**, **TypeScript** y **Tailwind CSS v4**.
- Perfecto para construir un **design system escalable**.

📘 Fuente oficial: [https://ui.shadcn.com/docs](https://ui.shadcn.com/docs)

---

## ⚙️ 2) Instalación y Configuración

### Paso 1: Instalar shadcn/ui CLI

```bash
npx shadcn-ui@latest init
```

Esto creará la estructura `components/ui/` y configurará Tailwind si aún no está instalado.

### Paso 2: Añadir un Componente

```bash
npx shadcn-ui@latest add button card input
```

Esto copiará los componentes seleccionados dentro de `components/ui/` con su propio CSS y configuración.

📁 Estructura resultante:

```text
components/
├─ ui/
│  ├─ button.tsx
│  ├─ card.tsx
│  ├─ input.tsx
│  └─ ...
```

---

## 🧱 3) Creación de un Componente Personalizado

### Ejemplo: Botón de acción

```tsx
// components/ui/button.tsx
import * as React from "react";
import { Slot } from "@radix-ui/react-slot";
import { cn } from "@/lib/utils";

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  asChild?: boolean;
}

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : "button";
    return (
      <Comp
        ref={ref}
        className={cn(
          "inline-flex items-center justify-center rounded-md text-sm font-medium",
          "bg-[var(--color-brand-500)] text-white hover:bg-[var(--color-brand-600)]",
          "focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--color-brand-500)]",
          "disabled:opacity-50 disabled:pointer-events-none",
          className
        )}
        {...props}
      />
    );
  }
);
Button.displayName = "Button";
```

### Ejemplo de uso

```tsx
// app/page.tsx
import { Button } from "@/components/ui/button";

export default function Home() {
  return (
    <main className="flex flex-col items-center justify-center min-h-screen gap-6">
      <h1 className="text-4xl font-bold">Componentes con shadcn/ui</h1>
      <Button>Botón Primario</Button>
      <Button className="bg-gray-900 hover:bg-gray-800">
        Botón Secundario
      </Button>
    </main>
  );
}
```

---

## 🎨 4) Creación de un Componente Card

```tsx
// components/ui/card.tsx
import * as React from "react";
import { cn } from "@/lib/utils";

export function Card({
  className,
  children,
}: React.HTMLAttributes<HTMLDivElement>) {
  return (
    <div className={cn("rounded-lg border bg-white shadow-sm p-6", className)}>
      {children}
    </div>
  );
}
```

### Ejemplo de uso

```tsx
// app/products/page.tsx
import { Card } from "@/components/ui/card";

export default function ProductsPage() {
  const products = [
    { name: "Producto A", description: "Descripción breve." },
    { name: "Producto B", description: "Más detalles del producto." },
  ];

  return (
    <section className="grid grid-cols-1 md:grid-cols-2 gap-6 p-6">
      {products.map((p) => (
        <Card key={p.name}>
          <h3 className="text-xl font-semibold">{p.name}</h3>
          <p className="text-gray-600 mt-2">{p.description}</p>
        </Card>
      ))}
    </section>
  );
}
```

---

## 🧠 5) Buenas Prácticas

- Define variables globales (`@theme`) para colores y radios de borde.
- Usa `cn()` (className merge) para extender clases dinámicamente.
- Mantén componentes accesibles (foco, roles, labels ARIA).
- No modifiques directamente los componentes generados; extiende o sobreescribe.
- Usa componentes como **bloques base** en tu design system.

---

## 🧩 6) Ejercicio Práctico

**Objetivo:** Crear una mini interfaz con componentes reutilizables.

1. Añade componentes `button`, `card`, `input` con `npx shadcn-ui@latest add`.
2. Personaliza sus colores usando tus variables de marca.
3. Crea una página `/contact` con un formulario dentro de un `Card`.
4. Usa `Button` para enviar y `Input` para los campos.

**Resultado esperado:** un conjunto de componentes coherentes con tu branding, accesibles y visualmente consistentes.

---

## 📚 Referencias Oficiales

- [shadcn/ui Documentation](https://ui.shadcn.com/docs)
- [Radix UI Primitives](https://www.radix-ui.com/docs/primitives/overview/introduction)
- [Tailwind CSS v4 Documentation](https://tailwindcss.com/docs)
- [Next.js + Tailwind Guide](https://nextjs.org/docs/app/building-your-application/styling)

---

**✅ Resultado esperado:** Comprender el flujo de trabajo con shadcn/ui, crear y personalizar componentes accesibles y coherentes con el sistema de diseño del proyecto.
