# Модуль 6. Скрипти

У цьому модулі ви перетворите окремі команди на скрипти: файли, які запускаються однією командою, самі приймають рішення, повторюють дії для багатьох файлів, чесно повідомляють про помилки і доступні в кожному вікні PowerShell.

| Урок | Тема | Час |
|---|---|---|
| [20](20-pershyi-skrypt.md) | Перший скрипт | ~30 хв |
| [21](21-umovy.md) | Умови | ~30 хв |
| [22](22-tsykly.md) | Цикли | ~30 хв |
| [23](23-vlasni-funktsii.md) | Власні функції | ~30 хв |
| [24](24-koly-shchos-pishlo-ne-tak.md) | Коли щось пішло не так | ~30 хв |
| [25](25-moduli-ta-profil.md) | Модулі та профіль | ~30 хв |
| [Тест](#підсумковий-тест-модуля-6) | 5 питань і 5 практичних завдань | ~25 хв |

## Підсумковий тест модуля 6

Спершу виконайте все самостійно і лише потім розгортайте відповіді. Якщо помилилися, поверніться до уроку, вказаного в дужках.

### Питання

**1.** Ви зберегли скрипт у Блокноті, а Windows PowerShell 5.1 не запускає його: `Unexpected token 'Р°Р№Р»С–РІ:' in expression or statement`. Що зробити? *([урок 20](20-pershyi-skrypt.md#-скрипт-з-українським-текстом-не-запускається))*

**2.** Чому ця умова повідомляє «Вітаю!» за будь-якої відповіді? *([урок 21](21-umovy.md#-знак--замість--eq))*

```powershell
$answer = Read-Host "Продовжити? (так/ні)"
if ($answer = "так") { "Вітаю!" }
```

**3.** Що не так у цьому циклі і як виправити? *([урок 22](22-tsykly.md#-_-у-foreach))*

```powershell
foreach ($file in Get-ChildItem $HOME\PS-Kurs\Lab\Downloads -File) {
    $_.Name
}
```

**4.** Функція оголошена як `function Get-FolderSize { param([string]$Path, [string]$Unit) ... }`. Чому виклик `Get-FolderSize("$HOME\PS-Kurs\Lab\Downloads", "GB")` працює неправильно і як викликати правильно? *([урок 23](23-vlasni-funktsii.md#-виклик-з-дужками-і-комами))*

**5.** У блоці `try` стоїть `Copy-Item` без `-ErrorAction Stop`, і копіювання не вдалося. Чи виконається `catch`? Чому? *([урок 24](24-koly-shchos-pishlo-ne-tak.md#4-перехоплюємо-помилку-try-і-catch))*

<details>
<summary>Відповіді на питання</summary>

1. Зберегти скрипт у кодуванні **UTF-8 з BOM**: **Файл** → **Зберегти як** → **Кодування**. Windows PowerShell 5.1 читає UTF-8 без BOM за старою кодовою таблицею, і частина українських літер стає знаками, схожими на лапки.
2. `=` присвоює значення, а не порівнює. Непорожній текст — це правда. Треба `-eq`.
3. `$_` існує лише в конвеєрі. У `foreach` поточний файл лежить у `$file`: треба `$file.Name`.
4. Кома створює список, і обидва значення потрапляють у `Path` як один рядок `...\Downloads GB`. Такої папки немає, тож функція мовчки повертає `0`. Правильно: `Get-FolderSize "$HOME\PS-Kurs\Lab\Downloads" -Unit GB` або `Get-FolderSize "$HOME\PS-Kurs\Lab\Downloads" "GB"`.
5. Ні. Помилка `Copy-Item` незупинна, а `catch` ловить лише зупинні. Потрібен `-ErrorAction Stop`.

</details>

### Практичні завдання

**Завдання 1.** Напишіть скрипт `disk-report.ps1`, який для кожного диска з файловою системою (`Get-PSDrive -PSProvider FileSystem`) виводить букву і вільне місце в ГБ, а для дисків, де вільно менше 10 ГБ, ще й жовте попередження. Збережіть у UTF-8 з BOM і запустіть. *(уроки [20](20-pershyi-skrypt.md#3-запускаємо-скрипт), [21](21-umovy.md#2-інакше-else-і-elseif) і [22](22-tsykly.md#1-для-кожного-foreach))*

<details>
<summary>Розв’язок</summary>

```powershell
# Вільне місце на всіх дисках
foreach ($disk in Get-PSDrive -PSProvider FileSystem) {
    if ($disk.Free -eq $null) { continue }
    $freeGB = [math]::Round($disk.Free / 1GB, 1)
    "$($disk.Name): $freeGB ГБ"
    if ($freeGB -lt 10) {
        Write-Warning "На диску $($disk.Name) мало місця"
    }
}
```

`Free` порожнє для дисководів без носія, наприклад порожнього DVD. `continue` переходить до наступного елемента циклу, пропускаючи решту блоку.

</details>

**Завдання 2.** Створіть у новій папці `$HOME\PS-Kurs\Чеки` п’ять порожніх файлів `чек-1.txt` … `чек-5.txt` одним циклом, а потім іншим циклом перейменуйте їх на `receipt-1.txt` … `receipt-5.txt`. *([урок 22](22-tsykly.md#5-повторити-кілька-разів))*

<details>
<summary>Розв’язок</summary>

```powershell
$test = "$HOME\PS-Kurs\Чеки"
New-Item -ItemType Directory -Path $test -Force | Out-Null
foreach ($i in 1..5) {
    New-Item -ItemType File -Path "$test\чек-$i.txt" -Force | Out-Null
}
foreach ($file in Get-ChildItem $test -Filter "чек-*.txt") {
    Rename-Item $file.FullName -NewName $file.Name.Replace("чек", "receipt")
}
Get-ChildItem $test -Filter "receipt-*"
```

</details>

**Завдання 3.** Напишіть функцію `Get-LargestFile` з параметрами `Path` (за замовчуванням навчальні «Завантаження») і `Count` (за замовчуванням 5), яка повертає найбільші файли папки разом із вкладеними: назву і розмір у МБ. *([урок 23](23-vlasni-funktsii.md#3-значення-за-замовчуванням-і-кілька-параметрів))*

<details>
<summary>Розв’язок</summary>

```powershell
function Get-LargestFile {
    param(
        [string]$Path = "$HOME\PS-Kurs\Lab\Downloads",
        [int]$Count = 5
    )
    Get-ChildItem $Path -File -Recurse -ErrorAction SilentlyContinue |
        Sort-Object Length -Descending |
        Select-Object -First $Count Name, @{ Name = "SizeMB"; Expression = { [math]::Round($_.Length / 1MB, 1) } }
}
Get-LargestFile
Get-LargestFile "$HOME\PS-Kurs\Lab\Pictures" -Count 3
```

```text
Name                  SizeMB
----                  ------
Фото_з_весілля.zip        50
Windows11.iso             40
Відео_з_відпустки.mp4     30
Музика.zip                28
printer_driver.exe        25

Name                    SizeMB
----                    ------
IMG_20260713_091544.jpg      5
IMG_20260712_183455.jpg    4,2
IMG_20260712_190210.jpg    3,8
```

Обидва виклики показано на [навчальних файлах](../navchalni-faily.md), створених заново. Для справжньої папки передайте її шлях: `Get-LargestFile "$HOME\Videos" -Count 3`.

</details>

**Завдання 4.** Напишіть скрипт, який отримує курс долара НБУ ([урок 18](../05-robota-z-danymy/18-json-i-dani-z-internetu.md#2-отримуємо-дані-invoke-restmethod)), а якщо немає інтернету чи сайт недоступний, виводить червоне «Не вдалося отримати курс:» і текст помилки. Перевірте, вимкнувши Wi-Fi. *([урок 24](24-koly-shchos-pishlo-ne-tak.md#4-перехоплюємо-помилку-try-і-catch))*

<details>
<summary>Розв’язок</summary>

```powershell
try {
    $usd = Invoke-RestMethod "https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?valcode=USD&json" -ErrorAction Stop
    "Курс долара: $($usd.rate)"
}
catch {
    Write-Host "Не вдалося отримати курс: $($_.Exception.Message)" -ForegroundColor Red
}
```

</details>

**Завдання 5.** Додайте в профіль функцію `Get-LargestFile` із завдання 3. Відкрийте нове вікно PowerShell і перевірте, що вона працює без повторного оголошення. *([урок 25](25-moduli-ta-profil.md#3-профіль-свої-команди-в-кожному-вікні))*

<details>
<summary>Розв’язок</summary>

```powershell
if (-not (Test-Path $PROFILE)) {
    New-Item -ItemType File -Path $PROFILE -Force | Out-Null
}
notepad $PROFILE
```

Вставте в кінець файлу функцію із завдання 3, збережіть в UTF-8 з BOM, закрийте й знову відкрийте PowerShell і виконайте `Get-LargestFile`.

</details>

---
[← Урок 25](25-moduli-ta-profil.md) · [Зміст курсу](../../README.md) · [Модуль 7. Комп’ютер під контролем →](../07-kompyuter-pid-kontrolem/README.md)
