# Станислав Соловцов

Учусь на четвёртом курсе бакалавриата по профилю «Машинное обучение и ИИ». Работаю с изображениями и текстом, учусь делать ML-эксперименты воспроизводимыми. Больше всего меня интересует, где модель ошибается и как показать это пользователю.

[English](#stanislav-solovtsov) · [Карта гарей](https://github.com/GundosCore/amur-burned-area) · [Резюме](https://github.com/GundosCore/resume-consistency-checker) · [Компьютерное зрение](https://github.com/GundosCore/cv-2026-solovtsov)

## Избранные проекты

### [Карта выгоревших участков Амурской области](https://github.com/GundosCore/amur-burned-area)

Как меняется оценка площади гари, если к одной паре снимков Sentinel‑2 применить три разных метода? Я руководил командой из четырёх человек, объединил dNBR, Random Forest и CatBoost в сервисе FastAPI и на интерактивной карте. Настроил DVC, Docker Compose и GitHub Actions.

При сверке результатов Windows и Docker обнаружилась любопытная деталь. Контрольные суммы файлов GeoTIFF различались, хотя сетки и значения пикселей совпадали для всех трёх методов.

[Посмотреть карту](https://github.com/GundosCore/amur-burned-area/blob/main/docs/map-preview.png) · [Сравнить методы](https://github.com/GundosCore/amur-burned-area/blob/main/test/runs/boosting/comparison.md) · [Проверка воспроизводимости](https://github.com/GundosCore/amur-burned-area/blob/main/test/unit/test_reference.py)

### [Проверка согласованности резюме](https://github.com/GundosCore/resume-consistency-checker)

На хакатоне АИст мы создали прототип, который ищет противоречия в русскоязычных резюме и предлагает вопросы для интервью. Я отвечал за интерфейс и пользовательский сценарий. В репозитории есть примеры, на которых видно, почему дату начала карьеры легко перепутать с датой освоения технологии.

### [Компьютерное зрение на Oxford-IIIT Pet](https://github.com/GundosCore/cv-2026-solovtsov)

Я проверил разметку и сгруппировал похожие фотографии до разделения данных. Сравнил четыре способа дообучения ResNet‑18 и подобрал порог для YOLO11n. На тесте детектор правильно определил положение головы и породу животного в 52 случаях из 59.

[Аудит данных](https://github.com/GundosCore/cv-2026-solovtsov/tree/main/lab03) · [Ошибки классификации](https://github.com/GundosCore/cv-2026-solovtsov/blob/main/lab04/results/worst10.png) · [Детекция](https://github.com/GundosCore/cv-2026-solovtsov/tree/main/lab05)

---

## Stanislav Solovtsov

I'm a final-year Machine Learning and AI undergraduate working with images and text. I'm interested in reproducible experiments, model errors and how to communicate uncertainty to users.

- **[Mapping burned areas with Sentinel‑2](https://github.com/GundosCore/amur-burned-area).** I led a team of four, integrated three methods into a FastAPI service and an interactive map, and set up DVC, Docker Compose and GitHub Actions. I checked that Windows and Docker produced identical pixel predictions despite differences in the GeoTIFF files.
- **[Résumé consistency checker](https://github.com/GundosCore/resume-consistency-checker).** I designed the web interface and user flow for our АИст hackathon prototype. The public examples illustrate when rule-based checks miss context in a résumé.
- **[Computer vision on Oxford-IIIT Pet](https://github.com/GundosCore/cv-2026-solovtsov).** I grouped related images before splitting the dataset, compared four ResNet‑18 training strategies and evaluated YOLO11n for detecting pets’ heads and identifying their breeds.
