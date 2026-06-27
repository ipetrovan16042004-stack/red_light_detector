# RedLightAI — система детекции проезда на красный свет

Проект представляет собой Flask-приложение для загрузки изображения или видео, детекции транспортных средств и светофоров через YOLOv8, определения красного сигнала по HSV и формирования отчётов PDF/Excel.

## Структура проекта

```text
red_light_detector/
├── app.py                    # Основной Flask-сервер
├── detector.py               # Модуль детекции и обработки
├── database.py               # Работа с базой данных SQLite
├── report_generator.py       # Генерация PDF и Excel отчётов
├── requirements.txt          # Зависимости
├── static/
│   ├── css/
│   │   └── style.css         # Стили
│   ├── js/
│   │   └── main.js           # Клиентский JavaScript
│   ├── uploads/              # Загруженные файлы
│   ├── reports/              # Сформированные отчёты
│   └── results/              # Результаты обработки
├── templates/
│   ├── index.html            # Главная страница
│   └── history.html          # История обработок
└── traffic.db                # SQLite база, создаётся автоматически
```

## Системные требования

| Компонент | Минимум | Рекомендуется |
|---|---|---|
| ОС | Windows 10 / Ubuntu 20.04 / macOS 12 | Ubuntu 22.04 |
| Python | 3.9 | 3.10 — 3.11 |
| ОЗУ | 4 ГБ | 8 ГБ |
| Место на диске | 2 ГБ | 5 ГБ |
| GPU | — | NVIDIA CUDA 11.8+ |

## Шаг 1. Клонирование / создание проекта

```bash
mkdir red_light_detector
cd red_light_detector
mkdir -p static/css static/js static/results static/uploads static/reports
mkdir templates
```

Если проект получен архивом, просто распакуйте архив и перейдите в папку проекта:

```bash
cd red_light_detector
```

## Шаг 2. Создание виртуального окружения

### Windows PowerShell

```powershell
python -m venv venv
.venv\Scripts\Activate.ps1
```

Если PowerShell запрещает запуск скриптов, выполните:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.venv\Scripts\Activate.ps1
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

## Шаг 3. Установка зависимостей

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Если планируется использовать GPU NVIDIA, дополнительно установите PyTorch с поддержкой CUDA:

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118
```

## Шаг 4. Первый запуск

```bash
python app.py
```

При первом запуске библиотека `ultralytics` автоматически скачает файл весов `yolov8n.pt` с официального сервера. После этого модель кешируется локально.

Ожидаемый вывод:

```text
============================================================
  Система детекции проезда на красный свет
  Flask-сервер запущен: http://127.0.0.1:5000
============================================================
[Detector] Загрузка модели YOLOv8…
[Detector] Модель загружена.
 * Running on http://0.0.0.0:5000
```

## Шаг 5. Открытие в браузере

Откройте:

```text
http://127.0.0.1:5000
```

## Шаг 6. Тестирование

1. Перейдите на главную страницу.
2. Нажмите «выберите файл» или перетащите изображение/видео с дорожной ситуацией.
3. Нажмите «▶ Запустить анализ».
4. Дождитесь результата.
5. Посмотрите аннотированное изображение/видео и статистику.
6. Откройте страницу «История».
7. Скачайте отчёт PDF или Excel.

## Шаг 7. Остановка сервера

В терминале, где запущен сервер, нажмите:

```bash
Ctrl + C
```

## Примечания

- База `traffic.db` создаётся автоматически при первом запуске.
- Папки `static/uploads`, `static/results`, `static/reports` также создаются автоматически, но уже добавлены в архив для удобства.
- Максимальный размер загружаемого файла задан в `app.py`: 200 МБ.
- Поддерживаемые форматы: JPG, JPEG, PNG, BMP, MP4, AVI, MOV, MKV.
