<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/night.png">
  <img width="100%" src="./assets/day.png" alt="Limit HUD · Ishak Games. Пиксельная студия стримера с видом на город у воды.">
</picture>

<p align="center">
  <strong>Сколько недельного лимита Codex осталось?</strong><br>
  Limit HUD показывает процент прямо на стриме в OBS Studio. Обновляется раз в минуту.
</p>

<p align="center">
  <a href="https://github.com/Koffelov/limit-hud/releases/latest/download/LimitHUD.exe"><img src="./assets/download.svg" width="248" alt="Скачать LimitHUD.exe для Windows"></a>&ensp;
  <a href="https://donatex.gg/donate/username"><img src="./assets/donate.svg" width="273" alt="Поддержать Ishak Games на DonateX"></a>
</p>

<p align="center">
  <a href="https://github.com/Koffelov/limit-hud/releases/latest">Последний релиз и SHA-256</a> ·
  <a href="./LICENSE.txt">Лицензия</a> ·
  <a href="https://github.com/Koffelov/limit-hud/issues/new">Сообщить о проблеме</a>
</p>

## <img src="./assets/microphone.svg" width="23" alt=""> Как добавить в OBS

<img src="./assets/window.png" align="right" width="326" alt="Окно Limit HUD. Карточку с процентом можно перетащить в OBS.">

Понадобятся Windows с .NET Framework 4.8, OBS Studio с источником «Браузер» и приложение Codex с выполненным входом.

1. Скачай [**LimitHUD.exe**](https://github.com/Koffelov/limit-hud/releases/latest/download/LimitHUD.exe) и запусти его. Дождись процента.
2. Перетащи карточку с процентом в окно предпросмотра OBS. Нажми **«Да»**. Если сцена уже в эфире, зрители сразу увидят виджет.
3. Передвинь виджет куда удобно. Нажми **«Свернуть в трей»** или крестик. Окно скроется, обновления продолжатся.

Перезапускать OBS и устанавливать Python не нужно. Перед следующим эфиром запусти программу снова, если она закрыта. Источник останется в сцене.

<br clear="right">

## <img src="./assets/screen.svg" width="25" alt=""> Что видят зрители

<p align="center">
  <img src="./assets/overlay.png" width="300" alt="Пример прозрачного виджета с логотипом ChatGPT и остатком 68%">
</p>

Число и белая дуга показывают **остаток за неделю**. В примере израсходовано 32%, осталось 68%. Пятичасовой лимит в расчёт не входит. Если данные недоступны, загруженный виджет скрывается до восстановления связи.

Limit HUD запрашивает лимит у локального приложения Codex. Страница виджета получает только процент через адрес `127.0.0.1`. Вводить пароль или API-ключ в виджет не нужно. Если транслируешь весь экран, зрители могут увидеть и окно настройки.

<details>
<summary><b>Что делать, если карточка не перетаскивается?</b></summary>

Так бывает, когда OBS запущен от имени администратора. В Limit HUD нажми «Скопировать ссылку». В OBS открой «Источники» → «+» → «Браузер» и вставь ссылку. Укажи ширину **240** и высоту **80**. Фон уже прозрачный.

[Как работает перетаскивание в OBS](https://obsproject.com/tools/browser-drag-and-drop)

</details>

<details>
<summary><b>Где найти программу после закрытия окна?</b></summary>

Нажми значок Limit HUD у часов Windows. Если его не видно, раскрой скрытые значки. Левый клик возвращает окно, правый открывает меню. Команда «Выход» полностью останавливает программу.

</details>

<details>
<summary><b>Что делать, если процент пропал?</b></summary>

Проверь интернет и вход в Codex. В меню значка выбери «Обновить лимит». Если у аккаунта нет отдельного недельного лимита, виджет останется скрытым. Если OBS запустился раньше Limit HUD и показал ошибку загрузки, обнови страницу в свойствах источника «Браузер».

</details>

---

**© 2026 Koffelov · [Ограниченная лицензия](./LICENSE.txt)**  
Можно бесплатно использовать виджет в том числе на монетизируемых стримах и лично передавать друзьям неизменённый EXE. Для перепродажи, публичного размещения копий и включения в сборки нужно письменное разрешение. Исходники приложения здесь не публикуются. Для запуска скачивай EXE из релиза.

Limit HUD — независимый проект. Он не связан с OpenAI или OBS Project и не одобрен ими. Логотип ChatGPT и названия ChatGPT и Codex принадлежат OpenAI.

<p align="center"><sub>Сделано для стримеров и их чатов · <a href="https://github.com/Koffelov">Ishak Games</a></sub></p>
