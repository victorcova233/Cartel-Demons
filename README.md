# Examen Cartel Demons

Proyecto Vite + React + Tailwind listo para desplegar en Vercel o Netlify.

## Estructura
- `index.html` - entrada
- `src/` - código fuente (App.jsx con el examen)
- `package.json` - scripts útiles

## Requisitos
- Node.js (LTS) y npm

## Desarrollo (local)
1. Instala dependencias:
```bash
npm install
```
2. Ejecuta en modo desarrollo:
```bash
npm run dev
```
3. Abre `http://localhost:5173`

## Producción (build)
```bash
npm run build
```
Esto genera la carpeta `dist/`.

## Desplegar a Vercel
1. Crea una cuenta en vercel.com y conecta tu repositorio Git (GitHub/GitLab/Bitbucket) o usa `vercel` CLI.
2. Si subes por GitHub, selecciona el repo y Vercel detectará automáticamente Vite/React.
3. Alternativamente, desde tu carpeta local:
```bash
npm i -g vercel
vercel
```

## Desplegar a Netlify (opción rápida - drag & drop)
1. Ejecuta `npm run build`.
2. Comprime la carpeta `dist/` o simplemente arrastra la carpeta `dist/` a https://app.netlify.com/drop
3. Netlify publicará el sitio y te dará una URL.

## Nota sobre Tailwind CSS
Tailwind ya está configurado en `tailwind.config.cjs` y `postcss.config.cjs`. Si quieres personalizar estilos, edita `src/index.css` y `tailwind.config.cjs`.

-- Fin --
