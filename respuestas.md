# Práctica Git - Respuestas
**Nombre:** Mildred  
**Usuario GitHub:** mmildred

---

## 1. ¿Qué sucede cuando hacemos un git add?

**Respuesta:** El comando `git add` mueve los cambios del directorio de trabajo al área de staging (índice). Es como poner los archivos en una "caja" esperando a ser guardados definitivamente en el historial del proyecto.

---

## 2. ¿Qué sucede cuando hacemos un git commit? ¿Dónde está ese commit?

**Respuesta:** `git commit` toma los archivos del área de staging y guarda una fotografía permanente de su estado actual en el historial. El commit se almacena **localmente** en la carpeta oculta `.git` del repositorio, no en GitHub.

---

## 3. ¿Por qué al hacer git commit todavía no está disponible ese commit en el repositorio remoto?

**Respuesta:** Porque `git commit` es una operación **local** que solo guarda los cambios en tu computadora. Git fue diseñado para trabajar offline. El commit no se sube a GitHub hasta que ejecutes `git push`.

---

## 4. ¿Qué hay que hacer para que veamos este commit en nuestro repositorio remoto de github?

**Respuesta:** Ejecutar `git push origin master` (o `git push origin main` según el nombre de tu rama principal). Esto sube los commits locales al repositorio remoto en GitHub.

---

## 5. ¿Qué diferencia hay entre hacer un fork o crear una nueva rama?

**Respuesta:**

| Diferencia | Fork | Rama (Branch) |
|------------|------|---------------|
| Ubicación | Copia completa del repositorio a TU cuenta de GitHub | Línea alternativa dentro del MISMO repositorio |
| Independencia | Totalmente independiente del original | Comparte el mismo historial y remoto |
| Uso típico | Contribuir a proyectos de otros (open source) | Trabajar en paralelo en equipo |
| Pull Requests | Se puede hacer PR desde el fork al original | Se puede hacer PR entre ramas del mismo repo |

---

## 6. ¿Qué comando se utiliza para crear una nueva rama sin cambiarte a ella?

**Respuesta:** `git branch nombre-de-la-rama`

**Ejemplo:** `git branch develop` crea la rama develop pero te deja en la rama actual.

---

## 7. ¿Cuál es la diferencia entre los comandos git switch y git checkout al trabajar con ramas?

**Respuesta:**

- **git checkout** es el comando tradicional, hace múltiples cosas (cambiar ramas, restaurar archivos)
- **git switch** es más nuevo (Git 2.23+) y solo trabaja con ramas, es más específico y seguro

**Ejemplos:**
- `git checkout develop` (tradicional)
- `git switch develop` (moderno)

---

## 8. ¿Qué es una rama por defecto (como main o master) y por qué es importante?

**Respuesta:** Es la rama principal que Git crea al inicializar un repositorio. Actualmente se usa `main` (antes `master`).

**Importancia:**
- Es la que se muestra por defecto en GitHub
- Es la que se descarga al hacer `git clone`
- Contiene la versión estable del proyecto
- Es la base para crear otras ramas

---

## 9. ¿Qué comando te permite ver la lista de todas las ramas locales de tu repositorio?

**Respuesta:** `git branch`

**Variantes útiles:**
- `git branch -r` → ramas remotas
- `git branch -a` → todas (locales + remotas)
- `git branch -v` → con último commit

---

## 10. En el contexto de Git, explica con tus propias palabras qué es una rama (branch) y cuál es su beneficio principal al trabajar en un proyecto de software

**Respuesta:** Una rama es como una "línea de tiempo alternativa" dentro del mismo proyecto. Permite experimentar, desarrollar nuevas funcionalidades o corregir errores sin afectar la versión estable.

**Beneficio principal:** Varias personas pueden trabajar simultáneamente en diferentes características sin interferir entre sí ni romper el código principal.

---

## 11. ¿Qué ha pasado con el contenido de la carpeta practica-taller-git? ¿Por qué no la podemos ver en nuestro repositorio remoto de github?

**Respuesta:** La carpeta `practica-taller-git` es un repositorio independiente que creamos localmente con `git init`, pero NUNCA lo vinculamos a ningún repositorio remoto en GitHub.

Para que apareciera en GitHub tendríamos que haber creado un repositorio en GitHub y ejecutado:
```bash
git remote add origin https://github.com/mmildred/nombre-repo.git
git push -u origin master
