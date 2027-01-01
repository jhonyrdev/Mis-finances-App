# FinanceApp

## Descripción

FinanceApp es una aplicación web para organizar las finanzas personales. Permite registrar ingresos y gastos, distribuir el presupuesto entre necesidades, gastos y ahorros, administrar metas de ahorro y consultar resúmenes y análisis de actividad.

Los datos financieros se guardan en el almacenamiento local del navegador (`localStorage`); la aplicación no requiere un servidor o una base de datos para funcionar.

## Arquitectura de software

La aplicación sigue una arquitectura de cliente único (SPA), organizada por responsabilidades:

- **Vistas:** páginas de inicio de sesión, panel, necesidades, gastos, ahorros, análisis y configuración.
- **Componentes:** elementos reutilizables de interfaz, modales, tarjetas y gráficos.
- **Enrutamiento:** Vue Router carga las vistas según la ruta y controla el acceso según el estado de autenticación local.
- **Estado:** Pinia centraliza el estado financiero y lo persiste en `localStorage`.
- **Servicios y utilidades:** encapsulan cálculos, reglas del presupuesto, alertas, constantes y traducciones.

## Stack

- Vue 3 con Composition API y componentes `*.vue`
- TypeScript
- Vite
- Pinia
- Vue Router
- Tailwind CSS
- Chart.js y vue-chartjs
- SweetAlert2
- pnpm

## Cómo se inicia el proyecto

Requisitos: Node.js y pnpm instalados.

```bash
pnpm install
pnpm dev
```

Vite mostrará en la terminal la URL local para abrir la aplicación. Para generar y previsualizar la versión de producción:

```bash
pnpm build
pnpm preview
```

## Créditos

Desarrollado por [@jhonyrdev](https://github.com/jhonyrdev).

© <!-- YEAR -->2027 FinanceApp
