> [中文](../../notes/2026-12-07-知啾：网页图片上线前先处理的三件事.md) · English

# Zhijiu: three things to do to images before a page goes live

> A student case. Written up from the course project Zhijiu by [Maltodextrin27](https://github.com/Maltodextrin27). Once it is in this repository it is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), like the rest of the original writing.
>
> Repository: [Maltodextrin27/zhijiu](https://github.com/Maltodextrin27/zhijiu)  
> Live page: [maltodextrin27.github.io/zhijiu](https://maltodextrin27.github.io/zhijiu/)

Zhijiu is a bird-guide website. At 119 species the images totaled 130MB. On a phone the page was slow and often blank. Online, a large number of images 404'd: Chinese filenames did not match on GitHub Pages, and some parts of the page were reading the wrong image field.

The three things below are the part you can copy directly. The sizes come from the project's own record: 130MB compressed to 31MB, then under 10MB after WebP.

## 1. Compress the original, then convert to WebP

A photographer's PNG is often 1–2MB for a single file. The quiz page shows several images at once, and a weak network times out.

Do both of these before you commit:

- Shrink the originals with a compressor (this project used a TinyPNG-style tool).
- Convert all of them to WebP. At a similar appearance, WebP is usually smaller again.

Put the compressed files in the project's image folder and point the page at that folder. Do not point it at the original path on your computer.

## 2. Live filenames should be English or pinyin

A Chinese filename such as `灰喜鹊.png` often becomes a 404 on GitHub Pages. The server and the browser do not encode a Chinese path the same way. If the local preview works and the live site does not, this is usually why.

Rename the file to English or pinyin, for example `huixique.webp`, and change the path written in the page at the same time. Renaming the file and leaving the reference is still a 404.

## 3. When an image breaks, check the path and which file the page is reading

When one image fails to load, look at two things first:

- Whether the filename in the address bar or the error matches the file in the repository.
- Whether this spot is reading the image you meant to give it. In Zhijiu, the identification card and the options once read different fields, so the column that was missing an image failed every time. The identification card was then fixed to the photograph, and that part held.

If both of those check out and the page is still slow and unstable, then consider another host. Zhijiu later added Cloudflare Pages, to make GitHub Pages less unreliable for visitors in China. The GitHub repository and the Pages URL stayed. That was a choice for this one project. Not every portfolio needs to change platforms. When there are a great many images and the audience is mostly in China, copy the images to Alibaba Cloud OSS and leave the page on GitHub Pages. See [Speed up GitHub Pages images with Alibaba Cloud OSS](2026-12-07-aliyun-oss-for-github-pages-images.md).

## Not done this time

Lazy loading — loading an image only when it scrolls into view — was not part of this pass. If the guide keeps growing, that is the next step. It is not the first thing to do before going live.
