# 纸上旧书

四十幅少色套印、图字合构的文学书籍封面。

[简体中文](README.zh-CN.md)

![Collection preview](./incoming/%E4%B8%89%E5%9B%BD%E6%BC%94%E4%B9%89.png)

This repository contains 40 artworks. The site provides responsive image cards, collection filters, batched loading, a keyboard/touch lightbox, and on-demand downloads. Originals stay in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After updating images, edit `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated. This repository has no automatic hosting or portfolio registration.

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. Artwork is not licensed for reuse. Please get permission from the rights holder before redistribution.
