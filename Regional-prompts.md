Иногда бывает важно проконтролировать чтобы в каждой из части изображения было то что требуется. 
Для ванильной SD это неразрешимая задача

Допустим, нам нужны `2 кота, слева черный с зелеными глазами, справа белый с желтыми глазами, смотрят на тебя`.

Базовый промпт на английском:
`detailed illustration, two cats, (left side black cat with green eyes:1), (right side white cat cat with yellow eyes:1), ((bokeh)), looking at viewer`

# Без плагинов

Хз, никак наверное. 

# [Regional Prompter](https://github.com/hako-mikan/sd-webui-regional-prompter)

![image](https://user-images.githubusercontent.com/16043/234904853-e36ff901-3b3d-44a1-b6da-65fd93d5040f.png)

```
detailed illustration, two cats, ((bokeh)), looking at viewer, BREAK
black cat with (green eyes:1.2), BREAK
white cat cat with (yellow eyes:1.2), 
```
![image](https://user-images.githubusercontent.com/16043/234904700-a7e27e05-33b0-4386-ac36-e92acc61b258.png)

для более сложных ситуаций курить маны до просветления

Плюсы

* ТОДО

Минусы

* Для более сложных форм не подходит, регионы задаются только табличным методом
* Не для всех моделей срабатывает, лучше всего работает в revAnimated
* Синтактис довольно сложен в освоении

# [Tiled Diffusion](https://github.com/pkuliyi2015/multidiffusion-upscaler-for-automatic1111)

Особенности: по сути генерирует для каждого региона свое изображение, а потом миксует в итоговое изображение. Результат получается несколько необычный, что то вроде коллажа.

![image](https://user-images.githubusercontent.com/16043/234920367-1e662c90-7fc9-4249-bb33-a624e63cb86a.png)


* [Tutorial Multidiffusion upscaler how to + workflow v 1.1.pdf](https://github.com/Apkawa/sd-wiki-awesome/files/11345653/Tutorial.Multidiffusion.upscaler.how.to.%2B.workflow.v.1.1.pdf) by [[civitai tutorial]](https://civitai.com/models/34726/tutorial-for-multidiffusion-upscaler-for-automatic1111-detail-to-the-max)

Хинт: если не видно боксов регионов - нужно подвигать ползунки позиции или размера для каждого региона, тогда бокс появляется и его уже можно наглядно мышкой отредактировать

<details>
<summary>SPOILER</summary>

![image](https://user-images.githubusercontent.com/16043/234914165-b4ba3907-1b9f-415c-bffb-0174949e56ae.png)
</details>

Плюсы

* Интерфейс по редактированию регионов, можно задавать несколько перекрывающихся регионов
* Можно фиксировать удачные сиды для каждого региона
* Можно после фиксации регион передвинуть в другое место, или изменить размер. 
* Если наложение слишком сильное - создается микс между двумя изображениями. При должном усердии можно создать котопеса.
* Можно делать огромные картинки, они делаются потайлово

Минусы

* Картинка получается несколько размытой чем обычно



# [Latent Couple (stable-diffusion-webui-two-shot)](https://github.com/ashen-sensored/stable-diffusion-webui-two-shot)

![image](https://user-images.githubusercontent.com/16043/234930448-5837102d-aad6-41f6-a6c1-f838d7bdf265.png)
```
detailed illustration, two cats, ((bokeh)), looking at viewer
AND black cat with (green eyes:1.2)
AND white cat cat with (yellow eyes:1.2)
```
<details>
<summary>SPOILER</summary>

![image](https://user-images.githubusercontent.com/16043/234931257-d4788487-4025-4281-a90e-2960fbe989ef.png)
</details>


Плюсы

* Интерфейс по редактированию регионов, можно задавать любой формы

Минусы

* Иногда глючат маски промптов, создается лишняя
* вкладка `Rectangular` настолько укуренная что для этого был создан вот этот хелпер http://badnoise.net/latentcoupleregionmapper/
* Работает не на всех моделях, на некоторых вообще без изменений бывает. Рабочий вариант получился на mixProV4

# `split screen` / `split theme`

Возникла задумка сделать бинарного персонажа, например ангела и демона в одном лице. Рефы [split_theme](https://danbooru.donmai.us/posts?tags=split_theme&z=5)

Перепробовав все модели и промпты у меня получилось следующее:

![image](https://user-images.githubusercontent.com/16043/235367571-4e452e06-7414-44d9-9c69-557ab833f416.png)

```
ink, sketch, ray tracing, diffuse reflections, manga, detailed face and eyes, 1girl, solo, navel piercing, panties, shy, [[smile]], full body portrait, wings, long hair, looking at viewer, standing,
AND white skin, white hair, angel wings, white wears, star halo, heaven sun cloud background, light theme
AND black skin, black hair, demon wings, black wears, demon halo, hell lava background, dark theme
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t, EasyNegative
Steps: 25, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 1184485094, Size: 512x704, Model hash: 30953ab0de, Model: meinamix_meinaV8, Clip skip: 2, ENSD: 31337

Used embeddings: bad-hands-5 [10ca], ng_deepnegative_v1_75t [1a3e], EasyNegative [119b]
```

Создает идеально четкую линию разграничения, настолько четкую что даже приходится немного ослаблять влияние регионов

Основное рабочее комбо - `meinamix_meinaV8` + `Latent Couple`. Настройки почему то не попадают в метуинфу картинки, так что скрин:

![image](https://user-images.githubusercontent.com/16043/235368329-0d6cc884-7819-4ed1-a08e-97bcf0a0ddf4.png)

Если поиграться с весами и промптом можно сделать более спокойный вариант:

<details>
<summary>SPOILER</summary>

![image](https://user-images.githubusercontent.com/16043/235369016-613cb5c8-3072-43d9-b810-3f07299461bc.png)

```
ink, sketch, ray tracing, diffuse reflections, manga, detailed face and eyes, 1girl, solo, navel piercing, panties, shy, [[smile]], full body portrait, wings, long hair, looking at viewer, standing,
AND heaven sun cloud  background, angel wings, star halo, white hair, white wear,
AND hell  lava background, dark skin, daemon skin,  demon wings, demon halo, black hair, black wear,
Negative prompt: bad-hands-5, ng_deepnegative_v1_75t,  EasyNegative
Steps: 25, Sampler: DPM++ 2M Karras, CFG scale: 8, Seed: 4204178712, Size: 512x704, Model hash: 30953ab0de, Model: meinamix_meinaV8, Clip skip: 2, ENSD: 31337
```
</details>

