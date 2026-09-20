# MVP Launch OS — delivery

## Что собрано

- `index.html` — interactive Architecture Atlas по текущей архитектуре проекта.
- `sprut-most-launch-room.html` — 12-слайдовая интерактивная стратегия SPRUT/MOST Launch Room.
- `SPRUT_MOST_Launch_Room_Strategy_RU.md` — короткая стратегическая версия: объяснение, слайды, аудиоскрипт, планы и делегирование.
- `lab/index.html` — вход в лабораторию форматов.
- `lab/orbit-3d.html` — 3D WebGL-орбита архитектуры.
- `lab/cinematic-scroll.html` — scroll-driven презентация.
- `lab/cockpit.html` — command cockpit для demo-разбора.
- `lab/launch-os-data.js` — общая модель шагов для всех форматов.
- `README.md` — точка входа в пакет.
- `.nojekyll` — готовность к GitHub Pages без Jekyll-обработки.
- `outputs/MVP_Launch_OS_simple_presentation.pptx` — старая простая PPTX-версия сохранена.

## Как открыть

Живая ссылка:

```text
https://vitaliy-demidov.github.io/mvp-launch-os-architecture-atlas/
https://vitaliy-demidov.github.io/mvp-launch-os-architecture-atlas/sprut-most-launch-room.html
```

Лаборатория форматов:

```text
https://vitaliy-demidov.github.io/mvp-launch-os-architecture-atlas/lab/
https://vitaliy-demidov.github.io/mvp-launch-os-architecture-atlas/lab/orbit-3d.html
https://vitaliy-demidov.github.io/mvp-launch-os-architecture-atlas/lab/cinematic-scroll.html
https://vitaliy-demidov.github.io/mvp-launch-os-architecture-atlas/lab/cockpit.html
```

Локально:

```bash
cd "/Users/vitalij/Documents/архитектура приложения эл"
python3 -m http.server 8000
```

Потом открыть:

```text
http://127.0.0.1:8000/
```

Также можно открыть файл напрямую:

```text
/Users/vitalij/Documents/архитектура приложения эл/index.html
```

## Что проверить перед публикацией

- Все 9 шагов кликаются.
- `Провести цикл`, `‹`, `›`, стрелки клавиатуры и пробел работают.
- `Режим показа`, `F`, `Esc` и URL hash `#slide-N` работают.
- Кнопки внутри рабочей поверхности обновляют inspector.
- `Форматы` открывает лабораторию разных сценариев показа.
- В 3D-версии canvas не пустой, узлы кликаются, fallback не ломает страницу.
- В scroll-версии шаги перелистываются колесом, кнопкой и клавиатурой.
- В cockpit-версии шаги и действия обновляют правый inspector.
- На мобильной ширине нет горизонтального скролла и наложений текста.
- Если нужен GitHub Pages, загрузить `index.html`, `README.md`, `DELIVERY.md`, `.nojekyll` и папку `lab/`.

## Следующее решение

После публикации можно выбрать главный формат для внешней ссылки: строгий atlas, 3D wow-demo, cinematic story или рабочий cockpit.
