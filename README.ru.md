# GTA Vice City на M5Stack Cardputer ADV · VC3D

[English](README.md) · **Русский** · [Скачать VC3D.bin](https://github.com/sanekaleskandrov/Vice-City-Cardputer-ADV/releases/latest/download/VC3D.bin) · [Все 15 кадров с платы](GALLERY.ru.md)

Порт работает на **ESP32-S3 без PSRAM**. Город, машины и пешеходы рисуются
программно в разрешении 240 × 135. Модели, текстуры и звуки подгружаются с microSD.

| Вашингтон-Бич | Полиция и движение |
|:---:|:---:|
| [![Поездка вдоль побережья](Cardputer/screens/04-drive.png)](GALLERY.ru.md) | [![Патрульная машина на перекрёстке](Cardputer/screens/10-siren.png)](GALLERY.ru.md) |
| **Пешком** | **PCJ-600** |
| ![Вид сбоку](Cardputer/screens/07-orbit.png) | ![На мотоцикле](Cardputer/screens/12-bike.png) |

Кадры сняты с экрана реального Cardputer ADV в диагностической сборке и увеличены
втрое. Новая версия с автоматическим выбором языка проверена на ПК.

## Новая прошивка DeckDuo

| Главное меню | Карточка VC3D |
|---|---|
| ![Главный экран DeckDuo](Cardputer/screens/deckduo/home-ru.png) | ![Установка VC3D](Cardputer/screens/deckduo/vice.png) |
| **Установка завершена** | **Выбор игры** |
| ![Игра на карте](Cardputer/screens/deckduo/installed.png) | ![Vice City в DeckDuo](Cardputer/screens/deckduo/ru-home-vc.png) |

Эти четыре кадра получены на ПК из рендера новой прошивки.
[Интерактивное меню DeckDuo](https://sanekaleskandrov.github.io/ru/screenshots/)

## Установка

**Если VC3D уже установлен**, скопируй [VC3D.bin](Firmware/VC3D.bin) в `/Firmware/`.
Сохрани `/Games/VC/`, включая `ramvc.sav`, `ped3d.bin`, `fx3d.bin` и `english.bin`.
Безопасно извлеки карту и выйди из режима USB-накопителя. В DeckDuo 0.2 выбери
Vice City через **W/S** и нажми **Enter**. В отдельном BinDeck выбери **VC3D.bin** и нажми **Enter** дважды.

**На чистую карту** установи игру через [магазин тестовой сборки DeckDuo](https://github.com/sanekaleskandrov/Cardputer-Ports/blob/main/store/README.ru.md).
На устройстве выбери **4 → GTA Vice City → Установить**. По умолчанию ресурсы
загружаются с GitHub. Для передачи по локальной сети есть DeckData.
Магазин сверит [41 файл](VC3D.TXT) общим объёмом около 414 МиБ. Сохранение
создаётся только при отсутствии. Кнопка **Проверить** восстанавливает повреждённые
ресурсы. Один RAM-образ без данных не запустится. Во flash его записывать не нужно.

Чтобы выбрать русский или английский язык, нажми **5** в главном меню DeckDuo.
При запуске игра читает `/DECK.LNG`. Если файла нет, действует настройка игры.

## Управление

| Клавиши | Действие |
|---|---|
| `W/S`, `A/D` | Движение, газ, тормоз, поворот |
| `F`, `Пробел` | Сесть или выйти; бег или ручник |
| `V`, `[` и `]`, `H` | Камера, обзор, гудок или сирена |
| `P`, `R` | Сохранить прогресс, повторить этап |
| `\` → `BIKE1` → `Enter` | Вызвать мотоцикл. Код `CAR11` вызывает полицейскую машину. |

[Все коды](Cardputer/reVC-ADV/CODES.md) · [Кампания](Cardputer/reVC-ADV/CAMPAIGN.md) · [Сборка](Cardputer/reVC-ADV/ram/BUILD.md) · [Проверки](Cardputer/reVC-ADV/ram/VC3D.md)

Это отдельный проект портативной версии. [Форк reVC-ADV с историей](https://github.com/sanekaleskandrov/reVC-ADV/tree/cardputer-adv)
поддерживается отдельно. Определения команд SCM и чтение параметров основаны
на работе авторов re3/reVC и [Potato Edition от Velipetroll](https://github.com/Velipetroll/GTA_VC_POTATO_EDITION_-reVC-/tree/aefbb049dc5ecac9f113322bd8034680a82822b3).

[Другие игры для Cardputer ADV](https://github.com/sanekaleskandrov/Cardputer-Ports/blob/main/README.ru.md)
