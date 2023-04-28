Небольшой тест методов апскейла, их сравнение и анализ

За основу возьмем, допустим, такой промпт:

```
detailed illustration, detailed face and eyes,landscape, [fox|1girl, fox ears, fox tail, large breasts, police uniform] full body, village street,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly
Steps: 50, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 1224271748, Size: 704x512, Model hash: 61e23e57ea, Model: mixProV4_v4, Clip skip: 2, ENSD: 31337

Used embeddings: bad-hands-5 [10ca], ng_deepnegative_v1_75t [1a3e], EasyNegative [119b]
```
![image](https://user-images.githubusercontent.com/16043/235101010-8374c249-5ef4-46ac-b3d5-3a2ac5c09af0.png)

Нужно сделать довольно много деталей и вот это все. Сейчас изображение 704x512

Все тесты проводятся на 3060 6Gb ноутбучной видеокарте.

# Hires. fix в txt2img

Перед всеми остальными апскейлами базово нужно сначала сделать фикс хайреза.

Предварительно необходимо зафиксировать сид, покрутить нужное количество шагов и нажимаем на галочку `Hires. fix`

![image](https://user-images.githubusercontent.com/16043/235102842-8d7497c1-636d-482e-8798-2ca1348fd896.png)

Получилась такая картинка. с руками и деталями конечно есть проблемы, 
весь наш тест будет заключаться в том как сильно сможем вытянуть детали.
<details>
<summary>SPOILER</summary>

![image](https://user-images.githubusercontent.com/16043/235103559-f82f3dd8-aac6-4b57-a296-0b0ed19fffe9.png)
</details>

Картинку отправляем в img2img со всеми промптами

# Методы апскейла

Сравнение самих алгоритмов апскейлеров выходит за рамки этой статьи, за основу возьмем `R-ESRGAN General WDN 4xV3`.

Про алгоритмы можете почитать в [SD upscale от анона][1].

`Denoising strength` везде выбираем в `0.4` для того чтобы добавить больше деталей и исправить руки. 

## [SD upscale]

Стандартный скрипт апскейла который уже есть  в A1111

![image](https://user-images.githubusercontent.com/16043/235105906-c96c5b94-0e00-4d37-8b8b-bad4d2b9f367.png)

В img2img выбран `Denoising strength: 0.4`

Сделали первый прогон, увеличили с  1056x768 до 2112×1536

<details>
<summary>SPOILER</summary>

![image](https://user-images.githubusercontent.com/16043/235108111-d29d05e0-821b-42fc-982a-f888e6e65f2c.png)

```
detailed illustration, detailed face and eyes,landscape, [fox|1girl, fox ears, fox tail, large breasts, police uniform] full body, village street,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly
Steps: 50, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 2757604515, Size: 1056x768, Model hash: 61e23e57ea, Model: mixProV4_v4, Denoising strength: 0.4, Clip skip: 2, ENSD: 31337, SD upscale overlap: 64, SD upscale upscaler: R-ESRGAN General WDN 4xV3, Noise multiplier: 1.05

Time taken: 8m 7.18s

Torch active/reserved: 3122/3782 MiB, Sys VRAM: 5492/5938 MiB (92.49%)
```
</details>

Вроде гостов нет.
Отправляем то же изображение обратно в img2img, все остальные параметры без изменений.
Получаем ошибку `OutOfMemoryError: CUDA out of memory. `. Упс. 

На этом апскейл заканчивается, даже если выставить scale factor в 1.1

## [Ultimate SD Upscale](https://github.com/Coyote-A/ultimate-upscale-for-automatic1111)

Сторонний скрипт апскейлера. Изображение то же самое. 
В img2img выбран `Denoising strength: 0.4`

![image](https://user-images.githubusercontent.com/16043/235110573-c23311bd-3db1-4a7a-8cbf-682ef52a4542.png)

Сделали первый прогон, увеличили с  1056x768 до 2112×1536

<details>
<summary>SPOILER</summary>

![image](https://user-images.githubusercontent.com/16043/235112915-6dc792f7-af8c-4a03-aace-00df55651615.png)

```
detailed illustration, detailed face and eyes,landscape, [fox|1girl, fox ears, fox tail, large breasts, police uniform] full body, village street,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly
Steps: 50, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 1224271748, Size: 2112x1536, Model hash: 61e23e57ea, Model: mixProV4_v4, Denoising strength: 0.4, Clip skip: 2, ENSD: 31337, Ultimate SD upscale upscaler: R-ESRGAN General WDN 4xV3, Ultimate SD upscale tile_width: 512, Ultimate SD upscale tile_height: 512, Ultimate SD upscale mask_blur: 8, Ultimate SD upscale padding: 32, Noise multiplier: 1.05

Time taken: 4m 1.64s

Torch active/reserved: 2538/2698 MiB, Sys VRAM: 4362/5938 MiB (73.46%)
```
</details>

Уже с первого прохода начинают лезть ухи вместо цветов. Это дело называют гостами.
Нужно либо уменьшать денойз, либо менять промпт

![image](https://user-images.githubusercontent.com/16043/235113359-0af046c8-40d5-4c9b-a5a4-f3df38dac3c0.png)

Попытаемся увеличить еще раз в 2 раза. Остальные параметры и промпт не трогаем

c 2112×1536 до 4000×2909
<details>
<summary>SPOILER</summary>

![00002-1224271748 0](https://user-images.githubusercontent.com/16043/235117225-128c257c-15b8-48d9-bc7a-8b79275dde8c.jpg)

```
detailed illustration, detailed face and eyes,landscape, [fox|1girl, fox ears, fox tail, large breasts, police uniform] full body, village street,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly
Steps: 50, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 1224271748, Size: 4224x3072, Model hash: 61e23e57ea, Model: mixProV4_v4, Denoising strength: 0.4, Clip skip: 2, ENSD: 31337, Ultimate SD upscale upscaler: R-ESRGAN General WDN 4xV3, Ultimate SD upscale tile_width: 512, Ultimate SD upscale tile_height: 512, Ultimate SD upscale mask_blur: 8, Ultimate SD upscale padding: 32, Noise multiplier: 1.05

Time taken: 15m 2.23s

Torch active/reserved: 2538/2698 MiB, Sys VRAM: 4370/5938 MiB (73.59%)
```
</details>

Картинка превращается в игру - найди лису. Провал. Дальнейший апскейл вижу нецелесообразным

Пробуем заново, но меняем промпт на `detailed illustration, detailed face and eyes, masterpiece, best quality, highres, extremely detailed 8k wallpaper, very clear`, негатив оставляем таким же.


<details>
<summary>SPOILER</summary>

Первый проход. Гостов поменьше, но удаленные клумбы пытаются во что то превратиться, и руки тоже меняют положение.

![image](https://user-images.githubusercontent.com/16043/235119388-c555cd46-88d3-4b32-b62d-a4223cea4e52.png)

Второй проход

![00005-1224271748 0](https://user-images.githubusercontent.com/16043/235122723-7927a6a5-bff9-4cda-8dd1-2421d4b7fde6.jpg)

</details>

Крипота все равно лезет. В общем этот метод нужно уметь готовить, сходу получается весьма странно.

## [Tiled Diffusion]

Основной хинт с Tiled Vae в том что когда нажимаем Generate, в первый раз случится ошибка с OOM, но нужно нажать еще раз, и тогда подключится расширение и пойдет работа.

![image](https://user-images.githubusercontent.com/16043/235127615-c0ef5d08-196c-4502-a85c-39d27cbf9cc2.png)

### Without Noise Inversion

<details>
<summary>SPOILER</summary>
Первый прогон, увеличили с 1056x768 до 2112×1536

![image](https://user-images.githubusercontent.com/16043/235142990-2d9c30b8-2233-480d-a431-0a55d6424fc7.png)
```
detailed illustration, detailed face and eyes,landscape, [fox|1girl, fox ears, fox tail, large breasts, police uniform] full body, village street,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly
Steps: 50, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 1224271748, Size: 2112x1536, Model hash: 61e23e57ea, Model: mixProV4_v4, Denoising strength: 0.4, Clip skip: 2, ENSD: 31337, Tiled Diffusion upscaler: R-ESRGAN General WDN 4xV3, Tiled Diffusion scale factor: 2, Tiled Diffusion: "{'Method': 'MultiDiffusion', 'Latent tile width': 96, 'Latent tile height': 96, 'Overlap': 48, 'Tile batch size': 4, 'Upscaler': 'R-ESRGAN General WDN 4xV3', 'Scale factor': 2, 'Keep input size': True}", Noise multiplier: 1.05


Used embeddings: bad-hands-5 [10ca], ng_deepnegative_v1_75t [1a3e], EasyNegative [119b]

Time taken: 6m 40.00s

Torch active/reserved: 423/522 MiB, Sys VRAM: 5674/5938 MiB (95.55%)
```

Второй прогон c 2112×1536 до 4000×2909

![00009-1224271748](https://user-images.githubusercontent.com/16043/235149800-c88e09d2-0be0-4b30-b632-a5cf0238cc7c.jpg)

```
detailed illustration, detailed face and eyes,landscape, [fox|1girl, fox ears, fox tail, large breasts, police uniform] full body, village street,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly
Steps: 50, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 1224271748, Size: 4224x3072, Model hash: 61e23e57ea, Model: mixProV4_v4, Denoising strength: 0.4, Clip skip: 2, ENSD: 31337, Tiled Diffusion upscaler: R-ESRGAN General WDN 4xV3, Tiled Diffusion scale factor: 2, Tiled Diffusion: "{'Method': 'MultiDiffusion', 'Latent tile width': 96, 'Latent tile height': 96, 'Overlap': 48, 'Tile batch size': 4, 'Upscaler': 'R-ESRGAN General WDN 4xV3', 'Scale factor': 2, 'Keep input size': True}", Noise multiplier: 1.05

Used embeddings: bad-hands-5 [10ca], ng_deepnegative_v1_75t [1a3e], EasyNegative [119b]

Time taken: 30m 34.41s

Torch active/reserved: 670/1406 MiB, Sys VRAM: 5772/5938 MiB (97.2%)
```

</details>



### Noise Inversion
<details>
<summary>SPOILER</summary>

Первый прогон, увеличили с 1056x768 до 2112×1536

![image](https://user-images.githubusercontent.com/16043/235128847-2b813b31-78fb-4203-82a1-7ea38fe4cb4e.png)
```
detailed illustration, detailed face and eyes,landscape, [fox|1girl, fox ears, fox tail, large breasts, police uniform] full body, village street,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly
Steps: 50, Sampler: Euler, CFG scale: 7, Seed: 1224271748, Size: 2112x1536, Model hash: 61e23e57ea, Model: mixProV4_v4, Denoising strength: 0.4, Clip skip: 2, ENSD: 31337, Tiled Diffusion upscaler: R-ESRGAN General WDN 4xV3, Tiled Diffusion scale factor: 2, Tiled Diffusion: "{'Method': 'MultiDiffusion', 'Latent tile width': 96, 'Latent tile height': 96, 'Overlap': 48, 'Tile batch size': 4, 'Upscaler': 'R-ESRGAN General WDN 4xV3', 'Scale factor': 2, 'Keep input size': True, 'Noise inverse': True, 'Steps': 10, 'Retouch': 1, 'Renoise strength': 1, 'Kernel size': 64}", Noise multiplier: 1.05

Used embeddings: bad-hands-5 [10ca], ng_deepnegative_v1_75t [1a3e], EasyNegative [119b]

Time taken: 7m 15.70s

Torch active/reserved: 423/526 MiB, Sys VRAM: 5700/5938 MiB (95.99%)
```

Второй прогон c 2112×1536 до 4000×2909

![00007-1224271748](https://user-images.githubusercontent.com/16043/235135690-a97f40ad-10ae-4393-8bc7-a4263130b4d0.jpg)
```
detailed illustration, detailed face and eyes,landscape, [fox|1girl, fox ears, fox tail, large breasts, police uniform] full body, village street,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly
Steps: 50, Sampler: Euler, CFG scale: 7, Seed: 1224271748, Size: 4224x3072, Model hash: 61e23e57ea, Model: mixProV4_v4, Denoising strength: 0.4, Clip skip: 2, ENSD: 31337, Tiled Diffusion upscaler: R-ESRGAN General WDN 4xV3, Tiled Diffusion scale factor: 2, Tiled Diffusion: "{'Method': 'MultiDiffusion', 'Latent tile width': 96, 'Latent tile height': 96, 'Overlap': 48, 'Tile batch size': 4, 'Upscaler': 'R-ESRGAN General WDN 4xV3', 'Scale factor': 2, 'Keep input size': True, 'Noise inverse': True, 'Steps': 10, 'Retouch': 1, 'Renoise strength': 1, 'Kernel size': 64}", Noise multiplier: 1.05

Used embeddings: bad-hands-5 [10ca], ng_deepnegative_v1_75t [1a3e], EasyNegative [119b]

Time taken: 33m 35.68s

Torch active/reserved: 674/1414 MiB, Sys VRAM: 5758/5938 MiB (96.97%)
```
</details>


## [SD upscale] + [Tiled Vae][Tiled Diffusion]

Пробуем увеличить второй проход, где на предыдущем шаге получили OOM, но включаем расширение [Tiled Vae][Tiled Diffusion]

![image](https://user-images.githubusercontent.com/16043/235123595-70521b03-4966-4945-9a47-a9e6212772a3.png)

Основной хинт в том что когда нажимаем Generate, в первый раз случится ошибка с OOM, но нужно нажать еще раз, и тогда подключится расширение и пойдет работа

UPD: полтора часа генерировать. Нафиг, в другой раз

# Итого

## Потраченое время


| Метод апскейла                      | 1 проход  | 2 проход   | 
|-------------------------------------|-----------|------------|
| [SD upscale]                        | 8m 7.18s  | -          |
| [Ultimate SD Upscale]               | 4m 1.64s  | 15m 2.23s  |
| [Tiled Diffusion]                   | 6m 40.00s | 30m 34.41s |
| [Tiled Diffusion] + Noise Inversion | 7m 15.70s | 33m 35.68s |

## Сравнение

[2x upscale 4 methods compare](https://imgsli.com/MTc0MjE1)

[Ultimate SD vs Tiled Diffusion vs Tiled Diffusion Noise Inversion 4x upscale](https://imgsli.com/MTc0MjQx)

## Выводы

* [SD upscale] хорош для 2х апскейла, исправляет руки и детали, боярам можно и дальше апскейлить.
* [Ultimate SD Upscale] нужно уметь готовить, скорее всего денойз нужно ставить в `0.3`. Работает в 2 раза быстрее, но сильно перерисовывает детали
* [Tiled Diffusion] работает практически так же как SD Upscale, хорошо сохраняет исходные детали. Хорошо фиксит руки.
* [Tiled Diffusion Noise Inversion][Tiled Diffusion] меняет общую стилистику изображения в сторону упрощения цветов и текстур, может слегка поменять композицию

# Links

* [Основной гайд по апскейлу в Automatic][1]
* [Очень подробный гайд по апскейлу от анона][2]

[1]: https://rentry.org/SD_upscale
[2]: https://rentry.org/sd__upscale
[SD upscale]: https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#stable-diffusion-upscale
[Ultimate SD Upscale]: https://github.com/Coyote-A/ultimate-upscale-for-automatic1111
[Tiled Diffusion]: https://github.com/pkuliyi2015/multidiffusion-upscaler-for-automatic1111

<!--

<details>
<summary>SPOILER</summary>


</details>

-->