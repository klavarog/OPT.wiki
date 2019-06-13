Вопросы к автору:

### 1. `-t`
For the files with -t in their name, only digrams and trigrams are accounted for that are in the interior of words and that do not contain hyphenation points.

`opt deutsch.txt deutsch-t.txt deutsch-t.txt gemischt.txt`

uses the frequency files for German that are shipping with the optimiser to create new frequency files in which digrams and trigrams at word boundaries or containing hyphenation points are only accounted with one third of their weight.

### 2. Что набирать: Блоки символов и частота употребления.

Чтобы использовать компьютер для разработки хорошей раскладки, необходимо указать, что именно планируется печатать. Раскладка генериуется на основе вашего текста, который вы  самостоятельно предоставите программе как исходные данные.
To this end, a corpusis used, that is, a collection of texts that are representative of those one wishes to type.

Программа разбивает входной текст на блоки: буквенные частоты, частоты диграмм (последовательность из двух букв) и триграмм (последовательность из трех букв). Эти частоты хранятся в файлах с одинаковыми именами и имеют расширения 1, 2 и 3 соответственно. Диграммы и триграммы частично совпадают. Например, слово «bike» содержит диграммы «bi», «ik» и «ke», а также триграммы «bik» и «ike». 

В архиве программы в качестве примера содержатся сгенерированные файлы с частотной выборкой немецкого и английского текста. For the files with -t in their name, only digrams and trigrams are accounted for that are in the interior of words and that do not contain hyphenation points.

### 2.1 Создание файлов с частотной выборкой на основе ваших данных.

Чтобы использовать собственную коллекцию текстов, выполните следующие действия:
1. Сохраните весь ваш текст в одном файле с кодировкой UTF-8 и расширением txt, например: meinkorpus.txt.
2. Убедитесь, что файл имеет кодировку UTF-8.
3.  Используйте команду opt для генерации частотных файлов: Например: 

`opt meinkorpus.txt`

создает файлы с частотной выборкой meinkorpus.txt.1 (одиночные буквы и символы), meinkorpus.txt.2 (биграммы) и meinkorpus.txt.3 (триграммы) на основе текста из файла meinkorpus.txt, а также частотный список всех используемых слов meinkorpus.txt.wl. Данные файлы создаются в той же директории, что и исходный файл meinkorpus.txt.

Если вы вызываете оператор opt с двумя аргументами, программа предполагает, что первый аргумент обозначает файл, содержащий [шаблоны переноса TEX в кодировке UTF-8 (* .pat.txt)](https://www.tug.org/tex-hyphen/), а второй аргумент - файл с коллекцией текста. В этом случае программа создает файлы с частотной выборкой, в которых подсчитаны диграммы и триграммы без учета переносов. Например: 

`opt hyph-de-1996.pat.txt meinkorpus.txt`

opt также может составлять выборку из нескольких текстовых файлов. Для этого вызовите более двух аргументов. Например: 

`opt deutsch.txt deutsch-t.txt deutsch-t.txt gemischt.txt`

uses the frequency files for German that are shipping with the optimiser to create new frequency files in which digrams and trigrams at word boundaries or containing hyphenation points are only accounted with one third of their weight. Another possibility for combining and weightingfrequency files is option-G, as described below.

### 2.2 Использование файлов с частотной выборкой. 

Программе можно задать дополнительные опции обработки текста. Используйте префикс `-2` чтобы программы сгенерировала раскладку с учетом только частотности употребления оддельных символов и диграмм. Используйте префикс `-3` чтобы дополнительно учитывались частоты триграмм. Например:

`opt -2 deutsch.txt` составит раскладку с использованием частотных выборок на основе файла `deutsch.txt` без учета триграмм. 

In case the frequency file for the letter frequencies (in the example above,deutsch.txt.1)does not exist, the optimiser tries to open a file with the name of the given argument (that is,deutsch.txt). If it succeeds, this file is treated as a corpus. This allows it to skip the intermediatestep of using frequency files, however, reading the corpus takes more time.You can specify-2or-3multiple times. By default, all frequency files specified that way have the same weight, irrespective of the size of the corpus used to create them. Using option-G(default1), you can change the weight for frequency files specified subsequently, see Equation(1)

В случае, если файла с частотной выборкой для отдельных символов (в примере выше, deutsch.txt.1) не существует, программа пытается открыть файл с именем заданного аргумента (то есть deutsch.txt). Если это удается, этот файл рассматривается как корпус. Это позволяет пропустить промежуточный этап использования частотных файлов, однако чтение корпуса занимает больше времени. При запуске программы Вы можете указать префиксы `-2` или `-3` несколько раз. По умолчанию все файлы частотной выборки имеют одинаковый вес независимо от размера корпуса, использованного для их создания. Используя опцию -G (по умолчанию значение 1), вы можете изменить вес частотных файлов. Например: 

`opt -2 deutsch.txt -G 3 -2 englisch.txt`

при вводе этой команды удельный вес частотной выборки из english.txt в три раза превысит таковую из deutch.txt при составлении раскладки. Задание различных или даже разноязычных частотных файлов отдельно с помощью применения специальных префиксов требует несколько больших вычислительных усилий, чем использование одного суммированного корпуса. С другой стороны, преимущество этого подхода заключается в том, что оптимальная компоновка, определенная таким образом (при условии, что она вообще найдена), является оптимальной по Парето по отношению к отдельным корпусам. То есть дальше невозможно улучшить макет для любого из корпусов, не ухудшая его для другого. Использование для анализа одного суммированного корпуса не даст данного преимущества.














