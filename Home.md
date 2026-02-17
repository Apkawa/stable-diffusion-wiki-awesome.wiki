# Обновления

## 2026

* Image
  * [Flux-2 Klein](https://bfl.ai/models/flux-2-klein) - Довольно быстрая модель c редактированием, разделены на 9b и 4b. Умеет в текст, и довольно хорошее редактирование которое не занимает долго времени. Qwen-Image-Edit можно удалять. для 4b distil скорость генерации даже меньше чем z-image-turbo, но есть некоторые проблемы с анатомией, реализмом и текстом, в общем, дополняют друг друга.
  * [Anima 2B](https://huggingface.co/circlestone-labs/Anima) - 2B модель которая использует в качестве энкодера Qwen3-0.6B. Практически заменяет Illustrous, знает художников, множество стилей, а еще довольно просто [тренируется](https://huggingface.co/circlestone-labs/Anima/discussions/35), ноутбука 3060 6гб хватает для обучения лоры

## 2025

* Image
  * [Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) - доступная быстрая модель которая работает на картошке и умеет в контекст. На 3060 6Гб генерируется за 20-30 секунд для изображения размером в 1024
  * [Flux-2](https://flux2.io/) для бояр c 24гб vram
  * [Qwen Image](https://huggingface.co/Qwen/Qwen-Image) - тяжелая модель для бояр
  * [Qwen Image Edit](https://huggingface.co/Qwen/Qwen-Image-Edit) - модель для редактирования или создания изображений, понимает контекст того что ты хочешь сделать, например взять персонажа из фото и что то сделать с ним или перенести куда то. Несмотря на вес и скорость - функциональность того стоит
  * [Qwen Image Edit 2509](https://huggingface.co/Qwen/Qwen-Image-Edit-2509) - обновление модели для работы с несколькими входными изображениями
* Video
  * [WAN 2.2](https://github.com/Wan-Video/Wan2.2) - видеомодель, тоже доступная.
  * [LTX-2](https://huggingface.co/Lightricks/LTX-2) - доступная видео модель с генерацией/синхронизацией аудио.

* Speedups
  * [SageAttention](https://github.com/thu-ml/SageAttention) - ускорение генерации на 30-50%





# Гайды

* [Составляем промпт для SD](https://teletype.in/@stablediffusion/artists_for_prompts)
* [2ch /NAI/ Guide](https://rentry.org/2ch_nai_guide)
* [Гайд по LoRA](https://rentry.org/2chAI_LoRA_Dreambooth_guide)
* [Текстуальная инверсия и Dreambooth SD Optimised](https://teletype.in/@stablediffusion/dreambooth_textual-inversion)
* [Очень подробный гайд по апскейлу от анона](https://rentry.org/sd__upscale)
* [ещё один гайд по апскейлу в Automatic](https://rentry.org/SD_upscale)
* [Много ссылок. База данных по сбору и генерации контента (промпты, модели, обучение etc)](https://rentry.org/sdgoldmine)
* https://rentry.co/sdg-link
* [Tools and Resources for AI Art](https://pharmapsychotic.com/tools.html)


Ссылки с форча:

* New User Guide: https://rentry.org/voldy
* VAE (Important): https://rentry.org/sdvae
* Controlnet: https://rentry.org/dummycontrolnet
* Animation: https://rentry.org/AnimAnon
* Samplers: https://stable-diffusion-art.com/samplers/
* A1111 Wiki: [github.com/AUTOMATIC1111/stable-diffusion-webui/wiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki)
* Link Hub: https://rentry.org/sdg-link
* LoRa Training: https://github.com/derrian-distro/LoRA_Easy_Training_Scripts
* Tags for prompting: https://danbooru.donmai.us/wiki_pages/tag_groups
* Embeddings: https://rentry.org/embeddings
* OP Pasta: https://rentry.org/degenpasta

### Local install
* Automatic1111: https://github.com/automatic1111/stable-diffusion-webui
* ComfyUI (Node-based): https://rentry.org/comfyui
* SD.Next (Automatic1111 fork): https://github.com/vladmandic/automatic
* Mac: http://drawthings.ai/ (settings: all compute units, enable metal flash)
* AMD GPU: https://rentry.org/sdg-link#amd-gpu
* CPU: http://rentry.org/cputard

## Книжки

* [Stable Diffusion Prompt Book From OpenArt 11-13.pdf](https://cdn.openart.ai/assets/Stable%20Diffusion%20Prompt%20Book%20From%20OpenArt%2011-13.pdf)
* [A Traveler’s Guide to the Latent Space](https://sweet-hall-e72.notion.site/A-Traveler-s-Guide-to-the-Latent-Space-85efba7e5e6a40e5bd3cae980f30235f)
*


## Где искать модели

* https://civitai.com/models
* [civitaiarchive.com](http://civitaiarchive.com/) - поиск удаленных моделей с цивита
* https://huggingface.co/
* https://tensor.art/


## Сайты с галереей промптов для вдохновения

* https://majinai.art/ - можно фильтровать в разрезе конкретной модели
* https://civitai.com/images - этот сайт не только место где можно скачать лору и модели, но и так же посмотреть галерею промптов
* [lexica.art](https://lexica.art/)   
* [prompthero.com](https://prompthero.com/)
* https://www.shakker.ai/
* https://pixai.art/en

## Сайты с галереей без промптов, для вдохновения + использовать WD14 или еще какой то теггер.

* https://www.deviantart.com/ - 
* https://www.pixiv.net/en/
* https://www.behance.net/
* http://artstation.com/
* https://www.newgrounds.com/art
* https://dribbble.com/

* [на reddit /r/StableDiffusion](https://www.reddit.com/r/StableDiffusion/?f=flair_name%3A%22Prompt%20Included%22) 

# Сайты с галереей художников и стилей

* https://weirdwonderfulai.art/resources/disco-diffusion-70-plus-artist-studies/
* https://weirdwonderfulai.art/resources/stable-diffusion-xl-sdxl-artist-study/
* https://supagruen.github.io/StableDiffusion-CheatSheet
* https://stablediffusion.fr/artists
* https://decentralizedcreator.com/list-of-artists-supported-by-stable-diffusion
* https://rentry.org/artists_sd-v1-4
* https://rentry.org/faces-faces-faces
* https://rentry.org/anime_and_titties
* https://www.urania.ai/top-sd-artists
* https://sgreens.notion.site/sgreens/4ca6f4e229e24da6845b6d49e6b08ae7
* https://proximacentaurib.notion.site/e28a4f8d97724f14a784a538b8589e7d
* https://promptmania.site/ --- [reddit](https://www.reddit.com/r/StableDiffusion/comments/1ppouf5/i_made_this_promptbuilder_for_zimagefluxnanobanana/)
* https://choppu.github.io/prompt-base/   --- [reddit](https://www.reddit.com/r/StableDiffusion/comments/1pt2ncf/promptbase_yet_another_prompt_manager_opensource/)
* https://github.com/BesianSherifaj-AI/camera-prompts  ---  [reddit](https://www.reddit.com/r/StableDiffusion/comments/1pcgsen/comprehensive_camera_shot_prompts_html/)
* https://github.com/ThetaCursed/Anima-Style-Explorer [reddit](https://www.reddit.com/r/StableDiffusion/comments/1r75dhy/anima_2b_style_explorer_now_has_5000_danbooru/)



## Списки нейронок

* [ai-collection/ai-collection](https://github.com/ai-collection/ai-collection/blob/main/README.ru.md)
