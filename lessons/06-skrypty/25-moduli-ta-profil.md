# Урок 25. Модулі та профіль

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 24](24-koly-shchos-pishlo-ne-tak.md)

## Що ви вмітимете після уроку

- розуміти, що таке модуль і звідки беруться команди PowerShell;
- знаходити й встановлювати модулі з PowerShell Gallery;
- створювати свій профіль, щоб улюблені функції й змінні були доступні в кожному вікні.

## Ситуація з життя

Ви написали корисну функцію `Get-FolderSize` в [уроці 23](23-vlasni-funktsii.md#4-повертаємо-обєкт-а-не-текст), але після кожного перезапуску PowerShell її доводиться оголошувати знову, як і змінні ([урок 13](../04-zminni-ta-typy-danykh/13-zminni.md#5-скільки-живе-змінна)). А ще в [уроці 17](../05-robota-z-danymy/17-csv-ta-excel.md#6-а-як-щодо-файлів-excel-xlsx) ви дізналися, що стандартні команди не вміють працювати з `.xlsx`, хоча зберегти таблицю витрат одразу у файл Excel було б зручно. Обидві задачі розв’язуються в цьому уроці: готові команди беруть з **модулів**, а свої — записують у **профіль**.

## Пояснення (~15 хв)

### 1. Що таке модуль

**Модуль** — це набір команд, зібраних разом. Усі команди, якими ви користувалися, теж живуть у модулях. Подивитися, з якого модуля команда, можна через `Get-Command` ([урок 3](../01-znayomstvo/03-poshuk-komand.md#1-шукаємо-команду-get-command)):

```powershell
Get-Command Compress-Archive
```

```text
CommandType     Name                Version    Source
-----------     ----                -------    ------
Function        Compress-Archive    1.0.1.0    Microsoft.PowerShell.Archive
```

Стовпець `Source` — назва модуля. Усі модулі, встановлені на комп’ютері:

```powershell
Get-Module -ListAvailable
```

Модуль, який **уже встановлено** на комп’ютері (він є в списку `Get-Module -ListAvailable`), окремо підключати не треба: коли ви вперше викликаєте його команду, PowerShell сам знаходить цей модуль серед установлених і підключає його до поточного вікна. З інтернету при цьому нічого не завантажується. Модуль, якого на комп’ютері немає, спершу треба встановити, як показано в наступному розділі.

### 2. PowerShell Gallery: модулі з інтернету

Крім модулів, що постачаються з Windows, є **PowerShell Gallery** ([powershellgallery.com](https://www.powershellgallery.com)) — безкоштовне сховище модулів від Microsoft і від інших авторів. Знайдемо там модуль для роботи з Excel:

```powershell
Find-Module ImportExcel
```

```text
Version    Name           Repository   Description
-------    ----           ----------   -----------
7.8.10     ImportExcel    PSGallery    PowerShell module to import/export Excel spreadsheets, without Excel...
```

Номер версії у вас може бути новішим.

> [!WARNING]
> Модуль з PowerShell Gallery — це чужий код, який виконуватиметься з вашими правами. Встановлюйте лише відомі модулі. Перед встановленням відкрийте сторінку модуля на [powershellgallery.com](https://www.powershellgallery.com): у популярних модулів мільйони завантажень, зрозумілий опис і посилання на сайт проєкту. `ImportExcel` — один з найпопулярніших модулів галереї.

Встановлюємо модуль лише для себе, без прав адміністратора:

```powershell
Install-Module ImportExcel -Scope CurrentUser
```

У Windows PowerShell 5.1 першого разу ви, найімовірніше, побачите два запитання:

1. **NuGet provider is required to continue** — PowerShell просить встановити невеликий компонент, потрібний для завантаження модулів. Введіть `Y` і натисніть **Enter**. Це трапляється лише раз.
2. **Untrusted repository … Are you sure you want to install the modules from 'PSGallery'?** — PowerShell попереджає, що галерея не позначена як довірена. Якщо ви впевнені в модулі, введіть `Y`.

Після встановлення команди модуля доступні одразу. Збережемо навчальну таблицю витрат з [уроку 17](../05-robota-z-danymy/17-csv-ta-excel.md#2-читаємо-таблицю-import-csv) у справжній файл Excel:

```powershell
Import-Csv "$HOME\PS-Kurs\Lab\Documents\Фінанси\витрати.csv" | Export-Excel "$HOME\PS-Kurs\витрати.xlsx" -AutoSize -Show
```

- `-AutoSize` підганяє ширину стовпців під вміст;
- `-Show` одразу відкриває файл в Excel.

Excel для створення файлу не потрібен. А прочитати `.xlsx` назад можна командою `Import-Excel "$HOME\PS-Kurs\витрати.xlsx"`.

Модулі з галереї час від часу оновлюються. Оновити встановлений: `Update-Module ImportExcel`. Видалити: `Uninstall-Module ImportExcel`.

> **PowerShell 7.4 і новіші:** поруч зі старими командами є нові з модуля PSResourceGet: `Install-PSResource ImportExcel`, `Update-PSResource`, `Uninstall-PSResource`. Вони встановлюють модулі лише для вас, без прав адміністратора. Старі команди з цього уроку теж працюють, тож у статтях ви побачите обидва варіанти.

### 3. Профіль: свої команди в кожному вікні

**Профіль** — це звичайний скрипт, який PowerShell автоматично запускає щоразу, коли відкривається вікно. Усе, що в ньому оголошено, буде доступне одразу.

Шлях до профілю зберігається в готовій змінній `$PROFILE`:

```powershell
$PROFILE
```

```text
C:\Users\Andrii\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
```

Самого файлу спочатку немає. Перевірте:

```powershell
Test-Path $PROFILE
```

```text
False
```

Створіть його. `-Force` створить і папку `WindowsPowerShell`, якщо її немає ([урок 6](../02-faily-ta-papky/06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#1-створюємо-new-item)):

```powershell
New-Item -ItemType File -Path $PROFILE -Force
```

> [!IMPORTANT]
> Профіль — це скрипт. Він запуститься, лише якщо дозволено запуск скриптів (`RemoteSigned`, [урок 20](20-pershyi-skrypt.md#3-запускаємо-скрипт)), і зберігати його треба в кодуванні **UTF-8 з BOM** ([урок 20](20-pershyi-skrypt.md#2-пишемо-скрипт-у-блокноті)), інакше українські літери зламаються.

Відкрийте профіль у Блокноті:

```powershell
notepad $PROFILE
```

Запишіть у нього те, що хочете мати завжди. Наприклад, змінні й функцію з попередніх уроків:

```powershell
# Мій профіль PowerShell

# Змінні, якими я часто користуюся
$downloads = "$HOME\Downloads"
$kurs      = "$HOME\PS-Kurs"
$lab       = "$HOME\PS-Kurs\Lab"

# Розмір папки
function Get-FolderSize {
    param(
        [string]$Path = "$HOME\Downloads"
    )
    $files = Get-ChildItem $Path -File -Recurse -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        Folder = $Path
        Files  = $files.Count
        SizeMB = [math]::Round(($files | Measure-Object Length -Sum).Sum / 1MB, 1)
    }
}
```

Функцію взято з [уроку 23](23-vlasni-funktsii.md#4-повертаємо-обєкт-а-не-текст), лише за замовчуванням вона тепер рахує справжні «Завантаження».

Збережіть: **Файл** → **Зберегти як** → **Кодування: UTF-8 з BOM** → **Зберегти**. Закрийте PowerShell і відкрийте знову. Тепер одразу працює:

```powershell
Get-FolderSize $lab
```

```text
Folder                      Files SizeMB
------                      ----- ------
C:\Users\Andrii\PS-Kurs\Lab    41  268,6
```

Якщо ви вже розкладали чи видаляли навчальні файли, числа будуть іншими.

> [!NOTE]
> - Якщо «Документи» синхронізуються з OneDrive, профіль лежить у папці OneDrive. Шлях завжди показує `$PROFILE`.
> - У PowerShell ISE свій профіль (`Microsoft.PowerShellISE_profile.ps1`), а в PowerShell 7 — свій, у папці `Documents\PowerShell`. Щоб одні налаштування працювали і в консолі, і в ISE Windows PowerShell 5.1, запишіть їх у `$PROFILE.CurrentUserAllHosts`.

> [!TIP]
> Не перетворюйте профіль на смітник: кожен рядок у ньому виконується під час кожного запуску PowerShell і уповільнює відкриття вікна. Записуйте туди лише те, чим справді користуєтеся щодня.

## Типові помилки

### ❌ Встановлення без `-Scope CurrentUser`

```powershell
Install-Module ImportExcel
```

```text
Install-Module : Administrator rights are required to install modules in 'C:\Program Files\WindowsPowerShell\Modules'.
Log on to the computer with an account that has Administrator rights, and then try again, or install
'C:\Users\Andrii\Documents\WindowsPowerShell\Modules' by adding "-Scope CurrentUser" to your command. You can also try
running the Windows PowerShell session with elevated rights (Run as Administrator).
```

**Чому:** у Windows PowerShell 5.1 `Install-Module` за замовчуванням встановлює модуль для всіх користувачів комп’ютера, а для цього потрібні права адміністратора.

### ✅ Правильно

```powershell
Install-Module ImportExcel -Scope CurrentUser
```

---

### ❌ PowerShell не може зв’язатися з галереєю

```text
WARNING: Unable to resolve package source 'https://www.powershellgallery.com/api/v2'.
```

**Чому:** на деяких старіших Windows PowerShell 5.1 за замовчуванням використовує застарілий спосіб шифрування з’єднання, який PowerShell Gallery більше не приймає. Інша можлива причина — немає інтернету.

### ✅ Правильно

Перевірте, чи відкривається [powershellgallery.com](https://www.powershellgallery.com) у браузері. Якщо так, увімкніть сучасне шифрування (TLS 1.2) для поточного вікна і повторіть встановлення:

```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Install-Module ImportExcel -Scope CurrentUser
```

---

### ❌ Червоне повідомлення під час відкриття PowerShell

Після створення профілю кожне нове вікно починається з:

```text
. : File C:\Users\Andrii\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1 cannot be loaded because running
scripts is disabled on this system. For more information, see about_Execution_Policies at
https:/go.microsoft.com/fwlink/?LinkID=135170.
```

**Чому:** профіль — це скрипт, а запуск скриптів заборонено політикою `Restricted`.

### ✅ Правильно

Дозвольте свої скрипти, як в [уроці 20](20-pershyi-skrypt.md#3-запускаємо-скрипт), і відкрийте PowerShell знову:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

### ❌ Змінили профіль, а нічого не змінилося

Ви додали в профіль нову функцію, зберегли файл, але в поточному вікні її немає.

**Чому:** профіль виконується лише під час **відкриття** вікна.

### ✅ Правильно

Відкрийте нове вікно PowerShell або виконайте профіль у поточному вікні:

```powershell
. $PROFILE
```

Крапка з пробілом на початку означає «виконай скрипт **у поточному вікні**», тож усе, що він оголошує, залишиться доступним після його завершення. Без крапки змінні й функції скрипту зникають, щойно він закінчує роботу.

## Підсумок

| Що | Як |
|---|---|
| З якого модуля команда | `Get-Command назва` (стовпець `Source`) |
| Встановлені модулі | `Get-Module -ListAvailable` |
| Знайти в PowerShell Gallery | `Find-Module назва` |
| Встановити для себе | `Install-Module назва -Scope CurrentUser` |
| Оновити / видалити | `Update-Module назва` / `Uninstall-Module назва` |
| Шлях до профілю | `$PROFILE` |
| Створити профіль | `New-Item -ItemType File -Path $PROFILE -Force` |
| Редагувати профіль | `notepad $PROFILE` |
| Застосувати зміни без перезапуску | `. $PROFILE` |

## Перевір себе (~5 хв)

1. Чи треба підключати встановлений модуль перед тим, як викликати його команду? А модуль, якого на комп’ютері немає?
2. Навіщо `-Scope CurrentUser` в `Install-Module`?
3. Що таке профіль і коли він виконується?
4. Чому профіль може не запуститися на новому комп’ютері?
5. Що робить `. $PROFILE`?

<details>
<summary>Відповіді</summary>

1. Встановлений модуль підключати не треба: PowerShell підключає його автоматично під час першого виклику його команди. Модуль, якого на комп’ютері немає, PowerShell сам не завантажить: його спершу треба встановити (`Install-Module`).
2. Щоб встановити модуль лише для себе, без прав адміністратора.
3. Скрипт, який PowerShell запускає щоразу під час відкриття вікна.
4. За замовчуванням запуск скриптів заборонено політикою `Restricted`. Треба `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`.
5. Виконує профіль у поточному вікні, щоб зміни запрацювали без перезапуску.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Дізнайтеся, з якого модуля команди `Get-ChildItem` і `Invoke-RestMethod`, і скільки всього команд у модулі `Microsoft.PowerShell.Archive`.

<details>
<summary>Розв’язок</summary>

```powershell
Get-Command Get-ChildItem, Invoke-RestMethod
(Get-Command -Module Microsoft.PowerShell.Archive).Count
```

</details>

**Завдання 2.** Встановіть `ImportExcel` і збережіть у файл `процеси.xlsx` десять процесів, що займають найбільше пам’яті, з назвою і пам’яттю в МБ. Хай файл одразу відкриється.

<details>
<summary>Розв’язок</summary>

```powershell
Install-Module ImportExcel -Scope CurrentUser
Get-Process |
    Sort-Object WorkingSet -Descending |
    Select-Object -First 10 Name, @{ Name = "MemoryMB"; Expression = { [math]::Round($_.WorkingSet / 1MB) } } |
    Export-Excel "$HOME\PS-Kurs\процеси.xlsx" -AutoSize -Show
```

На відміну від CSV ([урок 17](../05-robota-z-danymy/17-csv-ta-excel.md#4-зберігаємо-підсумок-для-excel-export-csv)), тут не треба думати про кодування і розділювач: `.xlsx` Excel відкриває завжди правильно.

</details>

**Завдання 3** ⭐. Створіть профіль, у якому є змінна `$scripts` зі шляхом до папки `PS-Kurs\Scripts` і функція `Show-FreeSpace`, яка виводить вільне місце на диску C кольором залежно від кількості, як в [уроці 21](21-umovy.md#2-інакше-else-і-elseif). Перевірте, що після перезапуску PowerShell обидві працюють.

<details>
<summary>Розв’язок</summary>

Додайте в `notepad $PROFILE` і збережіть в UTF-8 з BOM:

```powershell
$scripts = "$HOME\PS-Kurs\Scripts"

function Show-FreeSpace {
    $freeGB = [math]::Round((Get-PSDrive C).Free / 1GB, 1)
    if ($freeGB -lt 10) {
        Write-Host "Терміново! Вільно лише $freeGB ГБ." -ForegroundColor Red
    } elseif ($freeGB -lt 20) {
        Write-Host "Мало місця: $freeGB ГБ." -ForegroundColor Yellow
    } else {
        Write-Host "Усе гаразд, вільно $freeGB ГБ." -ForegroundColor Green
    }
}
```

Після перезапуску:

```powershell
Set-Location $scripts
Show-FreeSpace
```

Якщо хочете бачити вільне місце щоразу під час відкриття PowerShell, допишіть у кінець профілю рядок `Show-FreeSpace`.

</details>

## Джерела

- [about_Modules](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_modules?view=powershell-5.1)
- [Install-Module](https://learn.microsoft.com/powershell/module/powershellget/install-module?view=powershellget-2.x)
- [Get started with the PowerShell Gallery](https://learn.microsoft.com/powershell/gallery/getting-started)
- [about_Profiles](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_profiles?view=powershell-5.1)
- [Customizing your shell environment](https://learn.microsoft.com/powershell/scripting/learn/shell/creating-profiles)
- [about_Scripts — dot sourcing](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_scripts?view=powershell-5.1)
- [ImportExcel на PowerShell Gallery](https://www.powershellgallery.com/packages/ImportExcel)

---
[← Урок 24](24-koly-shchos-pishlo-ne-tak.md) · [Зміст курсу](../../README.md) · [Тест модуля 6 →](README.md#підсумковий-тест-модуля-6)
