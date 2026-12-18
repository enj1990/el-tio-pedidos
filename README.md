# El Tío · Pedidos online

Web estática: el cliente arma su pedido y se abre WhatsApp (351 226 4116) con el mensaje listo.

## Editar precios o productos
Solo `js/menu.js`. El número de WhatsApp también está ahí (`WHATSAPP`).

## Estilos
Se editan en `scss/`, y se compila a `css/main.css`:

```
npm install
npm run build    # o npm run watch mientras editás
npm test         # verifica precios y mensaje
```

## Publicar
Publicado en https://eltio-pedidos.netlify.app (el link para la bio de Instagram, el estado de WhatsApp, etc.).
Hacer push a GitHub **no** publica: el sitio no está conectado al repo. Para publicar, con Netlify CLI logueado y la carpeta vinculada (`netlify link`):

```
npm run build        # solo si cambiaste algo en scss/
git commit ...       # se publica lo que está commiteado
rm -rf ../deploy && mkdir ../deploy
git archive HEAD index.html _headers css js assets | tar -x -C ../deploy
netlify deploy --prod --dir ../deploy --no-build
```

Así solo se sube la web (no el `.zip`, las fotos `IMG-...`, `tests/` ni `node_modules`). `_headers` agrega las cabeceras de seguridad.
Atajos directos a una sección: `tulink/#empanadas`, `#pizzas`, `#promos`, `#lomos`.
Cuando tengas el dominio, poné la URL completa en `og:image` dentro de `index.html` para que se vea la foto al compartir.
