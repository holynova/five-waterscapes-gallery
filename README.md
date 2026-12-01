# 一水五景

古意水岸、飞鹤与留白组成的竖幅山水图集。

[English](README.md) · [简体中文](README.zh-CN.md)

![Collection preview](./incoming/01-%E6%9D%BE%E6%B6%A7%E6%B8%A1%E9%B9%A4.png)

This repository contains 10 artworks. The site provides responsive image cards, collection filters, batched loading, a keyboard/touch lightbox, and on-demand downloads. Originals stay in `incoming/`; Sharp generates AVIF, WebP, and JPEG thumbnails and detail renditions during the build.

## Run locally

```bash
pnpm install
pnpm run build
pnpm run preview
```

After updating images, edit `content/images.yml`, then run `pnpm run ingest` and `pnpm run validate`. `public/media/` and `src/data/` are generated. This repository has no automatic hosting or portfolio registration.

Artwork is not licensed for reuse. Please get permission from the rights holder before reuse or redistribution.
