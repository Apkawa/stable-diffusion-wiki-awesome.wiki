# Z-Image-Base

Базовая модель, мб медленнее чем turbo, но за счет того что веса в ней полные, то будет поддаваться дообучению  и дистиляции.
На момент 2025-12-12 еще не выпущена

# Z-Image-Edit

Модель для редактирования изображений, возможно будет как qwen-image-edit но более доступной для слабого железа

На момент 2025-12-12 еще не выпущена


# [Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo)

Доступная дистилированная модель которая работает на слабом железе
На 3060 6Гб генерируется за 20-30 секунд для изображения размером в 1024. В качестве clip используется qwen3

Все настройки даны для ноутбучной видеокарты 3060 6Гб

## Установка

Зависимости, для винды 10

* cuda-12.8
* Требуется последний comfyui, можно использовать portable
* triton-windows<3.4 
* Установить нужный whl под конкретный питон, куду и торч https://github.com/woct0rdho/SageAttention/releases

## Воркфлоу
Рабочий процесс  взят из [реддита](https://www.reddit.com/r/StableDiffusion/comments/1p7nklr/z_image_turbo_low_vram_workflow_gguf/?tl=ru)
<img width="1152" height="896" alt="ComfyUI_00046_" src="https://github.com/user-attachments/assets/47ed4e83-cba4-4618-90b9-cd4b6ee7ba4b" />


Скачайте изображение и загрузите в качестве рабочего процесса.

FP8 model : https://huggingface.co/T5B/Z-Image-Turbo-FP8/blob/main/z-image-turbo-fp8-e4m3fn.safetensors
GGUF text encoder : https://huggingface.co/unsloth/Qwen3-4B-GGUF/tree/main
