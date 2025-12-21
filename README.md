# Calculadora de Propinas

Aplicación web desarrollada con **React + TypeScript** que permite calcular el total de una cuenta incluyendo propina, seleccionar porcentajes personalizados y gestionar pedidos de forma clara e interactiva.

Este proyecto está pensado como una práctica de **componentes, manejo de estado, hooks personalizados y tipado fuerte con TypeScript**, siguiendo una estructura limpia y escalable.

---

## Tecnologías utilizadas

- **React**
- **TypeScript**
- **Vite**
- **Tailwind CSS**
- **pnpm** (gestor de dependencias)
- Arquitectura basada en componentes
- Hooks personalizados

> Tailwind CSS es utilizado como framework de estilos para un desarrollo rápido, consistente y responsivo.

---

## Estructura del proyecto

```text
src/
│
├── components/        # Componentes reutilizables de la interfaz
│   ├── MenuItem.tsx
│   ├── OrderContents.tsx
│   ├── OrderTotals.tsx
│   └── TipPercentageForm.tsx
│
├── data/              # Datos simulados
│   └── db.ts
│
├── helpers/           # Funciones auxiliares
│   └── index.ts
│
├── hooks/             # Hooks personalizados
│   └── useOrder.ts
│
├── types/             # Types TypeScript
│   └── index.ts
│
├── App.tsx            # Componente principal
├── main.tsx           # Punto de entrada
└── index.css          # Estilos globales
```

---

## Funcionalidades

- Agregar productos al pedido
- Eliminar productos del pedido
- Calcular subtotal automáticamente
- Seleccionar porcentaje de propina
- Calcular total a pagar en tiempo real
- Manejo de estado centralizado con hook personalizado

---

## Hook personalizado

El proyecto utiliza un hook personalizado `useOrder` para:

- Gestionar el estado del pedido
- Calcular totales
- Centralizar la lógica del negocio
- Mantener los componentes limpios y reutilizables

## Optimización de rendimiento

El proyecto utiliza `useMemo` para optimizar cálculos derivados del estado, como el subtotal, la propina y el total del pedido.

Estos valores solo se recalculan cuando cambian sus dependencias, evitando ejecuciones innecesarias en cada render y mejorando el rendimiento general de la aplicación.