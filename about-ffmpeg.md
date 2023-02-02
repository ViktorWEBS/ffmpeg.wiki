* **ffmpeg** - це фреймворк для роботи з мультимедіа (відео та аудіо файлами).
* **ffmpeg** - це утиліта з OpenSource бібліотеками.
* **ffmpeg** працює на MAC, Linux, Win.
* **ffmpeg** працює за допомогою **CMD** *(командного рядка)*.

# Можливості ffmpeg
За допомогою **ffmpeg** можна:
* Кодувати медіа файли різних форматів.
* Кодує з максимально хорошою якістю і найменшим бітрейтом, що є дуже добре для fhd та 4k файлів.
* Вирізати відео та аудіо доріжки, добавляти відео та аудіо доріжки, робити відеофайл без звуку (-map 0:v:0 -c copy)
* Добавляти та змінювати метадані
* Добавляти чаптери
* Робити конкатенацію (з'єднання) 4k файлів без кодування за лічені секунди
* Обрізати 4k файли без кодування за лічені секунди
* Писати команди у **.bat** файлі
* Відправляти на кодування файл через *Send To (Отправить)* з файлового менеджера або TotalCommander, що є дуже зручно і не потрібно щоразу писати команду в командному рядку. Один раз створили необхідні команди і все.

# Ньюанси ffmpeg
* **ffmpeg** використовує ядра процесора, тому бажано мати хороший процесор для кодування.
* На 6 ядерному процесорі 3ГГц: 4k - зі швидкістю 0,3 (1год = 3,5 год), fhd - зі швидкістю 1,2 (1год = 50хв)

# Tools
* [ffmpeg](https://ffmpeg.org/ffmpeg.html) is a command line toolbox to manipulate, convert and stream multimedia content.
* [ffplay](https://ffmpeg.org/ffplay.html) is a minimalistic multimedia player.
* [ffprobe](https://ffmpeg.org/ffprobe.html) is a simple analysis tool to inspect multimedia content.
* Additional small tools such as aviocat, ismindex and qt-faststart.
