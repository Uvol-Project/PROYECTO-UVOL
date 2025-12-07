# CONTRIBUTING.md — Uvol

¡Gracias por contribuir a **Uvol**! Este documento guía al equipo paso a paso para colaborar de forma profesional y consistente.

---

## 📋 Objetivo

Establecer normas claras para: ramas, commits, PRs, revisiones, estilos, ejecución local y buenas prácticas para que todos los miembros (estudiantes) puedan colaborar sin bloquearse.

---

## ⚙️ Requisitos previos

Asegúrate de tener instaladas:

* Node.js (v18+ recomendado)
* npm (o yarn)
* Git

Configura tus credenciales de Git:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email"
```

---

## 📁 Flujo de ramas (simple y efectivo)

Trabajamos con un GitFlow simplificado:

* `main` → rama estable (sólo releases)
* `dev` → rama de integración (aquí se mergean los feature PRs)
* `feature/<descripcion>` → ramas por tarea
* `hotfix/<descripcion>` → correcciones urgentes

**Crear una rama nueva (paso a paso):**

```bash
# actualizar dev
git checkout dev
git pull origin dev
# crear branch
git checkout -b feature/<tu-nombre>-<tarea>
```

---

## ✍️ Convenciones de commits (Conventional Commits)

Usamos Conventional Commits para claridad y automatización:

* `feat:` nueva funcionalidad
* `fix:` corrección de bug
* `chore:` tareas de mantenimiento
* `refactor:` cambios de código sin añadir funcionalidad
* `docs:` documentación
* `style:` formateo, espaciado, sin cambios lógicos

**Ejemplo:**

```
feat(auth): agregar UI de login mobile
```

---

## 🧰 Instalación local (rápido)

En la raíz del repo:

```bash
# backend
cd backend
npm install
# frontend
cd ../frontend
npm install
```

Correr en desarrollo (en dos terminales):

```bash
# terminal 1
cd backend
npm run dev
# terminal 2
cd frontend
npm run dev
```

---

## ✅ Guía paso a paso para una tarea (ideal para estudiantes)

Sigue estos pasos cada vez que trabajes en una tarea:

1. **Asignación de tarea en el board** (Backlog → To Do). Asegúrate de tener la tarjeta asignada a ti.
2. **Actualizar `dev` y crear tu rama**:

   ```bash
   git checkout dev
   git pull origin dev
   git checkout -b feature/<tu-nombre>-<tarea>
   ```
3. **Desarrollar localmente**: crea commits pequeños, cada uno con un mensaje claro. Ejecuta linters y tests.
4. **Mantener tu rama sincronizada** (opcional cada día):

   ```bash
   git fetch origin
   git rebase origin/dev
   # o git merge origin/dev si no usan rebase
   ```
5. **Pushear** cuando está lista la tarea:

   ```bash
   git push origin feature/<tu-nombre>-<tarea>
   ```
6. **Abrir Pull Request a `dev`** usando la plantilla de PR.
7. **Revisión**: pide al MAIN (líder) que revise. Responde a comentarios y haz correcciones en la misma rama.
8. **Merge**: sólo el MAIN o la persona responsable hará el merge a `dev` cuando todo esté OK.

---

## 🔍 Pull Request — plantilla rápida

Al abrir un PR completa:

* **Título:** `feat/auth: login UI mobile` (tipo/área: breve)
* **Descripción:** qué se hizo y por qué
* **Cómo probar:** pasos claros para reproducir
* **Checklist:** compila, tests, linters pasados, capturas si aplica

---

## 🧾 Revisión de código (Code Review)

Los revisores deben comprobar:

* ¿Cumple con el mockup/requirements?
* ¿El commit es lo bastante pequeño y lógico?
* ¿Nombres de variables y componentes claros?
* ¿No hay `console.log` ni debug code?
* ¿Se agregaron tests si aplica?
* ¿No se incluyen secretos ni `.env`?

Tiempo recomendado para review: 24–48 horas (estudiantes). Si no hay respuesta, notificar al MAIN.

---

## 🧹 Formateo y linters (obligatorio antes de PR)

Recomendamos configurar ESLint + Prettier. Ejecuta localmente antes de push:

```bash
# front
cd frontend
npm run lint
# back
cd ../backend
npm run lint
```

Si añadimos `husky` + `lint-staged` estos comandos correrán automáticamente en cada commit.

---

## 🔒 Variables de entorno

Nunca comites archivos `.env`. Usa `.env.example` para listar variables requeridas.

Ejemplo `.env.example` en backend:

```
PORT=4000
JWT_SECRET=your_jwt_secret
```

---

## 🧪 Tests y QA

* Para esta etapa inicial los tests pueden ser manuales.
* Agrega tests unitarios cuando la feature esté estable (Jest + React Testing Library / Supertest en backend).

---

## 📎 PRácticas recomendadas en equipo

* PRs pequeños (no más de 200–300 líneas cambiadas cuando sea posible).
* Commits atómicos.
* Documentar decisiones complejas en el PR.
* Subir capturas para cambios UI.

---

## 📬 Comunicación

* Usen el canal del equipo (Discord/Slack/Telegram) para coordinar revisiones y bloqueos.
* Etiquetar al MAIN cuando necesiten aprobación.

---

## 📁 Plantillas y recursos adicionales

* `.github/PULL_REQUEST_TEMPLATE.md` (usar siempre)
* `README.md` (guía del proyecto y cómo correrlo)
* `CONTRIBUTING.md` (este documento)

---

## ✨ Preguntas frecuentes rápidas

**P: Si rompo algo en `dev`, qué hago?**
R: Abrir un hotfix en `feature/` o `hotfix/`, revertir commit si es necesario y notificar al equipo.

**P: Qué hacer si el PR está bloqueado por conflictos?**
R: Rebase o merge desde `dev`, resolver conflictos localmente y pushear de nuevo.

---

¡Gracias por formar parte de Uvol! Mantengamos el repositorio limpio y las PRs revisables.