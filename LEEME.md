# Study Hub – versión pública

Carpeta con 3 archivos que subes a internet:
- `index.html`  → la aplicación (no se toca)
- `config.js`   → AQUÍ pones tu clave de Gemini y los datos de la base compartida
- `supabase.sql`→ se usa una sola vez para crear la tabla (no hace falta subirlo)

## Paso 1 · Base compartida (gratis)
1. Entra a https://supabase.com, crea una cuenta y un proyecto nuevo.
2. Menú **SQL Editor** → pega el contenido de `supabase.sql` → **Run** (si ya lo habías corrido antes, córrelo otra vez completo).
3. Menú **Project Settings → API**: copia la **Project URL** y la clave **anon public**.

## Paso 2 · Clave de Gemini
1. Crea tu clave en https://aistudio.google.com/apikey
2. (Recomendado) restríngela a tu sitio: Google Cloud Console → Credenciales → tu clave →
   "Restricciones de aplicaciones: Sitios web" → agrega la dirección de tu página.

## Paso 3 · Llenar config.js
Abre `config.js` con el Bloc de notas y pega los 3 datos entre las comillas.

## Paso 4 · Subirlo
Lo más fácil: https://app.netlify.com/drop → arrastra la carpeta completa → te da un enlace público.
(También sirve GitHub Pages o Cloudflare Pages.)

Para cambiar la clave después: edita `config.js` y vuelve a subir la carpeta.

## Cómo funciona
- Al cargar un PDF o Word, la página muestra el documento tal cual lo subiste. El texto se extrae en segundo plano y queda oculto: solo lo usa el tutor.
- PDF y Word pueden pesar hasta 10 MB. PowerPoint y TXT se muestran como texto.
- Todos los que abran el enlace ven los mismos módulos y pueden crear, editar, aprobar y eliminar.
- Los cambios aparecen a los demás en unos 15 segundos.
- Si dos personas editan la misma ficha a la vez, gana el último guardado.
- Haz copias de vez en cuando: pestaña **Estado → Exportar todo**.
