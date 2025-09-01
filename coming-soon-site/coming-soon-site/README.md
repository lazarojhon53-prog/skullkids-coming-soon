# Skull Kids — Coming Soon

Un landing mínimo con fondo y el texto "SOON COMING".

## Estructura
- `index.html`: página principal
- `styles.css`: estilos
- `assets/background.png`: tu imagen de fondo

## Cómo probar localmente
Solo abre `index.html` haciendo doble clic o sirve la carpeta con un servidor estático.

### Opción rápida (Python):
```bash
cd coming-soon-site
python -m http.server 5500
# abre http://localhost:5500
```

## Cómo desplegar
- **Vercel**: arrastra esta carpeta al dashboard o usa `vercel` CLI.
- **Netlify**: botón "Deploy site" y sube la carpeta/ZIP; build command vacío, publish directory la raíz.
- **GitHub Pages**: crea un repo, sube los archivos a la rama `main` y habilita Pages (root).
