En el proyecto se implementó para el frontend una arquitectura Feature-based, la cual organiza el código del frontend en módulos que representan las principales funcionalidades del sistema. Cada módulo contiene los componentes, páginas y estilos relacionados con una funcionalidad específica, como autenticación, gestión de fincas y reservas. Esta organización permite mantener el código estructurado y facilita la navegación dentro del proyecto. Además, se incluye una carpeta de componentes compartidos para aquellos elementos reutilizables en diferentes partes de la aplicación, como el menú de navegación. De esta forma, la estructura del proyecto mantiene una separación clara entre funcionalidades, lo que contribuye a un desarrollo más ordenado y comprensible.
```
src/
 ├ app/
 │   ├ router.jsx
 │   └ api.js
 │
 ├ features/
 │   ├ auth/        (módulo de autenticación)
 │   ├ fincas/      (módulo de gestión de fincas)
 │   └ reservas/    (módulo de reservas y calendario)
 │
 ├ shared/
 │   └ components/ (componentes reutilizables)
 │
 ├ styles/
 │   └ global.css  (estilos globales)
 │
 ├ App.jsx
 └ main.jsx
```