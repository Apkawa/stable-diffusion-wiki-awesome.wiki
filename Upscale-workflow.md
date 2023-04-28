# Методы апскейла, их сравнение и анализ

За основу возьмем, допустим такой промпт

```
detailed illustration, detailed face and eyes,landscape, [fox|1girl, fox ears, fox tail, large breasts, police uniform] full body, village street,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly
Steps: 50, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 1224271748, Size: 704x512, Model hash: 61e23e57ea, Model: mixProV4_v4, Clip skip: 2, ENSD: 31337

Used embeddings: bad-hands-5 [10ca], ng_deepnegative_v1_75t [1a3e], EasyNegative [119b]
```
![image](https://user-images.githubusercontent.com/16043/235101010-8374c249-5ef4-46ac-b3d5-3a2ac5c09af0.png)

Довольно много деталей и вот это все. Сейчас изображение 704x512

Все тесты проводятся на 3060 6Gb ноутбучной видеокарте.

# Hires. fix

Перед всеми остальными апскейлами базово нужно сначала сделать фикс хайреза.

Предварительно необходимо зафиксировать сид, покрутить нужное количество шагов и нажимаем на галочку `Hires. fix`

![image](https://user-images.githubusercontent.com/16043/235102842-8d7497c1-636d-482e-8798-2ca1348fd896.png)

Получилась такая картинка. с руками и деталями конечно есть проблемы, 
весь наш тест будет заключаться в том как сильно сможем вытянуть детали.
<details>
<summary>SPOILER</summary>

![image](https://user-images.githubusercontent.com/16043/235103559-f82f3dd8-aac6-4b57-a296-0b0ed19fffe9.png)
</details>

Картинку прожимаем в img2img

# Методики апскейла

Сравнение самих апскейлеров пока выходит за рамки этой статьи, за основу возьмем `R-ESRGAN General WDN 4xV3`



## [SD upscale](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#stable-diffusion-upscale)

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


# Links

* [Основной гайд по апскейлу в Automatic](https://rentry.org/SD_upscale)
* [Очень подробный гайд по апскейлу от анона](https://rentry.org/sd__upscale)


<!--

<details>
<summary>SPOILER</summary>


</details>

-->