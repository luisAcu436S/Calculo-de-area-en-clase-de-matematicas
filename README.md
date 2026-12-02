# Cálculo de Áreas — Clase de Matemáticas

Programa en Java que calcula el área de figuras geométricas (cuadrado, rectángulo, triángulo y círculo) desde una consola interactiva. Proyecto desarrollado de forma colaborativa en GitHub mediante ramas `feature/*`, *pull requests* y revisiones entre los integrantes.

**Repositorio:** [luisAcu436S/Calculo-de-area-en-clase-de-matematicas](https://github.com/luisAcu436S/Calculo-de-area-en-clase-de-matematicas)

---

## Integrantes

| # | Integrante | GitHub | Correo |
|---|------------|--------|--------|
| 1 | Luis Acuña | [@luisAcu436S](https://github.com/luisAcu436S) | lacunac2@unicartagena.edu.co |
| 2 | Emilio Torralvo | [@etorralvoc-sketch](https://github.com/etorralvoc-sketch) | etorralvoc@unicartagena.edu.co |
| 3 | Santiago Parra | [@santi334](https://github.com/santi334) | spargao@unicartagena.edu.co |


---

## Roles

| Integrante | Rol en el proyecto | Responsabilidades |
|------------|--------------------|-------------------|
| **Luis Acuña** (`@luisAcu436S`) | **Administrador / Líder técnico** | Dueño del repositorio, configura ramas base, abre la mayoría de los *pull requests*, mantiene el esqueleto del programa (`main`) y coordina la integración de cada funcionalidad. |
| **E. Torralvo** (`@etorralvoc-sketch`) | **Revisor / Integrador** | Revisa y hace *merge* de los PR #1–#4 (menú de usuario, rectángulo, cuadrado, triángulo) y aporta la funcionalidad de área del triángulo. |
| **Santiago Parra** (`@santi334`) | **Revisor / Desarrollador** | Revisa, aprueba y hace *merge* de los PR #5–#7 (cuadrado y círculo), corrige el error de variable en el círculo y da retroalimentación en las revisiones. |


---

## Funcionalidades

Aplicación de consola con menú numérico de 4 opciones:

| Opción | Figura | Datos de entrada | Fórmula |
|--------|--------|------------------|---------|
| 1 | **Cuadrado** | lado | `area = lado × lado` |
| 2 | **Rectángulo** | base, altura | `area = base × altura` |
| 3 | **Triángulo** | base, altura | `area = (base × altura) / 2` |
| 4 | **Círculo** | radio | `area = π × radio²` |

Comportamiento adicional:

- Saludo e instrucciones al usuario que explican las opciones disponibles antes de pedir la selección.
- Validación de entrada: cualquier número fuera de `1–4` responde `Opcion invalida`.
- Cierra el `Scanner` al terminar la ejecución.

---

## Instrucciones de ejecución

### Requisitos

- JDK 8 o superior instalado (`javac` y `java` disponibles en el PATH).
- Comprobar la instalación:

```bash
java -version
javac -version
```

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/luisAcu436S/Calculo-de-area-en-clase-de-matematicas.git
cd Calculo-de-area-en-clase-de-matematicas

# 2. Verificar que estás en la rama principal
git checkout main

# 3. Compilar
javac Area.java

# 4. Ejecutar
java Area
```

### Ejemplo de uso

```
Hola vienvenido al programa de calculo de areas
Puedes calcular el area de estas figuras geometricas:
1. Cuadrado
2. Rectangulo
3. Triangulo
4. Circulo
Ingresa el numero de la figura geometrica que deseas calcular: 4
Ingrese el radio de el circulo: 5
El area del circulo es: 78.53981633974483
```

> Para ejecutar otra versión (por ejemplo, el esqueleto con solo el menú), cambia de rama antes de compilar:
> `git checkout feature/Explicar_usuario_funciones`

---

## Evidencias del flujo colaborativo

### 1. Estructura de ramas

El trabajo se organizó en ramas `feature/*`, una por funcionalidad, integradas a `main` mediante *pull requests*:

```
main
├── feature/Explicar_usuario_funciones   (menú e instrucciones al usuario)
├── feature/Area_rectangulo              (área del rectángulo)
├── feature/area_cuadrado                (área del cuadrado)
├── feature/area_triangulo               (área del triángulo)
└── feature/area_circulo                 (área del círculo + corrección de variable)
```

### 2. Historial de *pull requests*

| PR | Título | Rama | Autor | Revisor / Merge | Estado |
|----|--------|------|-------|-----------------|--------|
| [#1](https://github.com/luisAcu436S/Calculo-de-area-en-clase-de-matematicas/pull/1) | Se agrego texto que permite entender al usuario las opciones disponibles | `feature/Explicar_usuario_funciones` | `luisAcu436S` | `etorralvoc-sketch` | ✅ Merge |
| [#2](https://github.com/luisAcu436S/Calculo-de-area-en-clase-de-matematicas/pull/2) | Feature/area rectangulo | `feature/Area_rectangulo` | `luisAcu436S` | `etorralvoc-sketch` | ✅ Merge |
| [#3](https://github.com/luisAcu436S/Calculo-de-area-en-clase-de-matematicas/pull/3) | Feature/area cuadrado | `feature/area_cuadrado` | `luisAcu436S` | `etorralvoc-sketch` | ✅ Merge |
| [#4](https://github.com/luisAcu436S/Calculo-de-area-en-clase-de-matematicas/pull/4) | Agregué la funcionalidad de Área triangulo | `feature/area_triangulo` | `etorralvoc-sketch` | `luisAcu436S` | ✅ Merge |
| [#5](https://github.com/luisAcu436S/Calculo-de-area-en-clase-de-matematicas/pull/5) | Feature/area cuadrado | `feature/area_cuadrado` | `luisAcu436S` | `santi334` | ✅ Merge + **APPROVED** |
| [#6](https://github.com/luisAcu436S/Calculo-de-area-en-clase-de-matematicas/pull/6) | Update Area.java | `feature/area_circulo` | `santi334` | `luisAcu436S` | ✅ Merge |
| [#7](https://github.com/luisAcu436S/Calculo-de-area-en-clase-de-matematicas/pull/7) | Se arreglo error de variable | `feature/area_circulo` | `luisAcu436S` | `santi334` | ✅ Merge |

### 3. Revisión entre pares (*code review*)

En el PR #5, `santi334` aprobó formalmente el cambio con el comentario:

> **APPROVED** — *"Gracias por la corrección"* — 2026-11-30

Esto evidencia el ciclo **propuesta → revisión → aprobación → merge** aplicado por el equipo.

### 4. Aportes por integrante (commits en `main` y ramas)

```bash
git shortlog -sne --all
```

```
    21  luisAcu436S <lacunac2@unicartagena.edu.co>
     4  etorralvoc-sketch <etorralvoc@unicartagena.edu.co>
     3  santi334 <spargao@unicartagena.edu.co>
```

### 5. Cronología del trabajo colaborativo

| Fecha | Evento |
|-------|--------|
| 2026-11-26 | `luisAcu436S` crea el repositorio, el archivo `Area.java` y la rama base; abre el PR #1 (menú de usuario). |
| 2026-11-27 | `etorralvoc-sketch` integra los PR #1, #2 y #3; `luisAcu436S` implementa rectángulo y triángulo; se abre e integra el PR #4. |
| 2026-11-28 | Se abre el PR #5 (cuadrado) sobre la rama `feature/area_cuadrado`. |
| 2026-11-28 | `santi334` **aprueba** el PR #5 y lo integra a `main`. |
| 2026-12-01 | `santi334` aporta la corrección del círculo (PR #6) y `luisAcu436S` corrige el error de variable (PR #7), revisado y fusionado por `santi334`. |
| 2026-12-01 | `main` queda con las 4 figuras funcionales. |

**Total: 7 pull requests, 5 ramas `feature/*`, 3 integrantes y 28 commits de colaboración.**

---

## Licencia

Este proyecto se distribuye bajo la licencia descrita en el archivo [`LICENSE`](LICENSE).
