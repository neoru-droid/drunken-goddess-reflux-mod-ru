# Drunken Goddess Reflux - Mod-Menu & Cheat Engine Table

[Русская версия ниже](#ru)

![Cover](media/cover_wide.png)

In-game **Goddess Bar Tray** overlay and free **Cheat Engine table (`.CT`, +13)** for **Drunken Goddess Reflux** (`PUKEY GODDESS SHOT TRICK`, verified on `Ver.1.0.2`, Steam `BuildID 27430232`, UE 5.8). Everything runs locally through dynamic UE 5.8 reflection without modifying game archives or executables.

## Download

- **Open Release (`v1.0`, Mod-Menu + `.CT` `+13`):** [Latest Release on GitHub](https://github.com/neoru-droid/drunken-goddess-reflux-mod-ru/releases/latest) - includes `DrunkenGoddessReflux-ModMenu-v1.0.zip`, `DrunkenGoddessReflux_CheatTable_v1.0.zip`, and standalone RU/EN `.CT` tables for Cheat Engine 7.5+.
- **Game page, screenshots & demo video:** [neoru-droid.com/en/games/drunken-goddess-reflux/](https://neoru-droid.com/en/games/drunken-goddess-reflux/)

## In-Game Mod-Menu Features

- **3-Glass Brass X-Ray Strip (`F2`):** sits directly under the three shot glasses and shows the exact drink, alcohol delta, and TP. Auto-hides on menus and bottle selection, includes one-click reveal (`K` / `Alt+K`), drink swap (Holy Water `-3` / Hellspiritus `+9`), and glass removal.
- **Bar Table & Alcohol Control (`F1`):** live player and Femme Soule alcohol and TP controls, Keep Sober lock (`F3`), lock Femme at `Max - 1`, instant Bust trigger, and drunk screen blur toggle.
- **Trick Cards:** clear seals, face-down locks, and restrictions automatically or on demand, plus add trick cards to hand.
- **Coin Flip & Economy:** always win coin flips, zero coin spend cost, `x1/x2/x5/x10` coin gain multiplier, and Femme rule gauge reset.
- **Wallet & Keys:** add coins, boost max alcohol tolerance, unlock bar drinks, and grant Gold, Silver, and Goddess Fragment keys.
- **RU / EN switch & Panic Reset (`Alt+0`):** switch interface language on the fly and reset all active toggles cleanly.

## Free Cheat Engine Table (`v1.0`, `+13`)

- Keep Player Sober (`Alcohol = 0`)
- Lock Player Alcohol at 10 (safely clamped when `Max <= 10`)
- Femme Soule Near Bust (`Alcohol = Max - 1`)
- Disable Drunk Blur (Clear Screen)
- Freeze Coins (Current Value)
- Add `+500` Coins & `+5` Player Max Alcohol (one-shot)
- Live pointers: Coins, Player Alcohol, Max Alcohol, Player TP, Femme Soule Alcohol
- Panic Reset (disable all cheats and restore screen blur)

## Installation

1. **Mod-Menu:** extract `winhttp.dll` from `DrunkenGoddessReflux-ModMenu-v1.0.zip` into `PUKEY_GODDESS_SHOT_TRICK\Binaries\Win64\` next to `PUKEY_GODDESS_SHOT_TRICK-Win64-Shipping.exe`. On Steam Deck add `WINEDLLOVERRIDES="winhttp=n,b" %command%`.
2. **Cheat Engine Table:** download `DrunkenGoddessReflux_CheatTable_v1.0.zip` (or the standalone `.CT` file) from [Releases](https://github.com/neoru-droid/drunken-goddess-reflux-mod-ru/releases/latest), attach Cheat Engine 7.5+ to `PUKEY_GODDESS_SHOT_TRICK-Win64-Shipping.exe`, and enable `[Enable] Drunken Goddess Reflux: UE 5.8 Live Resolver` first.

---

<a id="ru"></a>

# Drunken Goddess Reflux - Мод-меню и таблица Cheat Engine

Оверлей **Кованый поднос богини** и таблица **Cheat Engine (`.CT`, +13)** для **Drunken Goddess Reflux** (`PUKEY GODDESS SHOT TRICK`, проверено на `Ver.1.0.2`, Steam `BuildID 27430232`, UE 5.8). Всё работает локально без изменения архивов игры.

## Скачать

- **Открытый релиз (`v1.0`, мод-меню + `.CT` `+13`):** [Свежий релиз на GitHub](https://github.com/neoru-droid/drunken-goddess-reflux-mod-ru/releases/latest) - архивы мод-меню и таблиц RU/EN для Cheat Engine 7.5+.
- **Страница игры, скриншоты и видео-демо:** [neoru-droid.com/games/drunken-goddess-reflux/](https://neoru-droid.com/games/drunken-goddess-reflux/)

## Что умеет мод-меню

- **Живой рентген 3 рюмок (`F2`):** латунная полоса под тремя рюмками показывает точный напиток, градус и TP. Появляется только когда на столе стоят рюмки, умеет открывать их на столе (`K` / `Alt+K`), подменять напиток (Святая вода `-3` / Адский спирт `+9`) и убирать рюмку со стола.
- **Контроль стола и градуса (`F1`):** настройка градуса и TP игрока и Фамм Суль, вечная трезвость (`F3`), замок Фамм на пороге (`Макс - 1`), кнопка срыва и отключение пьяного размытия экрана.
- **Карты хитростей:** снятие печатей, переворота и запретов вручную или автоматически, плюс выдача нужной карты в руку.
- **Монетка и экономика:** победа в подбрасывании монетки, бесплатные траты монет, множитель монет `x1/x2/x5/x10` и сброс шкалы правила Фамм.
- **Кошелёк и ключи:** начисление монет, увеличение макс. алкоголя, открытие напитков бара и выдача Золотого, Серебряного ключей и Осколка богини.
- **Язык `RU / EN` и сброс (`Alt+0`):** переключение языка в один клик и полный откат всех включённых функций.

## Что есть в таблице `.CT` (`v1.0`, `+13`)

- Вечная трезвость игрока (`Алкоголь = 0`)
- Зафиксировать алкоголь игрока = 10 (с безопасным ограничением при `Макс <= 10`)
- Фамм Суль на пороге срыва (`Алкоголь = Макс - 1`)
- Отключение пьяного размытия экрана
- Заморозить монеты (текущее значение)
- Разовое начисление `+500` монет и `+5` к макс. алкоголю игрока
- Живые указатели: Монеты, Алкоголь игрока, Макс. алкоголь игрока, TP игрока, Алкоголь Фамм Суль
- Сброс всех активных функций (`Panic Reset`)

## Как запустить

1. **Мод-меню:** распакуй `winhttp.dll` из `DrunkenGoddessReflux-ModMenu-v1.0.zip` в `PUKEY_GODDESS_SHOT_TRICK\Binaries\Win64\` рядом с `PUKEY_GODDESS_SHOT_TRICK-Win64-Shipping.exe`. На Steam Deck добавь `WINEDLLOVERRIDES="winhttp=n,b" %command%`.
2. **Таблица `.CT`:** скачай `DrunkenGoddessReflux_CheatTable_v1.0.zip` или готовый `.CT` из раздела [Релизы](https://github.com/neoru-droid/drunken-goddess-reflux-mod-ru/releases/latest), подключи Cheat Engine 7.5+ к `PUKEY_GODDESS_SHOT_TRICK-Win64-Shipping.exe` и сначала поставь галочку на `[Включить] Поиск памяти UE 5.8`.

## Обновления и обратная связь

Если вышел новый патч Steam или что-то сломалось, напиши в [Issues](https://github.com/neoru-droid/drunken-goddess-reflux-mod-ru/issues) или в Telegram `@neoru_droid`.
