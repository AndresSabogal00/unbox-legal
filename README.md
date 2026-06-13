# unbox-legal

Documentos legales de UNBOX (Términos y Condiciones + Política de Privacidad) para publicar en GitHub Pages.

## Archivos

- `index.html` — página de inicio con links a ambos documentos
- `terms.html` — Términos y Condiciones
- `privacy.html` — Política de Privacidad

## Cómo publicar en GitHub Pages

1. Crea un repositorio **público** en GitHub llamado `unbox-legal`.
2. Sube los 3 archivos HTML (y este README) a la rama `main`:
   ```bash
   cd ~/Desktop/unbox-legal
   git init
   git add .
   git commit -m "Documentos legales UNBOX"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/unbox-legal.git
   git push -u origin main
   ```
3. En GitHub, ve a **Settings → Pages → Source: Deploy from a branch → main → / (root)** y guarda.
4. Espera 1-2 minutos. La URL quedará disponible en:
   `https://[tu-usuario].github.io/unbox-legal/`

## Importante: URLs dentro de la app

La app UNBOX apunta a estas URLs (definidas en `lib/features/legal/legal_urls.dart`):

- `https://andressabogalf.github.io/unbox-legal/terms.html`
- `https://andressabogalf.github.io/unbox-legal/privacy.html`

Si tu usuario de GitHub **no** es `andressabogalf`, reemplaza ese nombre en `legal_urls.dart` con tu usuario real antes de publicar la app.
