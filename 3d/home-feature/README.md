# Home page 3D feature candidates

3D models for the optional "3D still beside copy" section on www.mitumba.africa (`/`), kept for later.
The section is off until `src/assets/3d/home-feature.webp` exists in mitumba-marketing.

| File | Made from (marketplace category picture) | Triangles |
|---|---|---|
| `home-kiondo.glb` | `category-tote-bags.webp` (woven sisal kiondo) | 45,325 |
| `home-backpack.glb` | `category-backpacks.webp` (green canvas backpack) | 42,460 |
| `home-jeans.glb` | `category-jeans.webp` (three folded jeans) | 30,430 |
| `home-kitenge.glb` | `category-kitenge-ankara.webp` (folded wax prints) | 58,537 |

- **How:** OpenX Clay, TRELLIS-2 image-to-3D (MIT, commercial use OK), on the `clay-gpu-backend`
  Modal deployment, seed 1, 60,000-triangle budget, 1024 px baked textures. 2026-12-08.
- **Inputs:** `source-*.webp` are the CDN pictures used
  (`cdn.mitumba.stanl.ink/app-assets/images/category-images/`).
- **Left out:** sneakers (the mesh was not clean).
- **View:** serve this folder (`python -m http.server`) and open `pick.html`; it orbits each model
  with `<model-viewer>`.
- Before use on the site, render one as a WebP still under about 100 KB. Don't ship the GLB itself:
  a 3D viewer would break the page's JavaScript budget.
