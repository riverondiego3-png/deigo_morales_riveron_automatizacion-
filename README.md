# Portafolio de Diego Morales Riverón

Sitio web estático (HTML, CSS y JS sin dependencias) con el currículum y portafolio de Diego Morales Riverón, desarrollador de automatizaciones con n8n e integración de APIs.

## Estructura

```
portafolio-diego-morales/
├── index.html                 Página principal
├── css/
│   └── styles.css             Estilos (colores en las variables de :root)
├── js/
│   └── main.js                Script mínimo (año del pie de página)
├── assets/
│   ├── images/
│   │   ├── favicon.svg        Icono de la pestaña
│   │   ├── foto-perfil.jpg    (opcional) tu foto, 400x400 px o más
│   │   └── LEEME.txt
│   └── docs/
│       └── CV_Diego_Morales_Riveron_Automatizacion.pdf   CV descargable
├── package.json
├── vercel.json
└── README.md
```

## Ver en tu computadora

Abre `index.html` con doble clic, o con un servidor local (requiere Node.js):

```bash
npm start
```

## Dónde poner las imágenes

- **Foto de perfil (opcional):** `assets/images/foto-perfil.jpg`. Si no existe, la página no la muestra.
- **Favicon:** ya está en `assets/images/favicon.svg`; reemplázalo si quieres otro.
- **CV en PDF:** `assets/docs/CV_Diego_Morales_Riveron_Automatizacion.pdf`. Si actualizas tu CV, sustituye el archivo con el mismo nombre.

## Editar el contenido

- Textos: `index.html`.
- Colores y tipografías: variables al inicio de `css/styles.css`.

## Subir a GitHub

```bash
git init
git add .
git commit -m "Primera versión del portafolio"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/portafolio-diego-morales.git
git push -u origin main
```

## Publicar

**GitHub Pages:** en el repositorio, ve a Settings → Pages, en Source elige "Deploy from a branch", rama `main` y carpeta `/ (root)`, y pulsa Save. Tras un minuto el sitio queda en `https://TU_USUARIO.github.io/portafolio-diego-morales/`.

**Vercel:** en vercel.com, Add New → Project, importa el repositorio y pulsa Deploy. No necesita configuración (es un sitio estático, `vercel.json` ya está incluido).
