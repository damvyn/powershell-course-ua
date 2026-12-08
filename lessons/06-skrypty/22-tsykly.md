# Урок 22. Цикли

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 21](21-umovy.md), [навчальні файли](../navchalni-faily.md)

## Що ви вмітимете після уроку

- виконувати однакові дії для кожного елемента списку (`foreach`);
- поєднувати цикл з умовами, щоб для різних елементів робити різне;
- рахувати, скільки разів щось зроблено;
- повторювати дію задану кількість разів.

## Ситуація з життя

У «Завантаженнях» усе впереміш: договори, фото, архіви, інсталятори. Хочеться розкласти файли по папках за типом: документи в «Документи», картинки в «Зображення», архіви в «Архіви». Вручну це десятки перетягувань мишею. Скрипт зробить це сам: візьме **кожен** файл по черзі, подивиться на розширення і перемістить куди треба. Таке «для кожного» називається **циклом**.

## Підготовка

Тренуватимемося не на справжніх «Завантаженнях», а на [навчальних](../navchalni-faily.md): у них 20 файлів різних типів. Якщо ви вже змінювали навчальні файли, [створіть їх заново](../navchalni-faily.md#повернути-все-як-було). Збережемо шлях у змінну:

```powershell
$test = "$HOME\PS-Kurs\Lab\Downloads"
```

Після уроку файли в цій папці буде розкладено по підпапках. Щоб повернути все як було, просто створіть навчальні файли ще раз.

## Пояснення (~15 хв)

### 1. Для кожного: `foreach`

Візьмемо всі файли з навчальних «Завантажень» і для кожного виведемо назву й розширення:

```powershell
$files = Get-ChildItem $test -File
foreach ($file in $files) {
    "$($file.Name) — розширення $($file.Extension)"
}
```

```text
player_setup.exe — розширення .exe
printer_driver.exe — розширення .exe
screenshot_1.png — розширення .png
...
```

Як це працює:

1. `foreach ($file in $files)` означає «для кожного `$file` зі списку `$files`».
2. PowerShell бере перший файл зі списку, кладе його в змінну `$file` і виконує команди у фігурних дужках.
3. Потім бере другий файл, знову кладе в `$file` і знову виконує блок. І так до кінця списку.

Назву змінної `$file` ви вибираєте самі. Зручно називати її в однині від назви списку: `$file in $files`, `$folder in $folders`.

### 2. Цикл з умовою: розкладаємо файли

Куди класти файл кожного типу, задамо хеш-таблицею ([урок 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#3-хеш-таблиця-пари-ключ--значення)): ключ — розширення, значення — назва папки.

```powershell
$targets = @{
    ".pdf"  = "Документи"
    ".docx" = "Документи"
    ".jpg"  = "Зображення"
    ".png"  = "Зображення"
    ".zip"  = "Архіви"
}
```

> [!IMPORTANT]
> Перед переміщенням папку треба створити. Якщо її немає, `Move-Item` не створить її, а **перейменує** файл на назву папки (див. «Типові помилки»). Тому в циклі спершу перевіряємо `Test-Path` і створюємо папку за потреби.

Тепер для кожного файлу знаходимо його папку і переміщуємо. Спершу з `-WhatIf` ([урок 4](../01-znayomstvo/04-parametry-ta-psevdonimy.md#6-безпечна-перевірка--whatif-і--confirm)):

```powershell
foreach ($file in Get-ChildItem $test -File) {
    $folderName = $targets[$file.Extension]
    if ($folderName) {
        $destination = "$test\$folderName"
        if (-not (Test-Path $destination)) {
            New-Item -ItemType Directory -Path $destination | Out-Null
        }
        Move-Item $file.FullName -Destination $destination -WhatIf
    }
}
```

Розберемо блок усередині циклу:

1. `$targets[$file.Extension]` шукає в таблиці назву папки для розширення файлу. Для `.exe` і `.txt` такого ключа немає, і результат — `$null`.
2. `if ($folderName)` пропускає файли, для яких папки немає: `$null` вважається неправдою.
3. Якщо папки ще немає, створюємо її.
4. `Move-Item` переміщує файл. Поки що з `-WhatIf` він лише показує, що зробив би.

```text
What if: Performing the operation "Move File" on target "Item: C:\Users\Andrii\PS-Kurs\Lab\Downloads\screenshot_1.png
Destination: C:\Users\Andrii\PS-Kurs\Lab\Downloads\Зображення\screenshot_1.png".
...
```

Таких рядків буде 13: сім документів, три картинки і три архіви. Інсталятори `.exe`, образ `.iso`, відео, презентація і таблиці залишаться на місці: для їхніх розширень у таблиці немає папки.

> [!NOTE]
> Ключі хеш-таблиці PowerShell порівнює без урахування регістру. Файл `Скрін.PNG` з великими літерами теж потрапив би в «Зображення»: `.PNG` і `.png` — той самий ключ.

Цикл з `-WhatIf` усе одно створив порожні папки `Документи`, `Зображення` і `Архіви`: `New-Item` стоїть до `Move-Item` і виконується по-справжньому. Це не страшно, бо далі файли переміщуватимуться саме туди.

Якщо все правильно, приберіть `-WhatIf` і виконайте цикл ще раз. Перевірте результат: `Get-ChildItem $test -Recurse`.

### 3. Лічильник

Корисно наприкінці сказати, скільки файлів переміщено. Заведемо змінну-лічильник до циклу і збільшуватимемо її на 1 після кожного переміщення:

```powershell
$moved = 0
foreach ($file in Get-ChildItem $test -File) {
    $folderName = $targets[$file.Extension]
    if ($folderName) {
        # ... створення папки і Move-Item, як вище ...
        $moved++
    }
}
"Переміщено файлів: $moved"
```

`$moved++` — коротший запис для `$moved = $moved + 1`.

### 4. `ForEach-Object` у конвеєрі

`ForEach-Object` — це той самий цикл, тільки в конвеєрі: він отримує об’єкти по черзі, як `Where-Object` ([урок 11](../03-obyekty-ta-konveyer/11-filtruyemo-dani.md#1-where-object-і-_)), і поточний об’єкт лежить у `$_`.

```powershell
Get-ChildItem $test -Recurse -File | ForEach-Object { "$($_.Directory.Name)\$($_.Name)" }
```

```text
Downloads\player_setup.exe
Downloads\printer_driver.exe
...
Архіви\Архів_документів_2023.zip
Архіви\Музика.zip
...
```

Сім файлів залишились у самій `Downloads`, решту розкладено по нових папках. У PowerShell 7 порядок рядків може бути іншим: файли з українськими назвами там ідуть інакше.

| | `foreach (...) { }` | `... \| ForEach-Object { }` |
|---|---|---|
| Поточний елемент | у вашій змінній, наприклад `$file` | у `$_` |
| Де зручно | у скриптах, коли в блоці багато рядків | у консолі, для короткої дії в кінці конвеєра |
| Можна продовжити конвеєр `\|` після нього | ні (див. «Типові помилки») | так |

### 5. Повторити кілька разів

Цикл може йти не лише по файлах, а й по числах. Пам’ятаєте `1..12` з [уроку 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#2-список-працює-з-командами-одразу)? Створимо папки для чеків за кожен місяць року:

```powershell
foreach ($month in 1..12) {
    $name = "2026-{0:D2}" -f $month
    New-Item -ItemType Directory -Path "$HOME\PS-Kurs\Чеки\$name" -Force | Out-Null
}
Get-ChildItem "$HOME\PS-Kurs\Чеки"
```

`{0:D2}` у шаблоні `-f` ([урок 15](../04-zminni-ta-typy-danykh/15-ryadky.md#3-дати-й-числа-у-потрібному-вигляді--f)) означає «ціле число щонайменше двома цифрами»: `1` стане `01`. Так папки `2026-01`…`2026-12` правильно сортуються за назвою.

## Типові помилки

### ❌ Папки немає, а `Move-Item` «переміщує»

```powershell
Move-Item "$test\Бюджет.xlsx" -Destination "$test\Таблиці"
Move-Item "$test\Звіт_2025.xlsx" -Destination "$test\Таблиці"
```

```text
Move-Item : Cannot create a file when that file already exists.
```

**Що сталося:** папки `Таблиці` не було. Перша команда **перейменувала** `Бюджет.xlsx` на файл `Таблиці` без розширення. Друга вже не змогла: файл з такою назвою існує.

**Чому:** якщо `-Destination` — шлях, якого не існує, `Move-Item` вважає його новою назвою файлу.

### ✅ Правильно

Спершу поверніть файлу назву, а потім створіть папку і перемістіть:

```powershell
Rename-Item "$test\Таблиці" -NewName "Бюджет.xlsx"
New-Item -ItemType Directory -Path "$test\Таблиці" -Force | Out-Null
Move-Item "$test\Бюджет.xlsx", "$test\Звіт_2025.xlsx" -Destination "$test\Таблиці"
```

У циклі завжди перевіряйте папку через `Test-Path`, як у розділі 2.

---

### ❌ `$_` у `foreach`

```powershell
foreach ($file in Get-ChildItem $test -File) {
    $_.Name
}
```

**Що сталося:** на екрані порожні рядки, жодної помилки.

**Чому:** `$_` існує лише в конвеєрі (`Where-Object`, `ForEach-Object`). У `foreach` поточний елемент лежить у змінній, яку ви назвали самі.

### ✅ Правильно

```powershell
foreach ($file in Get-ChildItem $test -File) {
    $file.Name
}
```

---

### ❌ Конвеєр після `foreach`

```powershell
foreach ($file in Get-ChildItem $test -File) { $file.Name } | Out-File "$HOME\PS-Kurs\names.txt"
```

```text
An empty pipe element is not allowed.
```

**Чому:** `foreach (...) { }` — не команда, а конструкція мови, і передати її результат конвеєром не можна.

### ✅ Правильно

Скористайтеся `ForEach-Object`, який є звичайною командою конвеєра:

```powershell
Get-ChildItem $test -File | ForEach-Object { $_.Name } | Out-File "$HOME\PS-Kurs\names.txt"
```

Або зберіть результат циклу в змінну і передайте її: `$names = foreach (...) { ... }`, потім `$names | Out-File ...`.

## Підсумок

| Що | Як |
|---|---|
| Для кожного елемента | `foreach ($item in $list) { ... }` |
| Для кожного в конвеєрі | `... \| ForEach-Object { ... $_ ... }` |
| Повторити N разів | `foreach ($i in 1..N) { ... }` |
| Збільшити лічильник | `$count++` |
| Число двома цифрами | `"{0:D2}" -f 5` → `05` |
| Значення з таблиці за ключем | `$table[$key]` (без урахування регістру) |

## Перевір себе (~5 хв)

1. Що лежить у змінній `$file` під час третього проходу циклу `foreach ($file in $files)`?
2. Чому в `foreach` не можна користуватися `$_`?
3. Що зробить `Move-Item файл -Destination папка`, якщо папки не існує?
4. Як після циклу дізнатися, скільки разів виконалася дія?
5. Як передати результат циклу далі конвеєром?

<details>
<summary>Відповіді</summary>

1. Третій елемент списку `$files`.
2. `$_` існує лише в конвеєрі. У `foreach` поточний елемент — у вашій змінній.
3. Перейменує файл на назву «папки».
4. Завести лічильник до циклу і збільшувати його `$count++` усередині.
5. Скористатися `ForEach-Object` замість `foreach` або зібрати результат циклу в змінну.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Для кожної з навчальних папок `Documents`, `Pictures` і `Videos` виведіть рядок на кшталт `C:\Users\Andrii\PS-Kurs\Lab\Documents: файлів 10`, порахувавши файли разом з вкладеними папками.

<details>
<summary>Розв’язок</summary>

```powershell
$lab = "$HOME\PS-Kurs\Lab"
$folders = "$lab\Documents", "$lab\Pictures", "$lab\Videos"
foreach ($folder in $folders) {
    $count = (Get-ChildItem $folder -File -Recurse -ErrorAction SilentlyContinue).Count
    "${folder}: файлів $count"
}
```

```text
C:\Users\Andrii\PS-Kurs\Lab\Documents: файлів 10
C:\Users\Andrii\PS-Kurs\Lab\Pictures: файлів 8
C:\Users\Andrii\PS-Kurs\Lab\Videos: файлів 1
```

`${folder}` у фігурних дужках потрібен, бо одразу за назвою змінної стоїть двокрапка, і без дужок PowerShell сприйняв би її як частину назви.

</details>

**Завдання 2.** Доповніть сортувалку: додайте в `$targets` розширення `.exe` (папка «Програми») і `.xlsx` (папка «Документи»), лічильник переміщених файлів і повідомлення наприкінці. Спершу [створіть навчальні файли заново](../navchalni-faily.md#повернути-все-як-було), щоб усі файли знову лежали в `Downloads`, а потім запустіть.

<details>
<summary>Розв’язок</summary>

```powershell
$test = "$HOME\PS-Kurs\Lab\Downloads"
$targets = @{
    ".pdf"  = "Документи"
    ".docx" = "Документи"
    ".xlsx" = "Документи"
    ".jpg"  = "Зображення"
    ".png"  = "Зображення"
    ".zip"  = "Архіви"
    ".exe"  = "Програми"
}
$moved = 0
foreach ($file in Get-ChildItem $test -File) {
    $folderName = $targets[$file.Extension]
    if ($folderName) {
        $destination = "$test\$folderName"
        if (-not (Test-Path $destination)) {
            New-Item -ItemType Directory -Path $destination | Out-Null
        }
        Move-Item $file.FullName -Destination $destination
        $moved++
    }
}
"Переміщено файлів: $moved"
```

```text
Переміщено файлів: 17
```

У `Downloads` залишаться лише образ `.iso`, відео і презентація.

</details>

**Завдання 3** ⭐. Збережіть сортувалку як скрипт `sort-downloads.ps1`. Перевірте його на навчальних «Завантаженнях» (створивши їх заново), а потім, якщо захочете, змініть шлях на справжню папку `$HOME\Downloads`. Хай він спершу покаже, скільки файлів і куди буде переміщено (згрупувавши за назвою папки), і запитає підтвердження. Лише після відповіді «так» переміщує.

<details>
<summary>Підказка</summary>

Перед переміщенням складіть список файлів, які мають свою папку: `Where-Object { $targets[$_.Extension] }`. Для звіту згрупуйте його `Group-Object { $targets[$_.Extension] }`.

</details>

<details>
<summary>Розв’язок</summary>

```powershell
# Розкладає файли з «Завантажень» по папках за типом
$source = "$HOME\PS-Kurs\Lab\Downloads"    # для справжніх: "$HOME\Downloads"
$targets = @{
    ".pdf"  = "Документи"
    ".docx" = "Документи"
    ".jpg"  = "Зображення"
    ".png"  = "Зображення"
    ".zip"  = "Архіви"
    ".exe"  = "Програми"
}

$toMove = Get-ChildItem $source -File | Where-Object { $targets[$_.Extension] }
if ($toMove.Count -eq 0) {
    "Немає файлів для сортування."
} else {
    $toMove | Group-Object { $targets[$_.Extension] } | Select-Object Name, Count
    $answer = Read-Host "Перемістити ці файли? (так/ні)"
    if ($answer -eq "так") {
        foreach ($file in $toMove) {
            $destination = "$source\$($targets[$file.Extension])"
            if (-not (Test-Path $destination)) {
                New-Item -ItemType Directory -Path $destination | Out-Null
            }
            Move-Item $file.FullName -Destination $destination
        }
        "Готово, переміщено: $($toMove.Count)"
    }
}
```

</details>

## Джерела

- [about_Foreach](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_foreach?view=powershell-5.1)
- [ForEach-Object](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/foreach-object?view=powershell-5.1)
- [Move-Item](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/move-item?view=powershell-5.1)
- [about_Hash_Tables](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_hash_tables?view=powershell-5.1)
- [about_Assignment_Operators — `++`](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_assignment_operators?view=powershell-5.1)

---
[← Урок 21](21-umovy.md) · [Зміст курсу](../../README.md) · [Урок 23. Власні функції →](23-vlasni-funktsii.md)
