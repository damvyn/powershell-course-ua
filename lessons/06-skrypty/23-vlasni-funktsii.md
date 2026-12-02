# Урок 23. Власні функції

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 22](22-tsykly.md)

## Що ви вмітимете після уроку

- створювати власну команду (функцію) з кількох рядків коду;
- передавати їй значення через параметри, як звичайним командам;
- повертати з функції об’єкти, які можна сортувати й зберігати;
- називати функції за правилами PowerShell.

## Ситуація з життя

Ви вже кілька разів рахували, скільки місця займає папка: «Завантаження» в [уроці 13](../04-zminni-ta-typy-danykh/13-zminni.md#3-змінна-зберігає-результат-команди), папки для переносу в [уроці 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#2-список-працює-з-командами-одразу). Щоразу це той самий довгий рядок з `Get-ChildItem`, `Measure-Object` і діленням на `1GB`. Було б зручно мати власну команду, наприклад `Get-FolderSize`, і просто писати `Get-FolderSize $HOME\Pictures`. PowerShell дозволяє створювати такі команди. Вони називаються **функціями**.

## Пояснення (~15 хв)

### 1. Найпростіша функція

Функцію створюють словом `function`, після якого йдуть назва і блок команд у фігурних дужках:

```powershell
function Get-DownloadsSize {
    $files = Get-ChildItem "$HOME\Downloads" -File -Recurse
    [math]::Round(($files | Measure-Object Length -Sum).Sum / 1GB, 2)
}
```

Після виконання цих рядків на екрані нічого не з’явиться: PowerShell лише запам’ятав нову команду. Викличте її, як будь-яку іншу:

```powershell
Get-DownloadsSize
```

```text
7,43
```

### 2. Параметри: передаємо папку

Функція, яка вміє рахувати лише «Завантаження», мало корисна. Хай папку передають їй, як параметр звичайній команді ([урок 4](../01-znayomstvo/04-parametry-ta-psevdonimy.md#1-що-таке-параметр)). Параметри перелічують у блоці `param( )` на початку функції:

```powershell
function Get-FolderSize {
    param(
        [string]$Path
    )
    $files = Get-ChildItem $Path -File -Recurse -ErrorAction SilentlyContinue
    [math]::Round(($files | Measure-Object Length -Sum).Sum / 1GB, 2)
}
```

- `$Path` — назва параметра. Усередині функції це звичайна змінна зі значенням, яке передали.
- `[string]` перед назвою вказує тип: параметр очікує текст. Тип не обов’язковий, але з ним функцію легше зрозуміти, і PowerShell сам перевірить значення.

Виклик — як у звичайних команд: з назвою параметра або просто за позицією:

```powershell
Get-FolderSize -Path "$HOME\Pictures"
Get-FolderSize "$HOME\Documents"
```

Працює й автодоповнення: напишіть `Get-FolderSize -` і натисніть **Tab**, PowerShell підставить `-Path`.

### 3. Значення за замовчуванням і кілька параметрів

Параметру можна дати значення, яке використовується, якщо його не вказали. Додамо ще параметр `Unit`, щоб рахувати в ГБ або МБ:

```powershell
function Get-FolderSize {
    param(
        [string]$Path = "$HOME\Downloads",
        [string]$Unit = "GB"
    )
    $files = Get-ChildItem $Path -File -Recurse -ErrorAction SilentlyContinue
    $bytes = ($files | Measure-Object Length -Sum).Sum
    if ($Unit -eq "MB") {
        [math]::Round($bytes / 1MB, 1)
    } else {
        [math]::Round($bytes / 1GB, 2)
    }
}
```

Параметри в `param( )` розділяють **комою**. Тепер:

```powershell
Get-FolderSize                                  # «Завантаження» в ГБ
Get-FolderSize "$HOME\Pictures"                 # «Зображення» в ГБ
Get-FolderSize "$HOME\Pictures" -Unit MB        # «Зображення» в МБ
```

> [!WARNING]
> Під час **виклику** функції значення параметрів розділяють **пробілами**, без дужок і ком, як у будь-якої команди PowerShell. Запис `Get-FolderSize("$HOME\Pictures", "MB")`, звичний з інших мов програмування, тут працює неправильно (див. «Типові помилки»).

### 4. Повертаємо об’єкт, а не текст

Усе, що функція виводить і не зберігає у змінну, стає її **результатом**. Поки що результат — одне число, і незрозуміло, якої папки воно стосується. Краще повертати об’єкт ([урок 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#4-власний-обєкт-pscustomobject)) з кількома властивостями:

```powershell
function Get-FolderSize {
    param(
        [string]$Path = "$HOME\Downloads"
    )
    $files = Get-ChildItem $Path -File -Recurse -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        Folder = $Path
        Files  = $files.Count
        SizeGB = [math]::Round(($files | Measure-Object Length -Sum).Sum / 1GB, 2)
    }
}
```

Тепер функцію можна викликати в циклі ([урок 22](22-tsykly.md#4-foreach-object-у-конвеєрі)) і працювати з результатом, як з виводом будь-якої команди:

```powershell
"$HOME\Documents", "$HOME\Pictures", "$HOME\Videos", "$HOME\Downloads" |
    ForEach-Object { Get-FolderSize $_ } |
    Sort-Object SizeGB -Descending
```

```text
Folder                      Files SizeGB
------                      ----- ------
C:\Users\Andrii\Videos         84  23,61
C:\Users\Andrii\Pictures     3127  11,08
C:\Users\Andrii\Downloads     215   7,43
C:\Users\Andrii\Documents     902   1,92
```

### 5. Як назвати функцію

Називайте функції так само, як вбудовані команди: **Дієслово-Іменник** англійською ([урок 2](../01-znayomstvo/02-pershi-komandy.md#2-як-побудовані-назви-команд)). Дієслово беріть зі стандартного списку, який показує команда:

```powershell
Get-Verb
```

Найуживаніші: `Get` (отримати), `Set` (змінити), `New` (створити), `Remove` (видалити), `Show` (показати), `Copy` (копіювати). Іменник — в однині: `Get-FolderSize`, а не `Get-FolderSizes`.

> [!NOTE]
> Функція, як і змінна, живе лише до закриття вікна PowerShell ([урок 13](../04-zminni-ta-typy-danykh/13-zminni.md#5-скільки-живе-змінна)). Щоб вона була доступна завжди, її записують у профіль — про це в [уроці 25](25-moduli-ta-profil.md). А в скрипті функцію оголошують на початку файлу і далі викликають скільки завгодно разів.

## Типові помилки

### ❌ Виклик з дужками і комами

```powershell
Get-FolderSize("$HOME\Pictures", "MB")
```

```text
Get-ChildItem : Cannot find path 'C:\Users\Andrii\Pictures MB' because it does not exist.
```

**Чому:** у PowerShell кома створює список ([урок 14](../04-zminni-ta-typy-danykh/14-chysla-daty-tak-ni.md#1-арифметика)). Обидва значення як один список потрапили в перший параметр `Path`, а оскільки він має тип `[string]`, список склеївся в один рядок через пробіл. Параметр `Unit` нічого не отримав.

### ✅ Правильно

```powershell
Get-FolderSize "$HOME\Pictures" -Unit MB
```

---

### ❌ Виклик до оголошення

У скрипті функцію викликано вище, ніж вона описана:

```powershell
Get-FolderSize "$HOME\Pictures"

function Get-FolderSize {
    # ...
}
```

```text
Get-FolderSize : The term 'Get-FolderSize' is not recognized as the name of a cmdlet, function, script file, or
operable program.
```

**Чому:** скрипт виконується зверху вниз. Коли PowerShell дійшов до першого рядка, функції ще не існувало.

### ✅ Правильно

Оголошуйте функції на початку скрипту, а основні команди пишіть після них.

---

### ❌ `Write-Host` замість результату

```powershell
function Get-FolderSize {
    param([string]$Path)
    $size = [math]::Round((Get-ChildItem $Path -File -Recurse | Measure-Object Length -Sum).Sum / 1GB, 2)
    Write-Host "$Path : $size ГБ"
}
Get-FolderSize "$HOME\Pictures" | Out-File "$HOME\PS-Kurs\sizes.txt"
```

**Що сталося:** рядок з’явився на екрані, а файл `sizes.txt` порожній.

**Чому:** `Write-Host` ([урок 21](21-umovy.md#2-інакше-else-і-elseif)) пише лише на екран і нічого не передає конвеєром. Результатом функції стає тільки те, що виведено без `Write-Host`.

### ✅ Правильно

Просто залиште значення (або об’єкт) окремим рядком, без `Write-Host`:

```powershell
function Get-FolderSize {
    param([string]$Path)
    $size = [math]::Round((Get-ChildItem $Path -File -Recurse | Measure-Object Length -Sum).Sum / 1GB, 2)
    "$Path : $size ГБ"
}
```

`Write-Host` залиште для повідомлень людині, які не потрібно зберігати чи обробляти.

## Підсумок

| Що | Як |
|---|---|
| Оголосити функцію | `function Verb-Noun { ... }` |
| Параметри | `param([string]$Path, [int]$Days)` |
| Значення за замовчуванням | `param([string]$Path = "$HOME\Downloads")` |
| Виклик | `Verb-Noun значення -Параметр значення` (без дужок і ком) |
| Результат функції | усе, що виведено без `Write-Host` |
| Список стандартних дієслів | `Get-Verb` |

## Перевір себе (~5 хв)

1. Що станеться на екрані, коли ви виконаєте рядки з оголошенням функції?
2. Як задати параметру значення за замовчуванням?
3. Чому `Get-FolderSize("a", "b")` не передає `"b"` у другий параметр?
4. Чому функцію в скрипті треба оголосити до того, як її викликати?
5. Чим вивід через `Write-Host` відрізняється від простого виводу значення?

<details>
<summary>Відповіді</summary>

1. Нічого: PowerShell лише запам’ятає функцію.
2. Через `=` у блоці `param`: `[string]$Path = "$HOME\Downloads"`.
3. Кома створює список, і весь список потрапляє в перший параметр.
4. Скрипт виконується зверху вниз, і до оголошення функції ще не існує.
5. `Write-Host` пише лише на екран, а простий вивід стає результатом функції, який можна передати конвеєром, зберегти у змінну чи файл.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Напишіть функцію `Show-Greeting` з параметром `Name`, яка виводить `Привіт, <ім’я>!`. Якщо ім’я не вказано, хай вітається з `$env:USERNAME`.

<details>
<summary>Розв’язок</summary>

```powershell
function Show-Greeting {
    param(
        [string]$Name = $env:USERNAME
    )
    "Привіт, $Name!"
}
Show-Greeting
Show-Greeting -Name "Олена"
```

</details>

**Завдання 2.** Напишіть функцію `Get-OldFile` з параметрами `Path` (за замовчуванням «Завантаження») і `Days` (за замовчуванням 180), яка повертає файли, не змінювані довше за `Days` днів. Знайдіть нею файли в «Документах», старші за рік.

<details>
<summary>Розв’язок</summary>

```powershell
function Get-OldFile {
    param(
        [string]$Path = "$HOME\Downloads",
        [int]$Days = 180
    )
    $cutoff = (Get-Date).AddDays(-$Days)
    Get-ChildItem $Path -File | Where-Object { $_.LastWriteTime -lt $cutoff }
}
Get-OldFile -Path "$HOME\Documents" -Days 365 | Select-Object Name, LastWriteTime
```

Функція повертає самі файли, тож результат можна сортувати, фільтрувати чи передати в `Remove-Item -WhatIf`.

</details>

**Завдання 3** ⭐. Напишіть функцію `Get-PriceInUah` з параметрами `Amount` (сума у валюті) і `Currency` (за замовчуванням `USD`), яка повертає об’єкт з властивостями `Amount`, `Currency`, `Rate` і `UAH` (сума в гривнях, округлена до копійок) за курсом НБУ ([урок 18](../05-robota-z-danymy/18-json-i-dani-z-internetu.md#3-рахуємо-скільки-це-в-гривнях)). Перевірте: `Get-PriceInUah 120` і `Get-PriceInUah 85 -Currency EUR`.

<details>
<summary>Розв’язок</summary>

```powershell
function Get-PriceInUah {
    param(
        [double]$Amount,
        [string]$Currency = "USD"
    )
    $rate = (Invoke-RestMethod "https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?valcode=$Currency&json").rate
    [PSCustomObject]@{
        Amount   = $Amount
        Currency = $Currency
        Rate     = $rate
        UAH      = [math]::Round($Amount * $rate, 2)
    }
}
Get-PriceInUah 120
Get-PriceInUah 85 -Currency EUR
```

</details>

## Джерела

- [about_Functions](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_functions?view=powershell-5.1)
- [about_Functions_Advanced_Parameters](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_functions_advanced_parameters?view=powershell-5.1)
- [Approved Verbs for PowerShell Commands](https://learn.microsoft.com/powershell/scripting/developer/cmdlet/approved-verbs-for-windows-powershell-commands)
- [Write-Host](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/write-host?view=powershell-5.1)

---
[← Урок 22](22-tsykly.md) · [Зміст курсу](../../README.md) · [Урок 24. Коли щось пішло не так →](24-koly-shchos-pishlo-ne-tak.md)
