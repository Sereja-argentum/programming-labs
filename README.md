# Лабораторная работа № 9. Git

**Среда:** Linux Mint 22.3, git 2.43.0, терминал XFCE.
**Рабочая папка:** `lab9_git` (репозиторий), отчёт — этот `README.md`.
**Удалённый репозиторий:** https://github.com/sergey281219-lang/lab9_git

В работе выполнены все пункты задания: базовая работа с индексом и коммитами,
ветки, `git diff` / `git diff --staged`, fast-forward merge и два merge-конфликта
(текстовый файл и код MergeSort на Python).

---

## Начальная настройка

Репозиторий инициализирован в папке `lab9_git`, настроены имя и почта автора
коммитов, сразу созданы `README.md` (этот отчёт) и `.gitignore`.

```bash
git init -b master
git config user.name "Sergey"
git config user.email "sergey@localhost"
```

![Инициализация репозитория](img/00-init.png)

![Настройка git config](img/00-config.png)

![Первый коммит с README.md](img/00-readme.png)

Удалённый репозиторий на GitHub подключён как `origin`, работа ведётся в ветке
`master`.

---

## Оценка 3. Базовые команды

### 1. `git status` — текущая ветка

Находимся на ветке `master`, изменений нет.

![git status](img/03-01.png)

### 2. `git log`

В журнале пока один коммит — добавление `README.md`.

![git log](img/03-02.png)

### 3. Файл `sort.c` с функцией сортировки

Создана функция сортировки вставками (только функция, без `main`).

![Содержимое sort.c](img/03-03.png)

### 4. `git status` — новый файл

Git видит `sort.c` как неотслеживаемый файл (untracked): он есть в рабочем
каталоге, но о нём ещё не знает индекс.

![git status: untracked sort.c](img/03-04.png)

### 5. `git add sort.c`

### 6. `git status` после добавления

Файл попал в индекс и отображается в блоке «Changes to be committed» как
`new file`.

![git status: sort.c в индексе](img/03-06.png)

### 7. Коммит

```bash
git commit -m "Add sort.c with insertion sort"
```

### 8. `git status` после коммита

Рабочий каталог чистый — все изменения зафиксированы.

![git status: чисто](img/03-08.png)

### 9–10. Комментарий в файле

В `sort.c` добавлен комментарий. `git status` показывает `modified: sort.c` в
блоке «Changes not staged for commit»: файл изменён, но изменение ещё не в
индексе.

![git status: modification](img/03-10.png)

### 11–12. Добавление изменения в индекс

После `git add` то же изменение переместилось в «Changes to be committed».

![git status: изменение в индексе](img/03-12.png)

### 13. Ещё одно изменение

Добавлен второй комментарий — теперь в рабочем каталоге есть изменение,
которого нет в индексе. `git diff` показывает только этот, ещё не
проиндексированный, кусок.

![git diff: второе изменение не в индексе](img/03-13.png)

### 14. Коммит

```bash
git commit -m "Document sort.c"
```

Коммитится **только то, что лежит в индексе**, то есть первый комментарий.
Второй остаётся в рабочем каталоге.

### 15. `git status` и `git log`

`status` снова показывает `modified: sort.c` — второй комментарий не закоммичен.
В журнале появился новый коммит.

![git status и git log после частичного коммита](img/03-15.png)

### 16. Добавить и закоммитить остаток

```bash
git add sort.c
git commit -m "Add second comment to sort.c"
```

![Финальный status](img/03-16.png)

### 17. Push

Изменения отправлены в удалённый репозиторий.

![git push](img/zz-push.png)

---

## Ветки

### 1–2. Создание ветки

```bash
git branch mybranch
git branch
```

![Список веток](img/br-02.png)

### 3. Переключение

```bash
git switch mybranch
```

### 4. `git status` при переключении

Содержимое рабочего каталога от переключения не меняется, поэтому `status`
выглядит одинаково — отличается только имя ветки в первой строке.

![git status на ветке mybranch](img/br-04.png)

### 5. Проверка ветки

Мы находимся на `mybranch` — это видно и в `status`, и в приглашении.

### 6–7. Файл `file1.txt` и коммит

```bash
echo "Sergey" > file1.txt
git add file1.txt
git commit -m "Add file1.txt with my name"
```

### 8. `git log --oneline --graph`

Ветка `mybranch` указывает на новый коммит.

![git log на mybranch](img/br-08.png)

### 9–10. Возврат на master

На `master` коммита с `file1.txt` нет — ветка осталась на прежнем коммите.

![git log на master](img/br-10.png)

### 11–12. Файл на master и `--all`

Создан `file2.txt` и закоммичен в `master`. С флагом `--all` видно, что ветки
разошлись: у `master` и `mybranch` разные коммиты.

![git log --all: ветки разошлись](img/br-12.png)

### 13–14. Возврат на mybranch

