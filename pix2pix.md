# pix2pix

Эта штука позволяет добавить или убрать детали на изображении, описывая в промпте что хочешь сделать. 


# Установка

Расширения не требуется, нужна только модель для img2img

Из https://huggingface.co/timbrooks/instruct-pix2pix/ cкачиваете  [instruct-pix2pix-00-22000.safetensors](https://huggingface.co/timbrooks/instruct-pix2pix/resolve/main/instruct-pix2pix-00-22000.safetensors) и положить в `Stable-Diffusion/`

# Как это работает

Можно посмотреть [видео от xpuct](https://www.youtube.com/watch?v=2VCZ9meOJOI) для большего понимания, разница только в том что в актуале делаем все в вкладке img2img

Расширенный интерфейс включается при выборе модели instruct-pix2pix, добавляется крутилка Image CFG Scale

![image](https://user-images.githubusercontent.com/16043/230855785-756b55e8-2084-4dc4-8fd6-d352c3b488f5.png)


# Ссылки

* https://github.com/Klace/stable-diffusion-webui-instruct-pix2pix
* https://www.youtube.com/watch?v=2VCZ9meOJOI