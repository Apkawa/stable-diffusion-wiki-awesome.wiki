# SDXL 1.0

## Links

* https://education.civitai.com/sdxl-1-0/

# SDXL Turbo 1.0

Новая модель которая позволяет генерировать изображения за один шаг с приемлемым качеством и общим временем за 1 секунду

Основные настройки

* Количество шагов не должно превышать 1
* CFG scale: 1 -- 1.2
* Size: 512x512
* Для работы модели в a1111 с 6Gb vram нужен параметр  `--lowvram` 

Особенности модели:

* Работает быстро, практически в реалтайме
* Понимает что надо вставить осмысленный текст
* Вообще в целом хорошо понимает запросы и композицию
* Есть проблемы с лицами

![image](https://github.com/Apkawa/stable-diffusion-wiki-awesome/assets/16043/f93ac91e-7fa9-42a1-8fbc-6c8a603aeea3)

```
evil darkest mushroom stands on grass and holding paper with text "SD" , portrait photorealistic, hdr
Steps: 1, Sampler: DPM++ 2M Karras, CFG scale: 1, Seed: 1638171564, Size: 512x512, Model hash: e869ac7d69, Model: sd_xl_turbo_1.0_fp16, Clip skip: 2, Version: v1.7.0

Time taken: 2.9 sec.
```

![image](https://github.com/Apkawa/stable-diffusion-wiki-awesome/assets/16043/856a0964-a872-4f58-a8c1-c349ea4c5070)
```
Girl with Shamisen, 1970s fire-engulfed Mercedes-Benz behind her, Mount Fuji looms on the horizon
Steps: 1, Sampler: DPM++ 2M Karras, CFG scale: 1, Seed: 1580543212, Size: 512x512, Model hash: e869ac7d69, Model: sd_xl_turbo_1.0_fp16, Clip skip: 2, Version: v1.7.0

Time taken: 2.9 sec.
```

## Links

* https://stability.ai/news/stability-ai-sdxl-turbo
* https://stable-diffusion-art.com/sdxl-turbo/
* https://education.civitai.com/quickstart-guide-to-sdxl-turbo/
* https://vc.ru/services/935337-stability-ai-predstavila-sdxl-turbo-pozvolyayushchuyu-generirovat-izobrazheniya-v-rezhime-realnogo-vremeni-za-207-millisekund8