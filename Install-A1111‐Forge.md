# [stable-diffusion-webui-forge](https://github.com/lllyasviel/stable-diffusion-webui-forge/)

Ключевые особенности этого форка:

1) Ряд оптимизаций из коробки, руками тюнить не надо

Выдержки из документации:

If you use less powerful GPU like 6GB vram, you can expect to get about 60~75% speed up in inference speed (it/s), the GPU memory peak (in task manager) will drop about 800MB to 1.5GB, the maximum diffusion resolution (that will not OOM) will increase about 3x, and the maximum diffusion batch size (that will not OOM) will increase about 4x.

medvram, lowvram, medvram-sdxl, precision full, no half, no half vae, attention_xxx, upcast unet, ... are all REMOVED. 


# Установка

[https://github.com/Apkawa/stable-diffusion-wiki-awesome/wiki/Install-Automatic1111](Install-Automatic1111) вполне подходит для форка, основные отличия только в том что нужно клонировать репозиторий форка

```
git clone https://github.com/lllyasviel/stable-diffusion-webui-forge.git
```

