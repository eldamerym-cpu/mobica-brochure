# mobica studio — Global Minds · Products brochure

Online flipbook of the mobica studio "Global Minds" brochure with an in-page 3D configurator for every product (styles, Mobica fabrics, leathers, woods and metals).

Static site — no build step. Deploy the repository root as-is (Cloudflare Pages: build command empty, output directory `/`).

- `index.html` — the flipbook and configurators
- `pages/` — brochure pages (`page-NN` full size, `m-NN` phone size, `th-NN` thumbnails)
- `models/` — Draco-compressed glTF models (`.glb`), one per product style
- `vendor/` — three.js viewer bundle, Draco decoder, material textures (`mat/`) and thumbnails (`mat/th/`)
- `_headers` — Cloudflare Pages cache rules
