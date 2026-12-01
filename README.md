# TITANS Estética — manual web interactivo

- `sitio/`: la web completa tal como se publica.
- `.github/workflows/publicar.yml`: publica `sitio/` en Cloudflare Pages (proyecto `titans-estetica`, dominio titans-estetica.electromedicaly.com) en cada cambio de la rama `main`.

Secretos necesarios en GitHub (Settings → Secrets and variables → Actions):
- `CLOUDFLARE_API_TOKEN`: token de Cloudflare con permiso «Cloudflare Pages: Editar».
- `CLOUDFLARE_ACCOUNT_ID`: identificador de la cuenta de Cloudflare.
