# ʕ•ᴥ•ʔ Wallpapers by zev1ce — Obsidian Violet Companion

<p align="center">
  <img src="https://img.shields.io/badge/Source-wallhaven.cc-a78bfa?style=flat-square&labelColor=15111f" alt="wallhaven.cc">
  <img src="https://img.shields.io/badge/Format-PNG_%7C_JPG-c4b5fd?style=flat-square&labelColor=15111f" alt="PNG / JPG">
  <img src="https://img.shields.io/badge/Engine-awww-a78bfa?style=flat-square&labelColor=15111f" alt="awww">
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-GPL_v3-c4b5fd?style=flat-square&labelColor=15111f" alt="GNU GPL v3">
  </a>
</p>

> *"Dark rice needs bright walls." — обои, которые реально стоят у меня на рабочем столе.*

<p align="center">
  <img src="wallhaven-v9vyzp.jpg" alt="featured wallpaper" width="100%">
</p>

Небольшая, но отобранная вручную коллекция обоев для моей рабочей станции на Arch Linux + Mango (mangowm). Никаких тысяч папок с мусором: только то, что я сам выбрал и не удалил через неделю. Всё отсюда лежит у меня на рабочем столе, первоисточник большинства работ: [wallhaven.cc](https://wallhaven.cc) (⌐■_■)

Репозиторий дополняет [dotfiles](https://github.com/kudryashalex367-create/dotfiles): скрипты оттуда берут картинки напрямую из `~/wallpapers`.

---

## (•̀ᴗ•́)و Содержание

- [Что внутри](#inside)
- [Как это работает с моим сетапом](#setup)
- [Установка](#install)
- [Галерея](#gallery)
- [Авторские права](#rights)

---

<a id="inside"></a>

## ٩(◕‿◕)۶ Что внутри

- (✿◠‿◠) **Вайб:** тёплые закаты, сакура, пустые станции, аниме-девочки на верандах, серебристый Porsche 930 и гора Фудзи
- (☞ﾟヮﾟ)☞ **Форматы:** `.png` и `.jpg`

Идея контраста простая: интерфейс оформлен в стиле Obsidian Violet, поэтому цветные арты работают как единственный источник сочного живого света на экране, мягко подсвечивая матовое стекло терминала и панелей.

---

<a id="setup"></a>

## (ง •̀_•́)ง Как это работает с моим сетапом

Обои меняются через awww с 144 Hz wipe-шторкой. Два хоткея в Mango:

| Комбинация | Действие |
|---|---|
| `Super + A` | Случайные обои в один клик со 144Hz шторкой (`wall-random`) |
| `Super + W` | Интерактивное меню выбора обоев из `~/wallpapers` (Fuzzel + `awww`) |

> (ノಠ益ಠ)ノ Папка должна лежать именно в `~/wallpapers`, иначе скрипты из [dotfiles](https://github.com/kudryashalex367-create/dotfiles) её не найдут.

---

<a id="install"></a>

## ヽ(´▽`)/ Установка

Если у тебя уже стоят мои dotfiles, установщик сам скачивает обои в `~/wallpapers`. Скачать или обновить коллекцию отдельно, без установки пакетов и правки конфигов:

```bash
cd ~/dotfiles
./setup.sh --wallpapers-only
```

Что делает режим:

* нет каталога `~/wallpapers` → скачивает коллекцию с закреплённого коммита;
* каталог уже есть и это чистый git-репозиторий → обновляет только fast-forward из `main`;
* есть локальные изменения → обновление пропускается, ничего не затирается.

Каждый файл сверяется по sha256 из manifest установщика, поэтому подменённая по дороге картинка не пройдёт. Посмотреть план без изменений: `./setup.sh --wallpapers-only --dry-run`. С `--monitor-only` флаг несовместим.

Вручную, без установщика:

```bash
git clone https://github.com/kudryashalex367-create/wallpapers.git ~/wallpapers
```

Хочешь использовать обои без моих скриптов, например поставить вручную:

```bash
# одним файлом через awww
awww img ~/wallpapers/wallhaven-v9vyzp.jpg --transition-type wipe

# или любым другим способом (swaybg, swww, GNOME и т.д.)
```

> (｡◕‿◕｡) Если репозиторий нужен только ради пары картинок, скачай нужный файл прямо со страницы репозитория через веб-интерфейс, клонировать всё необязательно.

---

<a id="gallery"></a>

## (づ｡◕‿‿◕｡)づ Галерея

<details>
<summary><b>Показать все обои</b> (18 изображений, галерея свёрнута по умолчанию)</summary>

<br>

| | | |
|:---:|:---:|:---:|
| <img src="0anime9.jpg" width="280" alt="0anime9"><br>`0anime9.jpg` | <img src="37.jpg" width="280" alt="37"><br>`37.jpg` | <img src="59919008_p0.png" width="280" alt="59919008"><br>`59919008_p0.png` |
| <img src="aafcf6cf516a7ed7d12265dabd58bfb1.jpg" width="280" alt="aafcf6"><br>`aafcf6cf516a7ed7d12265dabd58bfb1.jpg` | <img src="anime_skull.png" width="280" alt="Anime skull"><br>`anime_skull.png` | <img src="lain.png" width="280" alt="Serial Experiments Lain"><br>`lain.png` |
| <img src="wallhaven-281d5y.png" width="280" alt="Wallhaven 281d5y"><br>[281d5y](https://wallhaven.cc/w/281d5y) | <img src="wallhaven-gwpl9e.png" width="280" alt="Wallhaven gwpl9e"><br>[gwpl9e](https://wallhaven.cc/w/gwpl9e) | <img src="wallhaven-k82d91.png" width="280" alt="Wallhaven k82d91"><br>[k82d91](https://wallhaven.cc/w/k82d91) |
| <img src="wallhaven-k881zd.jpg" width="280" alt="Wallhaven k881zd"><br>[k881zd](https://wallhaven.cc/w/k881zd) | <img src="wallhaven-k8loqq.jpg" width="280" alt="Wallhaven k8loqq"><br>[k8loqq](https://wallhaven.cc/w/k8loqq) | <img src="wallhaven-l315vy.png" width="280" alt="Wallhaven l315vy"><br>[l315vy](https://wallhaven.cc/w/l315vy) |
| <img src="wallhaven-lywpjl.jpg" width="280" alt="Wallhaven lywpjl"><br>[lywpjl](https://wallhaven.cc/w/lywpjl) | <img src="wallhaven-pomle9.jpg" width="280" alt="Wallhaven pomle9"><br>[pomle9](https://wallhaven.cc/w/pomle9) | <img src="wallhaven-qrz9wl.jpg" width="280" alt="Wallhaven qrz9wl"><br>[qrz9wl](https://wallhaven.cc/w/qrz9wl) |
| <img src="wallhaven-v9vyzp.jpg" width="280" alt="Wallhaven v9vyzp"><br>[v9vyzp](https://wallhaven.cc/w/v9vyzp) | <img src="wallhaven-ymgo5l.png" width="280" alt="Wallhaven ymgo5l"><br>[ymgo5l](https://wallhaven.cc/w/ymgo5l) | <img src="wallhaven-yqg6r7.jpg" width="280" alt="Wallhaven yqg6r7"><br>[yqg6r7](https://wallhaven.cc/w/yqg6r7) |

</details>

---

<a id="rights"></a>

## (︶︹︶) Авторские права

Я эти картинки не рисовал. Все права принадлежат их авторам. Имя файла вида `wallhaven-xxxxxx` ведёт на страницу оригинала: `https://wallhaven.cc/w/xxxxxx`, там можно найти автора и поблагодарить.

Если ты автор одной из работ и хочешь, чтобы её убрали, открой issue, и я сразу удалю.
