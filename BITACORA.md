# Bitácora — Reto 5: "Teotihuacán: de ruina a apogeo"

Notas de trabajo para el post. Solo cosas que pasaron de verdad, en orden.

---

## Sesión 1 — 2026-12-06 · Fase 1 (análisis, sin código)

### 1. Verificar versiones antes de escribir nada

- **Problema:** mis versiones "de memoria" podían estar viejas.
- **Qué intentamos:** `npm view <paquete> version time --json` para three, @types/three, @react-three/fiber, @react-three/drei, leva, lil-gui, react, astro, @astrojs/react.
- **Qué falló:** quise ver actividad de los repos con `gh api repos/mrdoob/three.js` y la sesión no tenía acceso a GitHub para esos repos (HTTP 403). Me quedé solo con fechas de publicación de npm como indicador de mantenimiento.
- **Qué funcionó:** el registro de npm basta para "¿se publica seguido?". Resultado (consultado 2026-12-06):

  | paquete | última estable | publicada |
  |---|---|---|
  | three | 0.187.0 | 2026-10-30 |
  | @react-three/fiber | 9.8.2 | 2026-10-14 (peer: react >=19 <19.4) |
  | @react-three/drei | 10.7.9 | 2026-09-25 |
  | leva | 0.10.1 | 2025-10-31 |
  | lil-gui | 0.21.0 | 2025-10-12 |
  | react | 19.3.1 | 2026-10-14 |
  | astro | 7.4.14 | 2026-12-01 |

- **Lección:** leva lleva ~13 meses sin release. Para un solo slider, un `<input type="range">` nativo no tiene dependencias que envejezcan.

### 2. El repo de Ixiptla va atrasado respecto a npm

- **Problema:** decidir si el lab vive dentro de Ixiptla.
- **Qué intentamos:** clonar el repo público `Itzli2000/ixiptla` y leer `package.json` y `yarn.lock`.
- **Qué encontramos:** Astro 5.17.3 (npm ya va en 7.4.14), three resuelto a 0.176.0, fiber 9.5.0, drei 10.7.7, react 19.2.4. Ya usa islas React con `client:only="react"` y tiene un `tsconfig` muy estricto (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`).
- **Hallazgo extra:** el lockfile resuelve una segunda copia, `three@0.170.0`, que pide `stats-gl` (dependencia de drei). Hay que vigilarla: dos instancias de three en el bundle dan errores raros.
- **Supuesto:** asumí que este repo (rama por defecto, versión 4.1.0, clon superficial) es la "V2" de la que hablamos; `develop` puede ser distinto.
- **Lección (opinión, la decisión es de Itzli):** meter el experimento ahí implica el tsconfig estricto, las rutas `[lang]` y el flujo develop → release.

### 3. Leer la fuente de three en vez de suponer

- **Problema:** dudas sobre si `MeshSurfaceSampler` acepta geometría indexada y si `PLYLoader` lee color.
- **Qué intentamos:** `npm pack three@0.187.0` y leer los archivos.
- **Qué funcionó:**
  - `MeshSurfaceSampler` guarda `geometry.index` en el constructor y lo lee en `_sampleFace`: sí acepta geometría indexada. Por defecto reparte por área. Tiene `randomFunction`, así que se puede usar un PRNG con semilla y obtener siempre la misma nube.
  - `mergeGeometries` exige que todas las geometrías sean indexadas o todas no indexadas.
  - `PLYLoader` lee `red/green/blue` (y `diffuse_*`) y soporta `binary_little_endian`.
  - Repetí la lectura con `three@0.176.0` (la versión de Ixiptla): las tres cosas son iguales. El diseño no necesita nada más nuevo que r176.
- **Lección:** leer la fuente de la versión exacta que vas a usar responde dudas que la documentación no aclara.

### 4. Decisión: repo de laboratorio aparte (opción A)

- **Problema:** dónde vive el código y cómo se publicaría.
- **Decisión de Itzli (2026-12-11):** opción A, un repo de laboratorio con Vite + React + TS. Si se libera, irá en un subdominio de ixiptla.com.
- **Qué verificamos:** según la documentación de Vercel ("Set up a custom domain", "Managing DNS records"), un subdominio se agrega a cualquier proyecto con `vercel domains add <sub>.example.com <proyecto>`. Si los nameservers del dominio no son de Vercel, se crea un registro CNAME en el proveedor de DNS. No hace falta comprar otro dominio.
- **Pendiente:** el E57 (`Teotihuacan.e57`) está en la Mac de Itzli, no en el contenedor de la sesión. Se procesa allá con CloudCompare y no se sube a git.

### 5. Crear el repo desde la sesión: no se puede

- **Problema:** crear `Itzli2000/ixiptla-lab` desde la sesión en la nube.
- **Qué intentamos:** `gh repo create Itzli2000/ixiptla-lab --private`.
- **Qué falló:** HTTP 403: "sessions are bound to their configured repositories". El token de la sesión solo sirve para endpoints de repos ya conectados (`repos/{owner}/{repo}/...`), no para crear repos nuevos en la cuenta.
- **Qué funciona:** Itzli crea el repo vacío en GitHub y la sesión lo conecta después.
- **Lección:** antes de decir "no puedo", probarlo. Esta vez la restricción era real.
