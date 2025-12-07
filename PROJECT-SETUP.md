🗂️ 1. Estructura General del Proyecto

Se usa una estructura de monorepo simple, donde frontend y backend conviven en el mismo repositorio, lo que facilita el trabajo para estudiantes y equipos pequeños.

uvol/
 ├── frontend/          # React + Vite + Tailwind
 │    ├── .eslintrc.cjs
 │    └── ...
 ├── backend/           # Node + Express
 │    ├── .eslintrc.cjs
 │    └── ...
 ├── .prettierrc        # Configuración global de Prettier
 ├── .prettierignore
 ├── .eslintignore
 ├── package.json       # Scripts, Husky y lint-staged
 └── ...

🧩 2. ESLint por Aplicación (Frontend & Backend)

Para mantener un código limpio y ordenado, se configuraron dos linters independientes:

👉 Frontend (frontend/.eslintrc.cjs)

Incluye:

Reglas para React

Accesibilidad con jsx-a11y

Reglas para hooks

Prettier integrado para evitar conflictos

👉 Backend (backend/.eslintrc.cjs)

Incluye:

Reglas enfocadas en Node

Buenas prácticas básicas

Integración con Prettier

Esto permite que cada entorno tenga reglas óptimas sin interferir con el otro.

🎨 3. Prettier Global

Se usa un único archivo /.prettierrc para unificar estilo en todo el proyecto, tanto frontend como backend.

Configuraciones principales:

Comillas simples

Sin punto y coma

Tabulación de 2 espacios

Sin trailing commas

También se agrega un .prettierignore para evitar formatear:

node_modules/
build/
dist/
.env

🚫 4. ESLint Ignore Global

El archivo /.eslintignore evita analizar archivos innecesarios:

node_modules/
dist/
build/
.env

🐶 5. Husky + lint-staged (Pre-Commit Automation)

Para asegurar que ningún commit rompa el código o tenga mala indentación, se configuró:

✔ Husky

Ejecuta un hook antes de cada commit.

✔ lint-staged

Solo revisa los archivos que están por commitearse (rápido y eficiente).

📦 6. package.json Configurado en la Raíz

Se agregaron:

Dependencias de desarrollo

ESLint + plugins de React y Node

Prettier

Husky

lint-staged

eslint-config-prettier

Scripts
"scripts": {
  "prepare": "husky",
  "lint": "eslint . --ext js,jsx,ts,tsx",
  "format": "prettier --write ."
}

Reglas de lint-staged
"lint-staged": {
  "*.{js,jsx,ts,tsx,json,md}": [
    "npm run lint",
    "npm run format"
  ]
}


⚠ No incluye "git add ." porque lint-staged maneja eso automáticamente.

🔧 7. Instalación y Activación de Husky

En la raíz del repo:

npm install
npx husky init


Esto crea el archivo:

.husky/pre-commit


Se modificó para que ejecute:

npx lint-staged

🧪 8. ¿Cómo funciona todo cuando hago un commit?

Editas archivos normalmente

git add .

git commit -m "mensaje"

Antes de que el commit se complete:

✔ ESLint revisa la calidad del código
✔ Prettier formatea automáticamente
✔ Si hay errores importantes, el commit se bloquea
✔ Solo los archivos modificados son analizados (rápido)

🎯 Beneficios de Esta Configuración

Estilo consistente entre todos los desarrolladores

Evita que código mal formateado llegue al repo

Previene errores comunes en React y Node

Facilita colaborar en equipo

Califica como un estándar real de empresas profesionales