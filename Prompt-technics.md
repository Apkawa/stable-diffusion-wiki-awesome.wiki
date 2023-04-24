Некоторые неочевидные особенности промптов.
Все промпты для Automatic1111 (A1111), без дополнительных плагинов

# Техники

## Смешивание

### [Prompt editing](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#prompt-editing)
Заменяем промпт после N шагов.
Позволяет поменять объект генерации на определенном шаге
`[from prompt:to prompt:step]`

Основное применение - сначала слегка задать определенную форму,а потом морфировать в другое. 

Или для фона, начать сначала рисовать белый фон, а потом белый фон выключить.


![image](https://user-images.githubusercontent.com/16043/233855261-2329c2c9-4425-49b6-88ee-6d2b887c0bd1.png)

```
detailed illustration, [icecream:volcano:0.2], ((bokeh))
Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing
Steps: 25, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 617216527, Size: 512x704, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```

Можно делать разных фуррей из котов/собак/лягух, рисуя сначала затравочный объект, а потом принудительно по коту рисуем девушку, получается девушка с кошачьими формами, или девочка в костюме лягухи. Степерь морфа нужно подбирать для желаемого результата. Еще можно этой техникой ставить позу, например `[pig:girl:0.1]`

![image|512](https://user-images.githubusercontent.com/16043/233857311-f400c16a-5946-4a73-ba3e-6d30a1669cc2.png)
![image](https://user-images.githubusercontent.com/16043/233857734-caf14c91-bf9c-4e0e-8e4d-cb4bb0f34f1e.png)


### [alternating words](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#alternating-words)

Меняем промпт каждый шаг

`[prompt1|prompt2]`

Может давать довольно неожиданные результаты.

Основное применение - смешать 2 и более промптов. 


![image](https://user-images.githubusercontent.com/16043/233856266-8f768a5d-7421-4edb-9d16-f78c1d37cfa6.png)

```
detailed illustration, [icecream| fire | cloud ] ((bokeh))
Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing
Steps: 25, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 3507941334, Size: 512x704, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```

Основное применение - создавать диковинных монстров или объединять какие то сущности и эффекты. Получаются довольно красивые и интересные вещи.

![image](https://user-images.githubusercontent.com/16043/233857107-333bd966-0759-4f3e-9165-81779686102a.png)
![image](https://user-images.githubusercontent.com/16043/233857205-2d349a8b-a0d0-4e69-86de-1f9ffd36f62f.png)


### [Composable Diffusion](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#composable-diffusion)

Вариант похож на предыдущий, но позволяет задать веса при смешивании
`a cat AND a dog`

![image](https://user-images.githubusercontent.com/16043/233858400-3f04a305-4b56-4d64-811f-8af72ad7e0a5.png)

```
detailed illustration, ice cream AND fire AND volcano AND liquid splash, portrait, looking at viewer, front, ((bokeh))
Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing
Steps: 30, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 2702640262, Size: 512x704, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```

Смешивание работает немного по другому и результаты получаются еще более непредсказуемыми в зависимости от весов.

![image](https://user-images.githubusercontent.com/16043/233858658-522122d5-c70e-4386-8a52-eb73764b0b7a.png)
![image](https://user-images.githubusercontent.com/16043/233858714-042e205d-108a-4b7d-a026-f0c6a1035975.png)

```
detailed illustration, frog AND (1girl, long hair, white hair:1.1),  portrait, looking at viewer, front, ((bokeh))
Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing
Steps: 30, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 2702640262, Size: 512x704, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```

Так же похоже что позволяет успешно комбинировать несколько концептов в одной картине

![image](https://user-images.githubusercontent.com/16043/233862468-87242166-0795-4adc-8f37-fcd39e46faea.png)
```
detailed illustration, northern lights AND crescent moon AND (owl:1.4), front, night sky, ((boken))
Negative prompt: flat color, flat shading, lowres, bad anatomy, bad hands, blurry, error, missing fingers, extra digit, fewer digits, (watermark, signature), ((cropped head)), worst quality, low quality, normal quality, jpeg artifacts, censorship, ugly, old, deformed, amateur drawing, odd, adult, breasts, makeup, piercing,, bad-hands-5, ng_deepnegative_v1_75t, EasyNegative
Steps: 30, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 3489481529, Size: 512x704, Model hash: f57b21e57b, Model: revAnimated_v121, Clip skip: 2, ENSD: 31337
```

# Ссылки

* [A1111 Features](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features) - самая главный документ - фичи автоматика, отвечает на все вопросы по промптам. Читаем до просветления.