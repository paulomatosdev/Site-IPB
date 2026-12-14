# Site da IPBRSD

Site institucional da Igreja Presbiteriana do Brasil no Residencial Santos Dumont. São só arquivos estáticos
(HTML, imagens e um script), sem servidor próprio.

O sistema da liderança e o cadastro de visitantes e membros ficam em outro repositório (Sistema-IPB).

## Ligar ao sistema

Em `config.js`, coloque o endereço do sistema da igreja:

```js
window.IPB_SISTEMA = "https://membros.ipbrsd.org.br";
```

Os botões **Faça seu cadastro** passam a levar para `https://membros.ipbrsd.org.br/cadastro`.

## Ver no computador

```powershell
python -m http.server 8080
```

Abra http://localhost:8080.

## Publicar

Qualquer hospedagem de site estático serve (GitHub Pages, Netlify, Cloudflare Pages). No GitHub Pages:
**Settings → Pages → Deploy from a branch → main / (root)**.
