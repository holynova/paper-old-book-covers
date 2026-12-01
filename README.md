# 纸上旧书

四十幅少色套印、图字合构的文学书籍封面。

[简体中文](README.zh-CN.md) · English

[Live gallery](https://paper-old-book-covers.xiaosang.cc/) · [Source repository](https://github.com/holynova/paper-old-book-covers)

![纸上旧书 live gallery preview](./assets/readme-preview.png)

## Open on your phone

Scan the QR code to visit the live gallery.

![QR code for 纸上旧书](./assets/qr.png)

## What's inside

This collection contains 40 artworks. Forty literary book covers using limited-color printing and integrated image-and-type compositions. The responsive gallery includes filters, batched loading, a keyboard and touch friendly lightbox, and on-demand downloads. Original images are stored in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After changing the collection, update `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated build inputs and outputs; do not edit them by hand.

## License

The gallery code is adapted from the [MIT-licensed Image Gallery Template](https://github.com/holynova/image-gallery-template); that license applies only to the reused code. The artwork is not licensed for reuse. Please obtain permission from the rights holder before copying or redistributing it.
