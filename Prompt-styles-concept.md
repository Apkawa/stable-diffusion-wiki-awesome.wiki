Шпаргалка по стилям и концепциям. Без лор и моделей

# Детализация

Обычно пользуюсь этим

* `detailed illustration, detailed face and eyes` - укороченный вариант писи
* `detailed illustration, masterpiece, best quality, illustration, extremely detailed, detailed face and eyes` - мастерпися
* `ink, sketch, ray tracing, diffuse reflections, manga`

# Кадрирование и угол

### Кадр

* `portrait`
* `full body`
* `medium shot` 

### Угол

* `pov`
* `from above` / `from below` - вид сверху / снизу
* `from behind` / `from side` / `from front`|`front` - сзади, сбоку, спереди (устаревший таг, но нейросети срабатывают)
* `Worm's Eye View` - взгляд как бы из под земли
### Размытие фона

* `tilt shift`
* `bokeh`

## Ссылки

* [danbooru image_composition](https://danbooru.donmai.us/wiki_pages/tag_group%3Aimage_composition)
* [/r/StableDiffusion post](https://www.reddit.com/r/StableDiffusion/comments/y46k9t/describing_anglesperspectiveetc_if_you_have_any/)
* [wiki: camera angle](https://en.wikipedia.org/wiki/Camera_angle)
* [wiki: shot](https://en.wikipedia.org/wiki/Shot_(filmmaking))

# Anime

## Части тела

Примеры промптов приводить не буду, курите [danbooru tag_groups](https://danbooru.donmai.us/wiki_pages/tag_groups)

Из часто используемого:

* [hair](https://danbooru.donmai.us/wiki_pages/tag_group%3Ahair_styles)
  - short hair
  - long hair
* [ears](https://danbooru.donmai.us/wiki_pages/tag_group%3Aears_tags)
  - fox ears
  - wolf ears
* [tails](https://danbooru.donmai.us/wiki_pages/tag_group%3Atail)
  - fox tail
  - wolf tail

## Figures - Стилизация под аниме фигуры

Про все типы фигурок можно почитать в [types anime figures 1] и [types anime figures 2]

<details>
<summary>SPOILER</summary>


* `3d model, figure,character doll` - рисует в стиле кукол 
 
![image](https://user-images.githubusercontent.com/16043/235220907-618a82e8-64a1-4a0c-aef9-596ff3e0587e.png)
```
detailed illustration, (masterpiece, best quality:1.1025),illustration, extremely detailed, detailed face and eyes, 1girl,    
fox ears, fox tails, orange hair, long hair, 
1girl,solo,pov,
shy, [[[smile]]], 
(3d model, figure,character doll), chibi, lolfull body, cinematic angle 

Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing
Steps: 50, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 1224271748, Size: 704x512, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```
* `3d model, figure, pvc, model kit` - в стиле фигурок, с пластиковыми волосами

![image](https://user-images.githubusercontent.com/16043/235222698-0f86faae-37f0-4e8a-a794-eb6381a43ec3.png)
```
detailed illustration, (masterpiece, best quality:1.1025),illustration, extremely detailed, detailed face and eyes, 1girl,
fox ears, fox tails, orange hair, long hair,
1girl,solo,pov,
shy, [[[smile]]],
(3d model, figure, pvc, model kit:1.2 ), chibi, full body, cinematic angle


Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing
Steps: 25, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 3348295594, Size: 704x512, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```
* `nendoroid`

![image](https://user-images.githubusercontent.com/16043/235223291-b57fefb3-7c22-4c1d-ae84-95dbabd132f5.png)
```
detailed illustration, (masterpiece, best quality:1.1025),illustration, extremely detailed, detailed face and eyes, 1girl,
fox ears, fox tails, orange hair, long hair,
1girl,solo,pov,
shy, [[[smile]]],
(3d model, figure), (nendoroid :1.3), chibi, full body, cinematic angle


Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing
Steps: 25, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 2666203029, Size: 704x512, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```
* `resin statues` - не уверен что это работает

![image](https://user-images.githubusercontent.com/16043/235223962-4f736c02-5f17-46f5-ad92-ed4dfe92502d.png)

```
detailed illustration, (masterpiece, best quality:1.1025),illustration, extremely detailed, detailed face and eyes, 1girl,
fox ears, fox tails, orange hair, long hair,
1girl,solo,pov,
shy, [[[smile]]],
(3d model, figure), (resin statues, diorama:1.1), chibi, full body, cinematic angle

Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing
Steps: 25, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 1965815953, Size: 704x512, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```

* `unpainted figure, uncolored figure` в стиле нераскрашенных фигур. Скорее всего потребуется сильный вес и то глаза остаются раскрашенными. Проще использовать лору https://civitai.com/models/14522

![image](https://user-images.githubusercontent.com/16043/235225276-c8b8d25b-71c4-41ab-aa73-749fd04b3975.png)
```
detailed illustration, (masterpiece, best quality:1.1025),illustration, extremely detailed, detailed face and eyes, 1girl,
fox ears, fox tails, long hair,
1girl,solo,pov,
shy, [[[smile]]],
(3d model, figure), (unpainted figure, uncolored figure:1.3), chibi, full body, cinematic angle

Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing, monochrome,
Steps: 25, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 2870908314, Size: 704x512, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```
</details>

Остальные типы фигур зависят от модели и лоры. Для специализированных типов возможно придется дообучать, например про `garage kits` модели могут не знать

# Links

* [types anime figures 1]
* [types anime figures 2]
* [Stable Diffusion Prompt Book From OpenArt 11-13.pdf](https://cdn.openart.ai/assets/Stable%20Diffusion%20Prompt%20Book%20From%20OpenArt%2011-13.pdf)
* [SD prompt guide](https://stable-diffusion-art.com/prompt-guide/]



[types anime figures 1]: https://ravingotaku.com/2021/07/types-of-anime-figures.html
[types anime figures 2]: https://nekofigs.com/anime-figures-101-everything-you-need-to-know-as-a-new-collector/