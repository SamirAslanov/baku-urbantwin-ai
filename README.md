# Bakı UrbanTwin AI

Интерактивный прототип AI-диспетчера городской инфраструктуры и дорожных работ для центра Баку (коридор: ул. 28 Мая — м. Сахиль — пр. Нефтяников — пл. Азнефть).

Interactive GovTech prototype for synchronizing municipal utility excavations and roadworks in central Baku (28 May St — Sahil — Neftchilar Ave — Azneft Square).

## Возможности прототипа / Key Features

- **Режим «Как сейчас» vs «AI-диспетчер»:** сравнение разрозненного графика служб (`Azərsu`, `AAYDA`, `Azərişıq`, `Azəristiliktəchizat`, `Aztelekom`) и синхронизированного расписания.
- **Пространственная кластеризация:** автоматическое объединение работ в радиусе ≤ 550 м в единое окно, чтобы исключить повторное вскрытие асфальта.
- **Ночные окна (00:00–06:00):** перенос допустимых работ на ночь для снижения дневной нагрузки на трафик.
- **Живые метрики и аудит:** расчёт дней перекрытий, повторных раскопок, потерь времени в пробках, экономии бюджета (AZN) и 12-недельного графика нагрузки.
- **Интерактивное добавление заявок:** моделирование новых работ на узлах центра Баку прямо в браузере.

## Стек / Tech Stack

- Static HTML5 / Vanilla JS (no build step required, ready for GitHub Pages)
- [Tailwind CSS](https://tailwindcss.com/)
- [Leaflet](https://leafletjs.com/) + ArcGIS MapServer tiles
- [Chart.js](https://www.chartjs.org/)
- [Lucide Icons](https://lucide.dev/)

## Запуск и публикация / Run & Deploy

1. Откройте `index.html` в любом современном браузере (или загрузите содержимое в репозиторий GitHub).
2. Для публикации живого демо включите **Settings → Pages → Deploy from a branch (`main` / `root`)**.