Файла `file2.txt` здесь нет: он был создан в `master` уже после разделения
веток, поэтому в `mybranch` его история не попала.

![ls на mybranch: file2.txt отсутствует](img/br-14.png)

### 15. `git diff mybranch master`

Показывает разницу между ветками: в `master` есть `file2.txt` и нет
`file1.txt`, в `mybranch` — наоборот.

![git diff mybranch master](img/br-15.png)

### 16. Отчёт со скриншотами в ветке mybranch

Скриншоты и этот отчёт добавлены в `mybranch` и закоммичены.

![Коммит отчёта в mybranch](img/br-16.png)

### 17. Две ветки на GitHub

После push в удалённом репозитории видны и `master`, и `mybranch`.

---

## Оценка 4. Индекс, `diff` и `restore`

### 1–2. Функция `main()` в `sort.c`

В файл добавлена `main()`, которая объявляет массив `{4, 2, 0}`, вызывает
`insertion_sort()` и печатает результат.

### 3. `git diff`

Показывает изменения **рабочего каталога относительно индекса**: добавленные
строки с `main()` (зелёные `+`).

![git diff: добавлена main()](img/04-03.png)

### 4. `git diff --staged`

Пусто: в индексе пока старая версия файла, отличий нет.

![git diff --staged пуст](img/04-04.png)

### 5. `git add sort.c`

### 6. `git diff`

Пусто: все изменения из рабочего каталога уже перенесены в индекс, сравнивать
нечего.

![git diff пуст после add](img/04-06.png)

### 7. `git diff --staged`

Теперь здесь полный дифф: индекс отличается от последнего коммита.

![git diff --staged после add](img/04-07.png)

### 8. Удаление числа из массива

`{4, 2, 0}` → `{4, 0}` прямо в рабочем каталоге, без `add`.

### 9. `git diff`

Видно только удаление `2` — это разница между рабочим каталогом и индексом
(в индексе ещё лежит версия с `2`).

![git diff: удаление числа](img/04-09.png)

### 10. `git diff --staged`

А здесь по-прежнему версия **с** `2`: индекс не менялся с момента `add`.

![git diff --staged: в индексе старая версия](img/04-10.png)

### 11. Что происходит

В git два независимых состояния: **индекс** (staging area) и **рабочий
каталог**. `git diff` сравнивает рабочую копию с индексом, а
`git diff --staged` — индекс с последним коммитом. Поэтому одно и то же
изменение может «висеть» в двух местах: старая версия — в индексе, новая — в
рабочем каталоге. Отсюда и две записи про один файл в `status`.

### 12. `git status`

`sort.c` присутствует дважды: в «Changes to be committed» (версия из индекса)
и в «Changes not staged for commit» (удаление `2` в рабочем каталоге).

![git status: sort.c дважды](img/04-12.png)

### 13. `git restore --staged sort.c`

Индексация отменена: индекс возвращается к последнему коммиту, изменения в
рабочем каталоге сохраняются.

### 14. `git status`

Осталась одна запись — «modified: sort.c» без staged-части.

![git status после restore --staged](img/04-14.png)

### 15–16. Коммит и журнал

```bash
git add sort.c
git commit -m "Add main() to sort.c"
```

![git log после коммита](img/04-16.png)

### 17–18. `printf("hello git\n")` и содержимое файла

![sort.c с printf](img/04-18.png)

### 19. `git status`

Изменение не закоммичено — файл снова `modified`.

![git status перед restore](img/04-19.png)

### 20. `git restore sort.c`

Команда без `--staged` откатывает **рабочий каталог** к версии из индекса:
незакоммиченные правки (включая `printf`) удаляются. Это необратимая операция.

### 21. Содержимое после restore

`printf("hello git\n");` исчез — файл вернулся к последнему коммиту.

![sort.c после restore](img/04-21.png)

### 22. `git status`

Снова чисто.

![git status: чисто](img/04-22.png)

### 23. Push ветки

Ветка `mybranch` отправлена на GitHub.

---

## Ветки и fast-forward merge

### 1–2. `greeting.txt`

Файл создан и закоммичен («Add file greeting.txt»), затем в него добавлено
слово `hello` и сделан второй коммит («Add content to greeting.txt»).

### 3–5. Ветка `feature/uppercase`

Ветка создана от `master`, переключились на неё. `git status` чистый — история
общая, отличий в файлах нет.

![git status на feature/uppercase](img/ff-05.png)

### 6–8. Правка и список веток

`greeting.txt` заменён на `HELLO`, изменение закоммичено. В списке веток
`feature/uppercase` помечена звёздочкой.

![git branch](img/ff-08.png)

### 9. `git log --oneline --graph --all`

Видно, что `feature/uppercase` ушла вперёд на один коммит относительно
`master`.

![git log с веткой feature/uppercase](img/ff-09.png)

### 10–11. Возврат на master

`greeting.txt` здесь по-прежнему содержит `hello`, а не `HELLO`.

