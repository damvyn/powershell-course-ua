# Урок 31. Наводимо лад у «Завантаженнях»

⏱ ~45 хв · Рівень: фінальний проєкт · Потрібно: [модулі 1–7](../../README.md#зміст), [навчальні файли](../navchalni-faily.md)

## Що ви зробите

Скрипт `tidy-downloads.ps1`, який:

- показує, скільки файлів і мегабайтів у «Завантаженнях»;
- складає план: які файли в яку папку розкласти, а які старі інсталятори відкласти в папку «На видалення»;
- **без вашої команди нічого не переміщує**, лише показує план;
- з параметром `-Apply` розкладає файли, записує кожну дію в журнал і не зупиняється через один «проблемний» файл;
- щотижня запускається сам.

Нового в уроці майже нічого: кожен крок — це те, що ви вже вмієте. Біля кожного кроку є посилання на урок, де це пояснено.

## Ситуація з життя

На початку курсу ми говорили про «Завантаження», в яких за роки накопичилося все підряд: інсталятори програм, які давно встановлені, архіви, квитанції, скріншоти, фото з весілля друзів. У навчальній папці таких файлів 20 і разом вони займають 226 МБ, а в справжній їх бувають сотні. Розбирати їх вручну нудно, тож за тиждень усе повертається як було. Тепер ви можете доручити це PowerShell: один раз написати скрипт, перевірити його на навчальних файлах, а потім спокійно запускати на справжніх.

## Підготовка

1. Створіть навчальні файли заново ([як повернути все як було](../navchalni-faily.md#повернути-все-як-було)), щоб усі 20 файлів знову лежали просто в `Downloads`, без вкладених папок.
2. Відкрийте Блокнот і створіть у папці `$HOME\PS-Kurs\Scripts` файл `tidy-downloads.ps1` ([урок 20](../06-skrypty/20-pershyi-skrypt.md#2-пишемо-скрипт-у-блокноті)). Зберігайте його в кодуванні **UTF-8 з BOM**: у скрипті багато українського тексту.

Код нижче додавайте в цей файл крок за кроком, один блок під одним. Повний скрипт є наприкінці розділу.

## Збираємо скрипт (~25 хв)

### Крок 1. Параметри

```powershell
# tidy-downloads.ps1
# Наводить лад у «Завантаженнях»: розкладає файли по папках за типом,
# а старі інсталятори відкладає в папку «На видалення».
# Без параметра -Apply лише показує план і нічого не переміщує.
[CmdletBinding()]
param(
    [string]$Path = "$HOME\PS-Kurs\Lab\Downloads",
    [int]$InstallerDays = 30,
    [switch]$Apply
)
```

Скрипт, як і функція з [уроку 23](../06-skrypty/23-vlasni-funktsii.md#3-значення-за-замовчуванням-і-кілька-параметрів), може приймати параметри. Блок `param( )` має стояти **першим** у файлі: перед ним можуть бути лише коментарі та рядок `[CmdletBinding()]`.

`[CmdletBinding()]` робить скрипт «суворим», як справжні команди: якщо під час запуску помилитися в назві параметра, PowerShell зупиниться з помилкою. Без цього рядка невідомий параметр мовчки ігнорується (приклад у [Типових помилках](#-одруківка-в-назві-параметра)).

- `$Path` — яку папку прибирати. За замовчуванням навчальна, тож випадково зачепити справжні файли не вийде.
- `$InstallerDays` — інсталятори, старші за стільки днів, вважаємо непотрібними.
- `[switch]$Apply` — **перемикач**, як `-Recurse` чи `-WhatIf` ([урок 4](../01-znayomstvo/04-parametry-ta-psevdonimy.md#4-перемикачі-параметри-без-значення)). Якщо під час запуску написати `-Apply`, у змінній буде `$true`, якщо ні — `$false`.

### Крок 2. Правила: що куди

```powershell
$logFile      = "$HOME\PS-Kurs\tidy-log.txt"
$deleteFolder = "На видалення"

# Куди класти файли кожного типу
$targets = @{
    ".pdf"  = "Документи"
    ".docx" = "Документи"
    ".xlsx" = "Документи"
    ".pptx" = "Документи"
    ".zip"  = "Архіви"
    ".exe"  = "Інсталятори"
    ".iso"  = "Інсталятори"
    ".png"  = "Зображення"
    ".jpg"  = "Зображення"
    ".mp4"  = "Відео"
}
```

Це та сама хеш-таблиця «розширення → папка», що й у сортувалці з [уроку 22](../06-skrypty/22-tsykly.md#2-цикл-з-умовою-розкладаємо-файли), лише з усіма типами навчальних файлів. Файли з розширеннями, яких тут немає, скрипт не чіпатиме.

### Крок 3. Перевірка і звіт «до»

```powershell
if (-not (Test-Path $Path)) {
    Write-Warning "Папку $Path не знайдено."
    exit
}

$files  = Get-ChildItem $Path -File
$sizeMB = [math]::Round(($files | Measure-Object Length -Sum).Sum / 1MB, 2)
"Папка: $Path"
"Файлів: $($files.Count), МБ: $sizeMB"
```

Спершу переконуємося, що папка існує, і якщо ні, завершуємо скрипт ([урок 24](../06-skrypty/24-koly-shchos-pishlo-ne-tak.md#5-краще-попередити-ніж-ловити)). Потім рахуємо файли та їхній розмір ([урок 12](../03-obyekty-ta-konveyer/12-vyvid-i-pidrakhunky.md#3-підрахунки-measure-object)). `-File` без `-Recurse` бере лише файли, що лежать просто в папці, а не в уже створених підпапках.

### Крок 4. План: куди піде кожен файл

```powershell
$cutoff = (Get-Date).AddDays(-$InstallerDays)
$plan = @()
foreach ($file in $files) {
    $folder = $targets[$file.Extension]
    if (($folder -eq "Інсталятори") -and ($file.LastWriteTime -lt $cutoff)) {
        $folder = $deleteFolder
    }
    if ($folder) {
        $plan += [PSCustomObject]@{
            Name     = $file.Name
            FullName = $file.FullName
            Length   = $file.Length
            Folder   = $folder
        }
    }
}

if ($plan.Count -eq 0) {
    "Наводити лад нічого: усі файли вже на своїх місцях."
    exit
}
```

Для кожного файлу ([урок 22](../06-skrypty/22-tsykly.md#1-для-кожного-foreach)):

1. знаходимо папку за розширенням;
2. якщо це інсталятор і він старший за `$InstallerDays` днів ([урок 14](../04-zminni-ta-typy-danykh/14-chysla-daty-tak-ni.md#3-дати)), міняємо папку на «На видалення». Програму з нього ви давно встановили, а нова версія все одно буде на сайті;
3. якщо папку знайдено, додаємо в план об’єкт ([урок 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#4-власний-обєкт-pscustomobject)) з назвою, повним шляхом, розміром і папкою.

Скрипт поки нічого не змінює: він лише складає список `$plan`.

### Крок 5. Показуємо план і зупиняємося без `-Apply`

```powershell
""
"План:"
$groups = $plan | Group-Object Folder | Sort-Object Name
foreach ($group in $groups) {
    $groupMB = [math]::Round(($group.Group | Measure-Object Length -Sum).Sum / 1MB, 2)
    "  $($group.Name) — файлів: $($group.Count), МБ: $groupMB"
}
""

if (-not $Apply) {
    "Це лише план, нічого не переміщено. Щоб розкласти файли, запустіть скрипт з параметром -Apply."
    exit
}
```

`Group-Object` ([урок 12](../03-obyekty-ta-konveyer/12-vyvid-i-pidrakhunky.md#4-групування-group-object)) збирає файли плану в групи за папкою. У кожної групи `Count` — кількість, а `Group` — самі файли, розмір яких ми підсумовуємо. Порожні лапки `""` виводять порожній рядок, щоб звіт легше читався.

Без `-Apply` скрипт на цьому закінчується. Це той самий принцип, що й `-WhatIf` ([урок 4](../01-znayomstvo/04-parametry-ta-psevdonimy.md#6-безпечна-перевірка--whatif-і--confirm)): спершу подивитися, потім робити.

### Крок 6. Переміщуємо і ведемо журнал

```powershell
$moved = 0
foreach ($item in $plan) {
    $destination = "$Path\$($item.Folder)"
    $time = Get-Date -Format "yyyy-MM-dd HH:mm"
    try {
        if (-not (Test-Path $destination)) {
            New-Item -ItemType Directory -Path $destination -ErrorAction Stop | Out-Null
        }
        Move-Item -LiteralPath $item.FullName -Destination $destination -ErrorAction Stop
        Add-Content -Path $logFile -Value "$time $($item.Name) → $($item.Folder)" -Encoding UTF8
        $moved++
    }
    catch {
        Write-Warning "$($item.Name): $($_.Exception.Message)"
        Add-Content -Path $logFile -Value "$time ПОМИЛКА $($item.Name): $($_.Exception.Message)" -Encoding UTF8
    }
}
"Переміщено файлів: $moved з $($plan.Count)"
```

- Папку створюємо перед переміщенням, бо інакше `Move-Item` перейменує файл ([урок 22](../06-skrypty/22-tsykly.md#-папки-немає-а-move-item-переміщує)).
- `-LiteralPath` замість звичайного шляху: тоді квадратні дужки в назві файлу, які в справжніх «Завантаженнях» трапляються, не сприймаються як шаблон ([урок 6](../02-faily-ta-papky/06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#-квадратні-дужки-в-назві-файлу)).
- `try` / `catch` з `-ErrorAction Stop` ([урок 24](../06-skrypty/24-koly-shchos-pishlo-ne-tak.md#4-перехоплюємо-помилку-try-і-catch)): якщо один файл перемістити не вдалося, скрипт попередить про це і піде до наступного.
- Кожну дію, і вдалу, і невдалу, записуємо в журнал `tidy-log.txt` ([урок 7](../02-faily-ta-papky/07-tekstovi-faily.md#2-дописуємо-в-кінець-add-content)). Коли скрипт працюватиме за розкладом у прихованому вікні, журнал буде єдиним способом дізнатися, що він зробив.

### Крок 7. Підсумок: що можна видалити

```powershell
$deletePath = "$Path\$deleteFolder"
if (Test-Path $deletePath) {
    $old = Get-ChildItem $deletePath -File
    $oldMB = [math]::Round(($old | Measure-Object Length -Sum).Sum / 1MB, 2)
    Write-Host "У папці «$deleteFolder» файлів: $($old.Count), МБ: $oldMB. Перегляньте їх і видаліть непотрібне." -ForegroundColor Yellow
}
```

Скрипт нічого не видаляє сам. Він лише збирає кандидатів в одну папку й нагадує про неї. Остаточне рішення за вами (крок 9).

### Повний скрипт

<details>
<summary>Розгорнути весь tidy-downloads.ps1</summary>

```powershell
# tidy-downloads.ps1
# Наводить лад у «Завантаженнях»: розкладає файли по папках за типом,
# а старі інсталятори відкладає в папку «На видалення».
# Без параметра -Apply лише показує план і нічого не переміщує.
[CmdletBinding()]
param(
    [string]$Path = "$HOME\PS-Kurs\Lab\Downloads",
    [int]$InstallerDays = 30,
    [switch]$Apply
)

$logFile      = "$HOME\PS-Kurs\tidy-log.txt"
$deleteFolder = "На видалення"

# Куди класти файли кожного типу
$targets = @{
    ".pdf"  = "Документи"
    ".docx" = "Документи"
    ".xlsx" = "Документи"
    ".pptx" = "Документи"
    ".zip"  = "Архіви"
    ".exe"  = "Інсталятори"
    ".iso"  = "Інсталятори"
    ".png"  = "Зображення"
    ".jpg"  = "Зображення"
    ".mp4"  = "Відео"
}

# Перевірка і звіт «до»
if (-not (Test-Path $Path)) {
    Write-Warning "Папку $Path не знайдено."
    exit
}

$files  = Get-ChildItem $Path -File
$sizeMB = [math]::Round(($files | Measure-Object Length -Sum).Sum / 1MB, 2)
"Папка: $Path"
"Файлів: $($files.Count), МБ: $sizeMB"

# План: куди піде кожен файл
$cutoff = (Get-Date).AddDays(-$InstallerDays)
$plan = @()
foreach ($file in $files) {
    $folder = $targets[$file.Extension]
    if (($folder -eq "Інсталятори") -and ($file.LastWriteTime -lt $cutoff)) {
        $folder = $deleteFolder
    }
    if ($folder) {
        $plan += [PSCustomObject]@{
            Name     = $file.Name
            FullName = $file.FullName
            Length   = $file.Length
            Folder   = $folder
        }
    }
}

if ($plan.Count -eq 0) {
    "Наводити лад нічого: усі файли вже на своїх місцях."
    exit
}

# Показуємо план
""
"План:"
$groups = $plan | Group-Object Folder | Sort-Object Name
foreach ($group in $groups) {
    $groupMB = [math]::Round(($group.Group | Measure-Object Length -Sum).Sum / 1MB, 2)
    "  $($group.Name) — файлів: $($group.Count), МБ: $groupMB"
}
""

if (-not $Apply) {
    "Це лише план, нічого не переміщено. Щоб розкласти файли, запустіть скрипт з параметром -Apply."
    exit
}

# Переміщуємо і ведемо журнал
$moved = 0
foreach ($item in $plan) {
    $destination = "$Path\$($item.Folder)"
    $time = Get-Date -Format "yyyy-MM-dd HH:mm"
    try {
        if (-not (Test-Path $destination)) {
            New-Item -ItemType Directory -Path $destination -ErrorAction Stop | Out-Null
        }
        Move-Item -LiteralPath $item.FullName -Destination $destination -ErrorAction Stop
        Add-Content -Path $logFile -Value "$time $($item.Name) → $($item.Folder)" -Encoding UTF8
        $moved++
    }
    catch {
        Write-Warning "$($item.Name): $($_.Exception.Message)"
        Add-Content -Path $logFile -Value "$time ПОМИЛКА $($item.Name): $($_.Exception.Message)" -Encoding UTF8
    }
}
"Переміщено файлів: $moved з $($plan.Count)"

# Підсумок: що можна видалити
$deletePath = "$Path\$deleteFolder"
if (Test-Path $deletePath) {
    $old = Get-ChildItem $deletePath -File
    $oldMB = [math]::Round(($old | Measure-Object Length -Sum).Sum / 1MB, 2)
    Write-Host "У папці «$deleteFolder» файлів: $($old.Count), МБ: $oldMB. Перегляньте їх і видаліть непотрібне." -ForegroundColor Yellow
}
```

</details>

## Перевіряємо

### Крок 8. Три запуски

**Перший запуск — лише план.** Перейдіть у папку зі скриптом і запустіть його без параметрів:

```powershell
Set-Location "$HOME\PS-Kurs\Scripts"
.\tidy-downloads.ps1
```

```text
Папка: C:\Users\Andrii\PS-Kurs\Lab\Downloads
Файлів: 20, МБ: 226.08

План:
  Архіви — файлів: 3, МБ: 100
  Відео — файлів: 1, МБ: 30
  Документи — файлів: 10, МБ: 20.69
  Зображення — файлів: 3, МБ: 2.39
  Інсталятори — файлів: 1, МБ: 8
  На видалення — файлів: 2, МБ: 65

Це лише план, нічого не переміщено. Щоб розкласти файли, запустіть скрипт з параметром -Apply.
```

Дробові числа в тексті записано з крапкою: так PowerShell завжди вставляє числа в текст у лапках ([урок 27](../07-kompyuter-pid-kontrolem/27-informatsiya-pro-kompyuter.md#3-память-і-модель-win32_computersystem-win32_bios-win32_processor)).

У «На видалення» потрапили `Windows11.iso` (400 днів) і `printer_driver.exe` (500 днів), а свіжий `player_setup.exe` (20 днів) іде в «Інсталятори». Перевірте, що в `Downloads` справді нічого не змінилося: `Get-ChildItem "$HOME\PS-Kurs\Lab\Downloads"`.

**Другий запуск — з `-Apply`:**

```powershell
.\tidy-downloads.ps1 -Apply
```

```text
Папка: C:\Users\Andrii\PS-Kurs\Lab\Downloads
Файлів: 20, МБ: 226.08

План:
  ...

Переміщено файлів: 20 з 20
У папці «На видалення» файлів: 2, МБ: 65. Перегляньте їх і видаліть непотрібне.
```

Останній рядок буде жовтим. Подивіться в журнал:

```powershell
Get-Content "$HOME\PS-Kurs\tidy-log.txt" -Encoding UTF8 -TotalCount 3
```

```text
2026-12-08 21:10 player_setup.exe → Інсталятори
2026-12-08 21:10 printer_driver.exe → На видалення
2026-12-08 21:10 screenshot_1.png → Зображення
```

У PowerShell 7 `Get-ChildItem` перебирає файли з українськими назвами в іншому порядку, тому перші рядки журналу будуть інші. Це нормально.

**Третій запуск — ще раз з `-Apply`.** Усі файли вже розкладено, тож скрипт має це помітити і нічого не робити:

```text
Папка: C:\Users\Andrii\PS-Kurs\Lab\Downloads
Файлів: 0, МБ: 0
Наводити лад нічого: усі файли вже на своїх місцях.
```

Такий скрипт безпечно запускати скільки завгодно разів: він переміщує лише нові файли.

## Доводимо до кінця

### Крок 9. Видаляємо зайве вручну

Перегляньте, що лежить у «На видалення»:

```powershell
Get-ChildItem "$HOME\PS-Kurs\Lab\Downloads\На видалення"
```

> [!WARNING]
> `Remove-Item` видаляє назавжди, повз Кошик ([урок 6](../02-faily-ta-papky/06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#4-видаляємо-remove-item)). Спершу перевірте команду з `-WhatIf`. На справжніх «Завантаженнях», якщо сумніваєтеся, видаляйте файли через Провідник: так вони потраплять у Кошик.

```powershell
Remove-Item "$HOME\PS-Kurs\Lab\Downloads\На видалення" -Recurse -WhatIf
```

```text
What if: Performing the operation "Remove Directory" on target "C:\Users\Andrii\PS-Kurs\Lab\Downloads\На видалення".
```

Якщо все правильно, повторіть без `-WhatIf`.

### Крок 10. Щотижневий запуск

Зареєструйте завдання, яке щонеділі о 20:00 запускає скрипт з `-Apply` ([урок 29](../07-kompyuter-pid-kontrolem/29-zapusk-za-rozkladom.md#2-три-частини-завдання)):

```powershell
$script   = "$HOME\PS-Kurs\Scripts\tidy-downloads.ps1"
$action   = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -WindowStyle Hidden -File `"$script`" -Apply"
$trigger  = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Sunday -At "20:00"
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable

Register-ScheduledTask -TaskName "PS-Kurs tidy-downloads" -Action $action -Trigger $trigger -Settings $settings
```

Параметри скрипту пишуться в `-Argument` після шляху до нього, так само як під час звичайного запуску. Перевірте завдання, як в [уроці 29](../07-kompyuter-pid-kontrolem/29-zapusk-za-rozkladom.md#4-чи-спрацювало-завдання): створіть навчальні файли заново, виконайте `Start-ScheduledTask -TaskName "PS-Kurs tidy-downloads"` і подивіться в журнал.

### Крок 11. На справжніх «Завантаженнях»

Коли скрипт працює на навчальних файлах так, як ви очікуєте, можна переходити до справжніх. Завжди починайте з плану:

```powershell
.\tidy-downloads.ps1 -Path "$HOME\Downloads"
```

Подивіться план уважно. Можливо, захочеться додати у `$targets` свої розширення (`.txt`, `.mp3`, `.msi`, `.rar`) або змінити `-InstallerDays`. Лише коли план вас влаштовує, запускайте з `-Apply`:

```powershell
.\tidy-downloads.ps1 -Path "$HOME\Downloads" -Apply
```

Щоб завдання з кроку 10 прибирало справжні «Завантаження», додайте в кінець `-Argument` ще `` -Path `"$HOME\Downloads`" `` і перереєструйте завдання з `-Force` ([урок 29](../07-kompyuter-pid-kontrolem/29-zapusk-za-rozkladom.md#-повторна-реєстрація-з-тією-самою-назвою)).

> [!TIP]
> Скрипт лише переміщує файли всередині тієї самої папки, нічого не видаляючи. Якщо щось потрапило не туди, журнал `tidy-log.txt` підкаже, звідки і куди воно переїхало.

## Типові помилки

### ❌ `param` не першим рядком

Ви вирішили спершу задати `$logFile`, а вже потім `param`:

```powershell
$logFile = "$HOME\PS-Kurs\tidy-log.txt"
param(
    [string]$Path = "$HOME\PS-Kurs\Lab\Downloads"
)
```

```text
param : The term 'param' is not recognized as the name of a cmdlet, function, script file, or operable program.
```

**Чому:** PowerShell сприймає `param` як блок параметрів, лише якщо він стоїть першим у скрипті. В іншому місці це просто невідома команда.

### ✅ Правильно

Перенесіть `param( )` на початок файлу. Перед ним можуть бути лише коментарі та `[CmdletBinding()]`.

---

### ❌ Одруківка в назві параметра

```powershell
.\tidy-downloads.ps1 -Aply
```

```text
.\tidy-downloads.ps1 : A parameter cannot be found that matches parameter name 'Aply'.
```

**Чому:** у скрипту немає параметра `-Aply`. PowerShell зупиняється з помилкою завдяки рядку `[CmdletBinding()]` над `param( )`. Без нього скрипт мовчки проігнорував би `-Aply` і лише показав би план, а ви могли б подумати, що файли вже розкладено.

### ✅ Правильно

Наберіть `-A` і натисніть **Tab**: PowerShell доповнює параметри скриптів так само, як параметри команд.

---

### ❌ Файл з такою назвою вже є

Через тиждень ви знову завантажили `Рахунок_листопад.pdf`, а скрипт видав:

```text
WARNING: Рахунок_листопад.pdf: Cannot create a file when that file already exists.
Переміщено файлів: 3 з 4
```

**Чому:** у «Документах» уже лежить файл з такою назвою, і `Move-Item` не замінює його без дозволу. Завдяки `try` / `catch` решта файлів переміщена, а цей залишився в `Downloads`.

### ✅ Правильно

Нічого виправляти в скрипті не треба: він спрацював правильно і нічого не зіпсував. Вирішіть самі: видаліть новий файл, якщо він такий самий, або перейменуйте його ([урок 6](../02-faily-ta-papky/06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#3-переміщуємо-і-перейменовуємо-move-item-rename-item)) і запустіть скрипт ще раз.

---

### ❌ Файл відкритий в іншій програмі

```text
WARNING: Договір_оренди.pdf: The process cannot access the file because it is being used by another process.
```

**Чому:** файл зараз відкритий, наприклад у переглядачі PDF, і Windows не дає його перемістити.

### ✅ Правильно

Закрийте програму і запустіть скрипт ще раз. Інші файли вже переміщено, тож цього разу він перемістить лише цей.

## Що ви використали

| Частина скрипту | Урок |
|---|---|
| Файли, папки, `Move-Item`, `-LiteralPath` | [6](../02-faily-ta-papky/06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#3-переміщуємо-і-перейменовуємо-move-item-rename-item) |
| Журнал через `Add-Content -Encoding UTF8` | [7](../02-faily-ta-papky/07-tekstovi-faily.md#2-дописуємо-в-кінець-add-content) |
| `Measure-Object`, `Group-Object` | [12](../03-obyekty-ta-konveyer/12-vyvid-i-pidrakhunky.md#3-підрахунки-measure-object) |
| Дати й `AddDays` | [14](../04-zminni-ta-typy-danykh/14-chysla-daty-tak-ni.md#3-дати) |
| Хеш-таблиця, масив, `[PSCustomObject]` | [16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#3-хеш-таблиця-пари-ключ--значення) |
| Скрипт у файлі | [20](../06-skrypty/20-pershyi-skrypt.md#3-запускаємо-скрипт) |
| `if`, `-and`, `-not` | [21](../06-skrypty/21-umovy.md#2-інакше-else-і-elseif) |
| `foreach`, лічильник | [22](../06-skrypty/22-tsykly.md#3-лічильник) |
| `param( )` і значення за замовчуванням | [23](../06-skrypty/23-vlasni-funktsii.md#3-значення-за-замовчуванням-і-кілька-параметрів) |
| `try` / `catch`, `Write-Warning`, `exit` | [24](../06-skrypty/24-koly-shchos-pishlo-ne-tak.md#4-перехоплюємо-помилку-try-і-catch) |
| Запуск за розкладом | [29](../07-kompyuter-pid-kontrolem/29-zapusk-za-rozkladom.md#3-реєструємо-завдання) |

## Перевір себе (~5 хв)

1. Чому скрипт за замовчуванням лише показує план?
2. Де в скрипті має стояти блок `param( )`?
3. Що зміниться, якщо запустити скрипт з `-InstallerDays 450`?
4. Навіщо `try` / `catch` усередині циклу, а не навколо всього циклу?
5. Чому скрипт сам нічого не видаляє, а лише складає файли в «На видалення»?

<details>
<summary>Відповіді</summary>

1. Щоб випадковий запуск нічого не змінив, а ви встигли перевірити, що саме буде зроблено. Переміщення відбувається лише з `-Apply`, так само як команда без `-WhatIf`.
2. Першим у файлі, перед ним можуть бути лише коментарі та `[CmdletBinding()]`.
3. До «На видалення» потрапить лише `printer_driver.exe` (500 днів). `Windows11.iso` (400 днів) вже не вважатиметься старим і піде в «Інсталятори».
4. Щоб помилка з одним файлом не зупинила весь цикл: `catch` повідомить про цей файл, і цикл перейде до наступного. Якби `try` охоплював весь цикл, після першої ж помилки решта файлів залишилася б на місці.
5. `Remove-Item` видаляє назавжди, повз Кошик. Рішення про видалення краще ухвалювати людині, переглянувши файли.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Створіть навчальні файли заново і запустіть план з `-InstallerDays 450`. Скільки файлів тепер у «На видалення» і скільки в «Інсталятори»?

<details>
<summary>Розв’язок</summary>

```powershell
.\tidy-downloads.ps1 -InstallerDays 450
```

```text
  Інсталятори — файлів: 2, МБ: 48
  На видалення — файлів: 1, МБ: 25
```

Інші рядки плану не змінилися.

</details>

**Завдання 2.** Після переміщення додайте до підсумку таблицю: скільки файлів і МБ тепер у кожній підпапці. Скористайтеся функцією `Get-FolderSize` з [уроку 23](../06-skrypty/23-vlasni-funktsii.md#4-повертаємо-обєкт-а-не-текст): оголосіть її на початку скрипту, одразу після `param( )`.

<details>
<summary>Розв’язок</summary>

Після `param( )`:

```powershell
function Get-FolderSize {
    param(
        [string]$Path = "$HOME\PS-Kurs\Lab\Downloads"
    )
    $files = Get-ChildItem $Path -File -Recurse -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        Folder = $Path
        Files  = $files.Count
        SizeMB = [math]::Round(($files | Measure-Object Length -Sum).Sum / 1MB, 1)
    }
}
```

У кінці скрипту:

```powershell
Get-ChildItem $Path -Directory |
    ForEach-Object { Get-FolderSize $_.FullName } |
    Select-Object @{ Name = "Folder"; Expression = { Split-Path $_.Folder -Leaf } }, Files, SizeMB |
    Sort-Object Folder
```

```text
Folder       Files SizeMB
------       ----- ------
Архіви           3    100
Відео            1     30
Документи       10   20,7
Зображення       3    2,4
Інсталятори      1      8
На видалення     2     65
```

`Split-Path ... -Leaf` залишає від повного шляху лише останню частину, тобто назву папки. Тут числа з комою: це таблиця, а не текст у лапках.

</details>

**Завдання 3** ⭐. Скріншоти швидко втрачають цінність. Доповніть правила: файли `.png`, назва яких починається з `screenshot`, старші за 7 днів, теж мають іти в «На видалення». Перевірте план на свіжих навчальних файлах.

<details>
<summary>Розв’язок</summary>

У циклі кроку 4, одразу після перевірки інсталяторів:

```powershell
    if (($file.Extension -eq ".png") -and ($file.Name -like "screenshot*") -and ($file.LastWriteTime -lt (Get-Date).AddDays(-7))) {
        $folder = $deleteFolder
    }
```

```text
  Зображення — файлів: 2, МБ: 1.22
  На видалення — файлів: 3, МБ: 66.17
```

`screenshot_1.png` (8 днів) іде в «На видалення», а `screenshot_2.png` (3 дні) залишається серед зображень разом з `мем.jpg`.

</details>

## Джерела

- [about_Scripts — параметри скриптів](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_scripts?view=powershell-5.1)
- [about_Functions_Advanced_Parameters — `[switch]`](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_functions_advanced_parameters?view=powershell-5.1)
- [Move-Item](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/move-item?view=powershell-5.1)
- [Group-Object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/group-object?view=powershell-5.1)
- [about_Try_Catch_Finally](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_try_catch_finally?view=powershell-5.1)
- [Register-ScheduledTask](https://learn.microsoft.com/powershell/module/scheduledtasks/register-scheduledtask)

---
[← Модуль 8](../08-viddalene-keruvannya/README.md) · [Зміст курсу](../../README.md) · [Що далі →](README.md#що-далі)
