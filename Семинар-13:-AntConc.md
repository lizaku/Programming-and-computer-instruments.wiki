# AntConc -- корпусный менеджер

* [Страница программы](http://www.laurenceanthony.net/software/antconc/), где её можно скачать и посмотреть инструкции
* [Мануал](http://www.laurenceanthony.net/software/antconc/resources/help_AntConc321_english.pdf) (на английском)
* [Видео-тьюториал от автора](https://www.youtube.com/playlist?list=PLiRIDpYmiC0Ta0-Hdvc1D7hG6dmiS_TZj)
* [Тьюториал для семинара](https://drive.google.com/file/d/0B6-5pzCmb8MOblpzRXI3elFFeFU/view?usp=sharing)

## Материал для работы на семинаре
Анна Каренина: [text](https://drive.google.com/file/d/0B6-5pzCmb8MOVFBjajZJUHhNNmM/view?usp=sharing), [xml](https://drive.google.com/file/d/0B6-5pzCmb8MOTktNVlpjaDdOY2M/view?usp=sharing)

Война и Мир: [text](https://github.com/ElizavetaKuzmenko/Programming-and-computer-instruments/blob/master/Vojna%20i%20mir.%20Tom%201.txt)

Тихий Дон: [text](https://github.com/ElizavetaKuzmenko/Programming-and-computer-instruments/blob/master/tihiyd.txt)

### Задание
* Построить частотный список слов романа.

### Задание для тех, кто все очень быстро успел (дополнительное)
* Построить тот же список, игнорируя теги xml (см. xml-файл)
* Построить список двубуквенных сочетаний (используя [файл](https://drive.google.com/file/d/0B6-5pzCmb8MONVN6ektrNzJZbDg/view?usp=sharing), сначала изучив, как он устроен)
* Разметьте файл Анны Карениной с помощью [Mystem](https://tech.yandex.ru/mystem/) и постройте частотный список а) частей речи б) лемм.

### Домашнее задание
#### 1 часть
Помните задание на запись пятиминутного разговора и его расшифровку, которое было в 1 модуле? Расставьте в ваших вторичных расшифровках (файлы, которые заканчивались на *.2.txt) ударения. Выглядеть это должно так:

`Б@ Э'то когда' совсе'м бы'ли ма'ленькие. А когда' вы уже' учи'лись в шко'ле, я за ва'ми наблюда'ла. (цоканье) Эээ.` 

Все ударения должны соответствовать тому, как их поставил говорящий. Если человек сказал `торты'`, то необходимо поставить такое ударение. Обращайте особое внимание на сочетание нескольких односложных слов:

`то е'сть vs. то' есть, во'т э'то vs. вот э'то`

Загрузите вашу расшифровку в репозиторий, добавив к имени файла '_stressed'. То есть если ваша расшифровка называлась `babushka.2.txt`, файл с ударением должен называться `babushka_stressed.2.txt`

Выпишите слова, в которых наблюдается нестандартное ударение.

#### 2 часть
* Загрузите в AntConc [корпус, составленный из всех ваших расшифровок, собранных вместе](https://github.com/ElizavetaKuzmenko/Programming-and-computer-instruments/blob/master/spoken.txt).
* Составьте частотный словарь словоформ с частотой вхождения >= 5 и список биграммов с частотой вхождения >=2. Отсортируйте их по частотности. Сохраните оба списка (в меню `File --> Save output`).
* Используя в качестве reference corpus [небольшой новостной корпус](https://github.com/ElizavetaKuzmenko/Programming-and-computer-instruments/blob/master/news.txt), выделите в корпусе расшифровок ключевые слова. Прокомментируйте, какие особенности вашего корпуса они отражают (if any).
* Составьте по референсному новостному корпусу частотный словарь словоформ с частотой вхождения >= 5 и список биграммов с частотой вхождения >=2. Сравните их с ранее созданными по разговорному корпусу списками. Прокомментируйте, какие различия между двумя корпусами вы наблюдаете.
* Заполните [гугл-форму](https://goo.gl/forms/fh8fXge6TKoldShl2) (ударения нужны сюда же!)