![cat greeting.txt на master](img/ff-11.png)

### 12. Сравнение веток

```bash
git diff master feature/uppercase
```

![git diff между ветками](img/ff-12.png)

### 13–14. `git merge feature/uppercase`

Слияние прошло как **fast-forward**: `master` не имел собственных новых
коммитов, поэтому указатель просто переехал на коммит `feature/uppercase`.
Отдельного merge-коммита не появилось, а `greeting.txt` теперь содержит
`HELLO`.

![cat greeting.txt после merge](img/ff-14.png)

### 15. Удаление ветки

```bash
git branch -d feature/uppercase
```

### 16–17. Слияние `mybranch` в `master`

Здесь истории разошлись, поэтому создан настоящий merge-коммит. На графе
видно слияние двух линий.

![git log --graph после слияния mybranch](img/ff-17.png)

### 18–19. Push и отчёт

`master` и документ с результатами отправлены на GitHub.

---

## Оценка 5. Merge-конфликты

### Конфликт в `file.txt`

1. Создана ветка `branch1`, переключились на неё.
2. В `file.txt` записана строка `This is a relevant fact` — коммит.
3. Переключились на `master` и записали `This is an indispensable truth!` —
   тоже коммит.
4. `git log --oneline --graph --all`: ветки разошлись, обе меняли один и тот
   же файл.

![git log перед конфликтом](img/05-06.png)

5. `git merge branch1` — автоматическое слияние невозможно, git сообщает
   `CONFLICT (content): Merge conflict in file.txt`.

![git merge: конфликт](img/05-07.png)

6. `git status` показывает `both modified: file.txt` и подсказывает, что
   конфликт нужно разрешить вручную, а затем сделать `git add` и `git commit`.

![git status при конфликте](img/05-08.png)

7. Конфликт разрешён: в файле оставлены обе строки (факт и истина), маркеры
   `<<<<<<<`, `=======`, `>>>>>>>` удалены.

![Разрешённый file.txt](img/05-09.png)

8. После `git add` и `git commit` слияние зафиксировано. На графе видно
   merge-коммит с двумя родителями.

![git log после разрешения конфликта](img/05-10.png)

9. Изменения отправлены на GitHub.

### Конфликт в `mergesort.py`

1. В `master` создан `mergesort.py` с содержимым `base.py` (заглушка
   `merge_sort`) — коммит.
2. Создана ветка `Mergesort-Impl`, в ней файл заменён на код `righty.py`
   (разбиение `right = m[middle:]`, `left = m[:middle]`) — коммит.
3. Возврат в `master`, файл заменён на код `lefty.py` (порядок `left`/`right`
   другой, переменная `last` вместо `fourth`) — коммит.

![git log: две реализации mergesort](img/05b-08.png)

![git branch](img/05b-09.png)

4. `git merge Mergesort-Impl` — конфликт: обе ветки переписали один и тот же
   файл целиком.

![git merge Mergesort-Impl: конфликт](img/05b-10.png)

5. `git status` — `both modified: mergesort.py`, файл в состоянии unmerged.

![git status: unmerged mergesort.py](img/05b-11.png)

6. Конфликт разрешён в пользу рабочей реализации из `master` (вариант
   `lefty.py`): обе функции `merge_sort2` и `merge_sort4` сохранены, маркеры
   конфликта удалены. Результат проверен запуском:

```bash
python3 -c "from mergesort import merge_sort2, merge_sort4; print(merge_sort2([5,3,9,1,7]), merge_sort4([5,3,9,1,7]))"
# [1, 3, 5, 7, 9] [1, 3, 5, 7, 9]
```

![Разрешённый mergesort.py и проверка](img/05b-12.png)

7. Слияние закоммичено и отправлено на GitHub.

---

## Итог

![Итоговое состояние: ветки и чистый status](img/zz-final.png)

В результате:

- освоены `status`, `add`, `commit`, `log`, `diff`, `diff --staged`,
  `restore`, `restore --staged`;
- созданы и слиты ветки `mybranch`, `feature/uppercase`, `branch1`,
  `Mergesort-Impl`, в том числе fast-forward и обычное слияние;
- разрешены два конфликта: в текстовом файле и в коде MergeSort;
- репозиторий и все ветки отправлены на GitHub.

**Вывод:** git хранит три состояния (коммит → индекс → рабочий каталог), и
почти всё поведение `status`/`diff`/`restore` объясняется тем, какие два из
них сравниваются. Ветка — это просто указатель на коммит, поэтому
переключение не трогает файлы, а слияние сводится к поиску общего предка и
объединению изменений; если обе ветки правили одно место — нужно ручное
разрешение конфликта.

---

## Как проверить

```bash
gcc -Wall -o /tmp/sort sort.c && /tmp/sort
python3 -c "from mergesort import merge_sort2, merge_sort4; print(merge_sort2([3, 1, 2]), merge_sort4([3, 1, 2]))"
```
