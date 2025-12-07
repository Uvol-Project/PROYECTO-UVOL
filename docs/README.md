# Uvol — Red Social de Voluntariado

Este documento resume todo el contexto, configuraciones, tecnologías, dependencias y estructura actual del proyecto **Uvol Web**, con el fin de servir como referencia oficial para todos los miembros del equipo.

---

# 📌 Objetivo del Proyecto

Construir **Uvol**, una red social de voluntariado. El enfoque principal es realizar un desarrollo profesional siguiendo estándares reales de empresas:

* **Frontend:** React + Vite + TailwindCSS 3
* **Backend:** Node.js + Express
* **Base de datos:** MongoDB (aún no implementada, se simularán datos)
* Fiel a los **mockups** ya diseñados
* Flujo de trabajo profesional con ramas por feature y Pull Requests

---

# 🎨 Metodología de Trabajo

* **Mobile-first**
* **Fidelidad total al diseño**
* **Código limpio** (componentes, separación lógica y visual, modulación)
* **Arquitectura clara** en frontend y backend
* **Validación antes de avanzar a siguientes pantallas**
* **Uso de Git con flujo profesional**

---

# 🧩 Tecnologías instaladas

## 🔵 Frontend

* React
* Vite
* TailwindCSS 3
* PostCSS + Autoprefixer
* React Router DOM
* Axios
* Zustand (o Context API)
* ESLint
* clsx + tailwind-merge
* react-hook-form
* Heroicons o Lucide React

## 🔴 Backend

* Express
* Nodemon
* dotenv
* CORS
* bcrypt
* jsonwebtoken
* express-validator
* helmet
* morgan

---

# 🗂️ Estructura del Proyecto

## 📁 Frontend (`uvol-frontend`)

```
frontend/
│  index.html
│  vite.config.js
│  package.json
└─ src/
   │  main.jsx
   │  App.jsx
   ├─ assets/
   ├─ components/
   │    ├─ ui/
   │    │   ├─ Button.jsx
   │    │   ├─ Input.jsx
   │    │   └─ Logo.jsx
   │    ├─ layout/
   │    │   ├─ AuthLayout.jsx
   │    │   └─ MainLayout.jsx
   ├─ pages/
   │    ├─ auth/
   │    │   ├─ Login.jsx
   │    │   └─ Register.jsx
   │    ├─ home/
   │    │   └─ Home.jsx
   │    ├─ profile/
   │    │   └─ Profile.jsx
   │    └─ settings/
   │         └─ Settings.jsx
   ├─ routes/
   │    └─ AppRouter.jsx
   ├─ context/
   │    ├─ AuthContext.jsx
   │    └─ UIContext.jsx
   ├─ hooks/
   │    └─ useAuth.js
   ├─ services/
   │    └─ api.js
   └─ utils/
        ├─ validators.js
        └─ constants.js
```

---

## 📁 Backend (`uvol-backend`)

```
backend/
│  package.json
│  server.js
└─ src/
   ├─ routes/
   │    ├─ auth.routes.js
   │    └─ user.routes.js
   ├─ controllers/
   │    ├─ auth.controller.js
   │    └─ user.controller.js
   ├─ middlewares/
   │    ├─ auth.middleware.js
   │    └─ validate.middleware.js
   ├─ utils/
   │    ├─ generateToken.js
   │    └─ fakerData.js
   ├─ data/
   │    ├─ users.js
   │    └─ posts.js
   └─ config/
        └─ cors.js
```

---

# 🌿 Flujo de Trabajo (GitFlow)

## ✨ Ramas

* `main` → producción
* `dev` → integración
* `feature/*` → funcionalidad específica

Ejemplos:

* `feature/login-ui`
* `feature/register-api`
* `feature/navbar`

## 🔀 Pull Requests

1. Cada desarrollador trabaja en su rama.
2. Commits pequeños y descriptivos.
3. PR hacia `dev`.
4. Revisión por el líder del proyecto.
5. Cuando es estable → merge a `main`.

---

# 🧱 Estado actual del proyecto

✔ Dependencias instaladas en frontend y backend
✔ Estructura base creada
✔ Mockups listos
✔ Proyecto inicializado en carpetas separadas
✔ Listos para comenzar la maquetación de **Login** y **Registro**

---

# ▶️ Siguiente paso

### 🔽 Clonar el repositorio

```bash
git clone https://github.com/tu-org/uvol.git
cd uvol
```

### 📦 Instalar dependencias

```bash
cd backend
npm install
cd ../frontend
npm install
```

### 🚀 Ejecutar ambos servidores

Recomendación: correrlos en dos terminales separadas.

#### Frontend

```bash
cd frontend
npm run dev
```

#### Backend

```bash
cd backend
npm run dev
```

Esto levanta:

* Frontend en → [http://localhost:5173](http://localhost:5173)
* Backend en → [http://localhost:4000](http://localhost:4000)

---

## 2️⃣ Definición de la API

Antes de que el frontend avance demasiado, se define la API mínima necesaria.

### 🟦 AUTH

#### POST /api/auth/register

* Crear usuario
* Body: `{ name, email, password }`

#### POST /api/auth/login

* Retorna token + datos del usuario
* Body: `{ email, password }`

### 🟦 USERS

#### GET /api/users/:id

* Obtiene un perfil

#### PUT /api/users/:id

* Editar perfil (fase posterior)

### 🟦 POSTS (feed futuro)

#### GET /api/posts

* Lista de posts del feed

#### POST /api/posts

* Crear un nuevo post

### Respuesta estándar

```json
{
  "ok": true,
  "message": "...",
  "data": {}
}
```

---

# 📌 Nota final

Este README se actualizará a medida que avancemos en el proyecto.
Este README se actualizará a medida que avancemos en el proyecto.