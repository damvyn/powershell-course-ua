# Урок 21. Умови

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 20](20-pershyi-skrypt.md)

## Що ви вмітимете після уроку

- виконувати команди лише тоді, коли умова правдива (`if`);
- вибирати між кількома варіантами (`elseif`, `else`);
- запитувати в користувача відповідь і реагувати на неї (`Read-Host`);
- будувати просте меню з `switch`.

## Ситуація з життя

Скрипт з [уроку 20](20-pershyi-skrypt.md#2-пишемо-скрипт-у-блокноті) щоразу показує однаковий звіт, навіть коли прибирати нічого. А хотілося б, щоб він сам вирішував: якщо на диску C вільного місця вдосталь, просто сказати «усе гаразд», якщо мало — попередити, а якщо зовсім мало — наполегливо порадити прибрати «Завантаження». Для цього скрипту потрібні **умови**.

## Пояснення (~15 хв)

### 1. Якщо… то: `if`

Спершу дізнаємося, скільки вільного місця на диску C. `Get-PSDrive` з [уроку 8](../02-faily-ta-papky/08-dysky-powershell.md#1-які-диски-бачить-powershell-get-psdrive) повертає об’єкт диска, а його властивість `Free` — вільне місце в байтах:

```powershell
$freeGB = [math]::Round((Get-PSDrive C).Free / 1GB, 1)
$freeGB
```

```text
18,7
```

Тепер умова: якщо вільно менше 20 ГБ, показати попередження.

```powershell
if ($freeGB -lt 20) {
    "Мало місця: $freeGB ГБ. Час прибрати «Завантаження»."
}
```

Як це читати:

- у круглих дужках після `if` — **умова**. Це таке саме порівняння, як у `Where-Object` ([урок 11](../03-obyekty-ta-konveyer/11-filtruyemo-dani.md#2-оператори-порівняння)), і воно дає `True` або `False` ([урок 14](../04-zminni-ta-typy-danykh/14-chysla-daty-tak-ni.md#4-так-чи-ні-true-і-false));
- у фігурних дужках — команди, які виконаються, **лише якщо** умова `True`. Якщо `False`, PowerShell пропустить увесь блок.

### 2. Інакше: `else` і `elseif`

Що робити, якщо місця достатньо? Для цього є `else` («інакше»):

```powershell
if ($freeGB -lt 20) {
    "Мало місця: $freeGB ГБ. Час прибрати «Завантаження»."
} else {
    "Усе гаразд, вільно $freeGB ГБ."
}
```

Виконається **рівно один** з двох блоків.

А тепер три рівні: менше 10 ГБ — терміново, від 10 до 20 — попередження, більше — усе гаразд. Проміжні перевірки пишуть через `elseif` («інакше, якщо»):

```powershell
if ($freeGB -lt 10) {
    Write-Host "Терміново! Вільно лише $freeGB ГБ." -ForegroundColor Red
} elseif ($freeGB -lt 20) {
    Write-Host "Мало місця: $freeGB ГБ." -ForegroundColor Yellow
} else {
    Write-Host "Усе гаразд, вільно $freeGB ГБ." -ForegroundColor Green
}
```

PowerShell перевіряє умови **зверху вниз** і виконує блок **першої** правдивої, решту пропускає. Тому найсуворішу умову (`-lt 10`) пишуть першою (див. «Типові помилки»).

`Write-Host` виводить текст лише на екран і вміє фарбувати його: `-ForegroundColor` задає колір (`Red`, `Yellow`, `Green`, `Cyan` тощо). Для повідомлень людині в скрипті це зручно.

> [!TIP]
> Як і в `Where-Object`, кілька умов з’єднують через `-and` і `-or`, беручи кожну в дужки: `if (($freeGB -lt 20) -and ($bigFiles.Count -gt 0)) { ... }`.

### 3. Перевіряємо, чи щось знайшлося

У скрипті з [уроку 20](20-pershyi-skrypt.md#2-пишемо-скрипт-у-блокноті) немає сенсу показувати порожню таблицю, якщо великих старих файлів немає. Перевіримо кількість:

```powershell
if ($bigFiles.Count -eq 0) {
    "Великих старих файлів немає, прибирати нічого."
} else {
    "Знайдено файлів: $($bigFiles.Count)"
    $bigFiles | Sort-Object Length -Descending | Select-Object Name, LastWriteTime
}
```

Будь-яка команда, що повертає `True` чи `False`, теж годиться як умова. Наприклад, `Test-Path` ([урок 5](../02-faily-ta-papky/05-perekhodymo-papkamy.md#4-чи-існує-файл-test-path)):

```powershell
if (Test-Path "$HOME\Downloads") {
    "Папка «Завантаження» є."
}
```

`-not` перевертає відповідь: `if (-not (Test-Path $path)) { ... }` — «якщо такого шляху **немає**».

### 4. Запитуємо користувача: `Read-Host`

Хай скрипт запитає, чи показувати список файлів. `Read-Host` ([урок 20](20-pershyi-skrypt.md#5-інші-способи-запуску-й-редагування)) повертає те, що ввів користувач, як текст:

```powershell
$answer = Read-Host "Показати список файлів? (так/ні)"
if ($answer -eq "так") {
    $bigFiles | Select-Object Name, LastWriteTime
}
```

`-eq` не розрізняє великі й малі літери, тож відповідь `Так` теж підійде.

> [!IMPORTANT]
> `Read-Host` завжди повертає **текст**. Якщо просите ввести число, перетворіть його: `$days = [int](Read-Host "За скільки днів?")`. Інакше порівняння може працювати як для тексту, як сортування в [уроці 17](../05-robota-z-danymy/17-csv-ta-excel.md#-сортування-ламає-числа).

### 5. Меню: `switch`

Коли варіантів багато, ланцюжок `elseif` стає довгим. `switch` порівнює одне значення з кількома варіантами:

```powershell
"1 — показати вільне місце"
"2 — показати великі старі файли"
"3 — вийти"
$choice = Read-Host "Ваш вибір"

switch ($choice) {
    "1"     { "Вільно $freeGB ГБ." }
    "2"     { $bigFiles | Select-Object Name, LastWriteTime }
    "3"     { "До побачення!" }
    default { "Немає такого пункту: $choice" }
}
```

`default` спрацьовує, якщо не підійшов жоден варіант.

## Типові помилки

### ❌ Знак `<` замість `-lt`

```powershell
if ($freeGB < 20) { "Мало місця" }
```

```text
The '<' operator is reserved for future use.
```

**Чому:** у PowerShell `<` і `>` не порівнюють. `>` записує у файл ([урок 7](../02-faily-ta-papky/07-tekstovi-faily.md#4-зберігаємо-результат-команди-у-файл--і-)), а `<` зарезервований.

### ✅ Правильно

```powershell
if ($freeGB -lt 20) { "Мало місця" }
```

---

### ❌ Знак `=` замість `-eq`

```powershell
$answer = Read-Host "Показати список? (так/ні)"
if ($answer = "так") { "Показую список" }
```

**Що сталося:** список показується завжди, навіть якщо відповісти «ні».

**Чому:** `=` не порівнює, а **присвоює**: записує в `$answer` текст `"так"`. Непорожній текст PowerShell вважає правдою, тож умова виконується завжди.

### ✅ Правильно

```powershell
if ($answer -eq "так") { "Показую список" }
```

---

### ❌ `else` з нового рядка в консолі

Ви вводите умову просто в консолі, натискаєте **Enter** після `}` і на наступному рядку пишете `else`:

```text
else : The term 'else' is not recognized as the name of a cmdlet, function, script file, or operable program.
```

**Чому:** у консолі **Enter** після `}` завершує команду, і PowerShell одразу виконує `if`. Наступний рядок `else { ... }` — уже окрема команда, а такої команди немає.

### ✅ Правильно

Пишіть `else` і `elseif` на тому самому рядку, що й `}` попереднього блоку: `} else {`. Так умова працюватиме і в консолі, і в скрипті.

---

### ❌ Неправильний порядок перевірок

```powershell
if ($freeGB -lt 20) {
    "Мало місця"
} elseif ($freeGB -lt 10) {
    "Терміново!"
}
```

**Що сталося:** навіть коли вільно 5 ГБ, скрипт пише лише «Мало місця».

**Чому:** 5 менше за 20, тож перша умова правдива, і PowerShell далі не перевіряє. До `-lt 10` черга ніколи не доходить.

### ✅ Правильно

Ставте найсуворішу умову першою:

```powershell
if ($freeGB -lt 10) {
    "Терміново!"
} elseif ($freeGB -lt 20) {
    "Мало місця"
}
```

## Підсумок

| Що | Як |
|---|---|
| Якщо | `if (умова) { ... }` |
| Якщо… інакше | `if (умова) { ... } else { ... }` |
| Кілька варіантів | `if (...) { ... } elseif (...) { ... } else { ... }` |
| Якщо **не** | `if (-not (умова)) { ... }` |
| Запитати користувача | `$answer = Read-Host "Питання"` |
| Число від користувача | `[int](Read-Host "Питання")` |
| Кольоровий текст | `Write-Host "текст" -ForegroundColor Red` |
| Меню | `switch ($x) { "1" { ... } default { ... } }` |

## Перевір себе (~5 хв)

1. Скільки блоків виконається в ланцюжку `if` / `elseif` / `else`, якщо правдиві дві умови?
2. Чому `if ($answer = "так")` виконується завжди?
3. Чому в консолі `else` треба писати на одному рядку з `}`?
4. Що повертає `Read-Host`, навіть якщо користувач ввів число?
5. Коли спрацьовує `default` у `switch`?

<details>
<summary>Відповіді</summary>

1. Один — для першої правдивої умови.
2. `=` присвоює значення, а не порівнює. Непорожній текст вважається правдою.
3. Після **Enter** на `}` консоль одразу виконує `if`, і `else` стає окремою командою, якої не існує.
4. Текст.
5. Коли значення не підійшло до жодного варіанта.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Напишіть умову, яка перевіряє, чи є у вас папка `$HOME\PS-Kurs\Scripts`, і виводить «Є» або «Немає».

<details>
<summary>Розв’язок</summary>

```powershell
if (Test-Path "$HOME\PS-Kurs\Scripts") {
    "Є"
} else {
    "Немає"
}
```

</details>

**Завдання 2.** Створіть скрипт `old-files.ps1`, який запитує, за скільки днів шукати, і показує файли з навчальних «Завантажень», не змінювані довше за цей час. Якщо таких немає, хай виведе «Таких файлів немає».

<details>
<summary>Розв’язок</summary>

```powershell
# Старі файли в «Завантаженнях»
$days = [int](Read-Host "Старші за скільки днів?")
$cutoff = (Get-Date).AddDays(-$days)
$oldFiles = Get-ChildItem "$HOME\PS-Kurs\Lab\Downloads" -File | Where-Object { $_.LastWriteTime -lt $cutoff }

if ($oldFiles.Count -eq 0) {
    "Таких файлів немає"
} else {
    "Знайдено: $($oldFiles.Count)"
    $oldFiles | Sort-Object LastWriteTime | Select-Object Name, LastWriteTime
}
```

Перевірте обидві гілки. На відповідь `365` скрипт має знайти 6 файлів, найстаріший — `Архів_документів_2023.zip`. На відповідь `1000` — «Таких файлів немає»: найстаршому навчальному файлу в «Завантаженнях» 700 днів.

</details>

**Завдання 3** ⭐. Доповніть `downloads-report.ps1` з [уроку 20](20-pershyi-skrypt.md#2-пишемо-скрипт-у-блокноті): спершу кольорове повідомлення про вільне місце на диску C (три рівні, як у поясненні), потім, якщо великі старі файли є, запитання, чи зберегти їх список у файл `report.txt` у папці `Scripts`.

<details>
<summary>Розв’язок</summary>

```powershell
# Звіт про місце на диску і великі старі файли в «Завантаженнях»
$downloads = "$HOME\PS-Kurs\Lab\Downloads"
$minSize   = 20MB
$cutoff    = (Get-Date).AddMonths(-6)

# Вільне місце
$freeGB = [math]::Round((Get-PSDrive C).Free / 1GB, 1)
if ($freeGB -lt 10) {
    Write-Host "Терміново! Вільно лише $freeGB ГБ." -ForegroundColor Red
} elseif ($freeGB -lt 20) {
    Write-Host "Мало місця: $freeGB ГБ." -ForegroundColor Yellow
} else {
    Write-Host "Усе гаразд, вільно $freeGB ГБ." -ForegroundColor Green
}

# Великі старі файли
$bigFiles = Get-ChildItem $downloads -File |
    Where-Object { ($_.Length -gt $minSize) -and ($_.LastWriteTime -lt $cutoff) }

if ($bigFiles.Count -eq 0) {
    "Великих старих файлів немає."
} else {
    "Знайдено файлів: $($bigFiles.Count)"
    $answer = Read-Host "Зберегти список у report.txt? (так/ні)"
    if ($answer -eq "так") {
        $bigFiles | Select-Object Name, Length, LastWriteTime | Out-File "$HOME\PS-Kurs\Scripts\report.txt"
        "Збережено."
    }
}
```

</details>

## Джерела

- [about_If](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_if?view=powershell-5.1)
- [about_Switch](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_switch?view=powershell-5.1)
- [about_Comparison_Operators](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_comparison_operators?view=powershell-5.1)
- [Read-Host](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/read-host?view=powershell-5.1)
- [Write-Host](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/write-host?view=powershell-5.1)

---
[← Урок 20](20-pershyi-skrypt.md) · [Зміст курсу](../../README.md) · [Урок 22. Цикли →](22-tsykly.md)
