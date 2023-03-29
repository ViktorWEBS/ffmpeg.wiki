## Встановлення ffmpeg

1. Заходимо на сайт [nvidia.com](https://www.nvidia.com/Download/index.aspx?lang=en-us), вибираємо свою відеокарту, операційну систему, та **Studio Driver** для монтажа і встановлюємо останній драйвер.
2. Заходимо на сайт [ffmpeg.org](https://ffmpeg.org/download.html#build-windows) та вибираємо установку для своєї операційної системи, завантажуємо останню версію<br><br>

<i>Для Windows 10</i>

***
<details><summary><b>1. Установка</b></summary>
<br>

> 2021 | Win10 x64 | [Windows builds by BtbN](https://github.com/BtbN/FFmpeg-Builds/releases) | ffmpeg-N-100630-gd4902751cb-win64-gpl.zip

1. Розпаковуємо архів **ffmpeg-N-...gpl.zip**
2. Створюємо папку **ffmpeg** у кореневій директорії на диску **С**, тобто _c:\ffmpeg\\_
3. З папки **bin** переносимо файли: **ffmpeg.exe ffplay.exe ffprobe.exe** в створену папку **ffmpeg** на диску **C** _c:\ffmpeg\\_
> можна скопіювати у папку _c:\Windows\System32\\_ але краще окремо на диску **C** зробити папку **ffmpeg**, щоб туди пізніше добавляти усі файли для ffmpeg.

> Якщо ми раніше скопіювали файли **ffmpeg.exe ffplay.exe ffprobe.exe** в папку _c:\Windows\System32\\_ то видаляємо з неї ці три файла.

</details>

***

<details><summary><b>2. Прописуємо шлях у системних змінних</b></summary>
<br>

* _Панель управления > Система > Дополнительные параметры системы > Переменные среды > Системные переменные_
* _Path > Изменить > Создать > C:\ffmpeg\\_ (прописуємо шлях де знаходяться файли ffmpeg)
* Якщо не має **PATHEXT** то створюємо: _Создать > Имя переменной: PATHEXT > Значение переменной: .EXE; .COM; (якщо **PATHEXT** є і в ній є **.EXE** та **.COM* то все так і залишаємо)_
</details>

***
<details><summary><b>3. Перевіряємо чи правильно ffmpeg установлено</b></summary>
<br>

**Win+R** > вводимо **cmd** > **OK**, запуститься командний рядок (cmd), вводимо `ffmpeg -version`. Якщо появилася інформація про версію і про параметри збірки значить фреймворк **ffmpeg** встановився правильно.
</details>

***
<details><summary><b>4. Добавляємо усі файли для ffmpeg</b></summary>
<br>

* файли для **hls**: glfw-3.3.2.bin.WIN64
* файли з папки **Source Code > ffmpeg-snapshot.tar** (на 2021й рік був цей архів)
</details>

***

<details><summary><b>5. Створюємо ярлик **cmd — ярлик.lnk** у папці c:\ffmpeg\ </b></summary>
<br>

> створюємо **cmd — ярлик.lnk** щоб не писати довгий шлях до файла, а лише назву файла - - так дуже зручно
* На файлі **cmd.exe**, який знаходиться у папці _c:\Windows\System32\cmd.exe_ правою кнопкою або **Создать ярлык**, або **Отправить > Рабочий стол (Создать ярлык)** на рабочем столе, щоб не шукати ярлик у папці _System 32_.
* Правою кнопкою клікаємо на **cmd — ярлик.lnk**: _Свойства > Ярлык > Рабочая папка: УДАЛИТЬ ВСЕ > Применить_
* Перемістити ярлик на диск **С** в папку **ffmpeg** (тут ярлик буде зберігатися)
* Коли необхідно користуватися **ffmpeg** - копіюємо **cmd — ярлик.lnk** в папку з відео і у ній запускаємо скопійований **cmd — ярлик.lnk**, та пишемо лише назву файла, а не весь шлях до файла. _НАЗВА ФАЙЛА БЕРЕТЬСЯ У ЛАПКИ І ПИШЕТЬСЯ З РОЗШИРЕННЯМ ФАЙЛА_
</details>

***

<details><summary><b>6. SendTo (Windows) </b></summary>
<br>

Для _(SendTo)_ скопіювати **bat** пресеты в **ffmpeg**
> Зручно в **Total commander** або у провіднику просто клікнути по відео- або аудіо-файлу і правою кнопкою миші вибрати **Send To** та необхідний **bat-пресет**, наприклад _convert to mp4_ (як ми назвали ярлик пресета).
* **[bat пресети](https://github.com/ViktorWEBS/ffmpeg/find/main)** _знаходяться у вкладці **Code**_<br>_[Convert to mp4.bat](https://github.com/ViktorWEBS/ffmpeg/blob/main/Convert%20to%20mp4.bat), [Convert to mp3.bat](https://github.com/ViktorWEBS/ffmpeg/blob/main/Convert%20to%20mp3.bat), [Convert 4k to fhd mp4.bat](https://github.com/ViktorWEBS/ffmpeg/blob/main/Convert%204k%20to%20fhd%20mp4.bat)_
* **preset.bat** скопіювати в папку **ffmpeg**
* створити для кожного .bat пресету ярлик  (правою кнопкою **Создать ярлык**)
* перемістити ярлики .bat файлів в папку **Send To Windows** (%userprofile%/SendTo) _(...\AppData\Roaming\Microsoft\Windows\SendTo)_
* перейменовуємо ярлыки як нам зручно (це ім'я буде при клікі мишкою), але не змінюючи розширення **.lnk**
* заходимо в _свойства ярлыка_ і міняємо іконку на зелену стрілочку, так буде краще видно що це кодування файла, стрілочка знаходиться в кінці (правою кнопкою миші _СВОЙСТВА > Ярлык > Сменить значок... > Выбираем ЗЕЛЁНУЮ СТРЕЛКУ > Ok_) і настройки консоли.
</details>

***
<details><summary><b>7. Total Commander</b></summary>
<br>

* У **Total Commander** через **Ctrl+D** добавляємо папку _c:\ffmpeg\\_ щоб швидко її відкривати.
* Користуємося **Total Commander** щоб скопіювати назву файла для **cmd**, щоб відправити файл на кодування за допомогою **SendTo**
</details>

***








