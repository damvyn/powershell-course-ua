# Урок 26. Програми та служби

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 21](../06-skrypty/21-umovy.md), [урок 22](../06-skrypty/22-tsykly.md)

## Що ви вмітимете після уроку

- знаходити програми, які займають найбільше пам’яті або «зависли»;
- безпечно закривати одну конкретну програму за її номером;
- відкривати з PowerShell програми, файли, папки й посилання;
- перевіряти й перезапускати служби Windows;
- дивитися список установлених програм.

## Ситуація з життя

Комп’ютер раптом почав гальмувати, одна з програм «зависла» і не реагує на клацання, а принтер перестав друкувати: документ стоїть у черзі й не рухається. Зазвичай у таких випадках відкривають Диспетчер завдань і вікно «Служби» та довго шукають потрібний рядок. У цьому уроці ви зробите те саме кількома командами PowerShell, а наприкінці напишете скрипт, який сам знайде «завислі» програми і запропонує їх закрити.

## Пояснення (~15 хв)

### 1. Хто займає пам’ять

`Get-Process` з [уроку 2](../01-znayomstvo/02-pershi-komandy.md#3-хто-зараз-працює-get-process) показує всі запущені програми. Щоб знайти ті, що займають найбільше пам’яті, відсортуйте їх за властивістю `WorkingSet` (пам’ять у байтах) і перетворіть байти на мегабайти обчислюваним стовпцем з [уроку 12](../03-obyekty-ta-konveyer/12-vyvid-i-pidrakhunky.md#5-розмір-у-мегабайтах-обчислюваний-стовпець):

```powershell
Get-Process |
    Sort-Object WorkingSet -Descending |
    Select-Object -First 5 Id, ProcessName, @{ Name = "MemoryMB"; Expression = { [math]::Round($_.WorkingSet / 1MB) } }
```

```text
   Id ProcessName MemoryMB
   -- ----------- --------
 8124 chrome           412
 3260 MsMpEng          298
 6412 explorer         187
 9032 chrome           165
 7716 Telegram         152
```

У вас список буде інший: він залежить від того, що зараз запущено. Зверніть увагу, що `chrome` трапляється двічі. Браузери запускають окремий процес для кожної вкладки, тому однакових назв може бути десятки, а відрізняються вони номером `Id`.

Програма, що «зависла», не відповідає Windows. Це видно у властивості `Responding` («відповідає»): `True` — працює нормально, `False` — не відповідає.

```powershell
Get-Process | Where-Object { $_.Responding -eq $false } | Select-Object Id, ProcessName, MainWindowTitle
```

Якщо все гаразд, команда нічого не виведе. `MainWindowTitle` — заголовок вікна програми. За ним легко зрозуміти, яке саме вікно «зависло», навіть якщо процесів з такою назвою багато.

> [!NOTE]
> `Responding` має сенс лише для програм з вікном. Фонові процеси без вікна завжди мають `True`.

### 2. Закриваємо одну програму за номером

Відкрийте навчальний файл [нотатки](../navchalni-faily.md) у Блокноті (команду `Start-Process` ви детально розберете в наступному розділі):

```powershell
Start-Process "$HOME\PS-Kurs\Lab\Documents\нотатки.txt"
```

Тепер знайдіть процес Блокнота разом із заголовком вікна:

```powershell
Get-Process notepad | Select-Object Id, ProcessName, MainWindowTitle
```

```text
   Id ProcessName MainWindowTitle
   -- ----------- ---------------
11208 notepad     нотатки.txt - Блокнот
```

> [!NOTE]
> У Windows 11 Блокнот відкриває файли у **вкладках**, і всі вкладки (а часто й усі вікна) Блокнота — це один процес. Тоді `MainWindowTitle` показує лише активну вкладку, а `Stop-Process` закриє одразу всі файли. Номер `Id` допомагає саме з програмами, у яких кожне вікно — окремий процес.

У [уроці 4](../01-znayomstvo/04-parametry-ta-psevdonimy.md#6-безпечна-перевірка--whatif-і--confirm) ви зупиняли програму за назвою (`-Name`), і тоді закриваються **всі** процеси з цією назвою. Щоб закрити одне конкретне вікно, використовуйте його номер `Id`. Ваш номер буде іншим, підставте свій.

> [!WARNING]
> `Stop-Process` закриває програму миттєво і не пропонує зберегти зміни. Усе незбережене в цьому вікні пропаде. Завжди спершу перевіряйте команду з `-WhatIf`.

```powershell
Stop-Process -Id 11208 -WhatIf
```

```text
What if: Performing the operation "Stop-Process" on target "notepad (11208)".
```

Якщо в дужках саме та програма, повторіть команду без `-WhatIf`. Вікно Блокнота закриється.

### 3. Відкриваємо програми, файли й посилання: `Start-Process`

У [уроці 2](../01-znayomstvo/02-pershi-komandy.md#4-запуск-програм-з-powershell) ви запускали програми, просто набираючи назву, наприклад `notepad`. `Start-Process` уміє більше: він відкриває будь-що так само, як подвійне клацання в Провіднику.

| Команда | Що відкриється |
|---|---|
| `Start-Process notepad` | Блокнот |
| `Start-Process "$HOME\PS-Kurs\Lab\Documents\нотатки.txt"` | файл у програмі, яка відкриває такі файли (для `.txt` — Блокнот) |
| `Start-Process "$HOME\PS-Kurs\Lab\Downloads"` | папка у Провіднику |
| `Start-Process "https://learn.microsoft.com/powershell/"` | сайт у браузері за замовчуванням |
| `Start-Process powershell -Verb RunAs` | нове вікно PowerShell **від імені адміністратора** |

Останній рядок знадобиться в наступному розділі. `-Verb RunAs` — це те саме, що пункт **Запуск від імені адміністратора** з [уроку 1](../01-znayomstvo/01-shcho-take-powershell.md#5-запуск-від-імені-адміністратора): Windows спершу покаже запит контролю облікових записів.

### 4. Служби Windows

**Служби** — це програми, які працюють у фоні без вікон: друк, оновлення Windows, пошук файлів, антивірус. Їх показує `Get-Service`. Ось три служби, які є на кожному комп’ютері з Windows 10 і 11:

| Назва (`Name`) | Що робить |
|---|---|
| `Spooler` | черга друку: передає документи на принтер |
| `WSearch` | пошук Windows: індексує файли, щоб їх швидко знаходити |
| `wuauserv` | Центр оновлення Windows |

```powershell
Get-Service Spooler, WSearch, wuauserv | Select-Object Name, Status, StartType
```

```text
Name      Status StartType
----      ------ ---------
Spooler  Running Automatic
WSearch  Running Automatic
wuauserv Stopped    Manual
```

- `Status` — стан зараз: `Running` (працює) або `Stopped` (зупинена);
- `StartType` — як служба запускається: `Automatic` (разом з Windows), `Manual` (коли знадобиться), `Disabled` (вимкнена, запустити не можна).

`wuauserv` у стані `Stopped` — це нормально: Windows запускає її сама, коли перевіряє оновлення. У вас стан може бути іншим.

У `Get-Service` є й третій стовпець, `DisplayName`: назва служби так, як вона показана у вікні «Служби». Ця назва перекладена мовою вашої Windows, а `Name` скрізь однакова, англійська. Тому в командах використовуйте саме `Name`.

> [!TIP]
> Звичне вікно «Служби» відкривається командою `services.msc`.

Коли черга друку «застрягла», часто допомагає перезапуск служби `Spooler`. Зупиняти й запускати служби дозволено лише адміністратору.

> [!WARNING]
> Перезапуск служби скасовує те, що вона робила саме зараз. Перезапускайте лише ту службу, яку справді потрібно, і лише у вікні адміністратора, яке одразу після цього закрийте.

У вікні PowerShell від імені адміністратора (`Start-Process powershell -Verb RunAs`) виконайте:

```powershell
Restart-Service Spooler
Get-Service Spooler
```

```text
Status   Name               DisplayName
------   ----               -----------
Running  Spooler            ...
```

`Restart-Service` нічого не виводить, якщо все вдалося, тому другою командою ми перевіряємо стан. Окремо зупинити й запустити службу можна командами `Stop-Service` і `Start-Service`.

### 5. Які програми встановлено

Список програм з вікна **Параметри** → **Програми** Windows зберігає в реєстрі. У [уроці 8](../02-faily-ta-papky/08-dysky-powershell.md#3-реєстр-лише-дивимось) ви вже читали реєстр командою `Get-ItemProperty`. Тут нам знадобляться три розділи, тож зберемо їх у масив ([урок 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#1-масив-кілька-значень-в-одній-змінній)):

```powershell
$uninstallKeys = @(
    "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"
    "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*"
    "HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"
)
Get-ItemProperty $uninstallKeys |
    Where-Object { $_.DisplayName -like "*Edge*" } |
    Select-Object DisplayName, DisplayVersion
```

```text
DisplayName                     DisplayVersion
-----------                     --------------
Microsoft Edge                  143.0.3650.66
Microsoft Edge WebView2 Runtime 143.0.3650.66
```

- перший розділ — звичайні 64-розрядні програми, другий — 32-розрядні, третій — програми, встановлені лише для вашого користувача;
- `DisplayName` — назва програми, `DisplayVersion` — її версія. Номери версій у вас будуть інші.

Щоб побачити всі програми, замініть фільтр на `Where-Object { $_.DisplayName -ne $null }` і додайте `Sort-Object DisplayName`. У реєстрі є службові записи без назви, і цей фільтр їх відкидає.

> [!NOTE]
> Тут ми знову лише **читаємо** реєстр. Видаляти програми треба звичайним способом, через **Параметри** → **Програми**.

## Типові помилки

### ❌ Перезапуск служби у звичайному вікні

```powershell
Restart-Service Spooler
```

```text
Restart-Service : Service 'Print Spooler (Spooler)' cannot be stopped due to the following error: Cannot open Spooler service on computer '.'.
```

На українській Windows у лапках буде українська назва служби, решта тексту така сама.

**Чому:** «Cannot open Spooler service» означає «немає дозволу керувати службою». Звичайне вікно PowerShell може лише дивитися на служби.

### ✅ Правильно

Відкрийте вікно адміністратора і виконайте команду там:

```powershell
Start-Process powershell -Verb RunAs
```

---

### ❌ Служба за українською назвою

```powershell
Get-Service "Друк"
```

```text
Get-Service : Cannot find any service with service name 'Друк'.
```

**Чому:** `Get-Service` без назви параметра шукає за `Name`, а вона завжди англійська.

### ✅ Правильно

Шукайте за `DisplayName` із зірочками:

```powershell
Get-Service -DisplayName "*друк*" | Select-Object Name, Status
```

Так ви дізнаєтеся `Name` служби і далі використовуватимете його. На англійській Windows шукайте `"*print*"`.

---

### ❌ Програма не запущена

```powershell
Get-Process notepad
```

```text
Get-Process : Cannot find a process with the name "notepad". Verify the process name and call the cmdlet again.
```

**Чому:** Блокнот зараз закритий. Для скрипту це незупинна помилка ([урок 24](../06-skrypty/24-koly-shchos-pishlo-ne-tak.md#2-два-види-помилок)): червоний текст з’явиться, а скрипт піде далі.

### ✅ Правильно

У скрипті приховайте помилку і перевірте, чи щось знайшлося ([урок 21](../06-skrypty/21-umovy.md#3-перевіряємо-чи-щось-знайшлося)):

```powershell
$notepad = Get-Process notepad -ErrorAction SilentlyContinue
if ($notepad.Count -eq 0) {
    "Блокнот не запущено"
}
```

## Підсумок

| Що | Як |
|---|---|
| Хто займає пам’ять | `Get-Process \| Sort-Object WorkingSet -Descending \| Select-Object -First 5` |
| Хто «завис» | `Get-Process \| Where-Object { $_.Responding -eq $false }` |
| Закрити одне вікно | `Stop-Process -Id 11208 -WhatIf`, потім без `-WhatIf` |
| Відкрити файл, папку, сайт | `Start-Process "шлях або адреса"` |
| Вікно адміністратора | `Start-Process powershell -Verb RunAs` |
| Стан служби | `Get-Service Spooler \| Select-Object Name, Status, StartType` |
| Перезапустити службу | `Restart-Service Spooler` (лише адміністратор) |
| Встановлені програми | `Get-ItemProperty` з розділами `...\Uninstall\*` |

## Перевір себе (~5 хв)

1. Чим відрізняється `Stop-Process -Name chrome` від `Stop-Process -Id 8124`?
2. Яка властивість показує, що програма «зависла»?
3. Як відкрити з PowerShell папку `Downloads` навчальних файлів у Провіднику?
4. Що означає `StartType` зі значенням `Manual`?
5. Чому `Get-Service "Друк"` не знаходить службу друку?

<details>
<summary>Відповіді</summary>

1. `-Name chrome` закриває всі процеси Chrome, тобто всі вікна й вкладки. `-Id 8124` закриває лише один процес з цим номером.
2. `Responding`: у «завислої» програми вона `False`.
3. `Start-Process "$HOME\PS-Kurs\Lab\Downloads"`.
4. Служба не запускається разом з Windows, а стартує тоді, коли вона комусь знадобиться.
5. Без назви параметра `Get-Service` шукає за `Name`, а вона англійська (`Spooler`). Українська назва — у `DisplayName`: `Get-Service -DisplayName "*друк*"`.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Покажіть п’ять програм, які найбільше навантажували процесор. Властивість `CPU` — скільки секунд процесорного часу програма використала від запуску.

<details>
<summary>Розв’язок</summary>

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Id, ProcessName, CPU
```

</details>

**Завдання 2.** Створіть скрипт `printer-check.ps1`, який перевіряє службу `Spooler`. Якщо вона працює, хай виведе зелене «Служба друку працює», інакше червоне «Служба друку зупинена» і підказку, як її перезапустити.

<details>
<summary>Розв’язок</summary>

```powershell
# Перевірка служби друку
$spooler = Get-Service Spooler

if ($spooler.Status -eq "Running") {
    Write-Host "Служба друку працює" -ForegroundColor Green
} else {
    Write-Host "Служба друку зупинена" -ForegroundColor Red
    "Відкрийте PowerShell від імені адміністратора і виконайте: Restart-Service Spooler"
}
```

`Status` можна порівнювати з текстом `"Running"`: PowerShell сам перетворить текст на потрібне значення.

</details>

**Завдання 3** ⭐. Створіть скрипт `hung-apps.ps1`: він знаходить програми, які не відповідають, і для кожної запитує, чи закрити її. Якщо таких немає, хай виведе «Усі програми відповідають».

<details>
<summary>Розв’язок</summary>

```powershell
# «Завислі» програми
$hung = Get-Process | Where-Object { $_.Responding -eq $false }

if ($hung.Count -eq 0) {
    "Усі програми відповідають"
} else {
    foreach ($process in $hung) {
        $answer = Read-Host "Не відповідає: $($process.ProcessName) «$($process.MainWindowTitle)». Закрити? (так/ні)"
        if ($answer -eq "так") {
            Stop-Process -Id $process.Id
            "Закрито: $($process.ProcessName)"
        }
    }
}
```

Скоріше за все, зараз скрипт виведе «Усі програми відповідають»: навмисно «повісити» програму непросто. Збережіть його і запустіть, коли якась програма справді зависне.

Скрипт питає про кожну програму окремо, тому випадково нічого зайвого не закриє. Це та сама перевірка, що й `-WhatIf`, тільки зручніша для людини.

</details>

## Джерела

- [Get-Process](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-process?view=powershell-5.1)
- [Stop-Process](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/stop-process?view=powershell-5.1)
- [Start-Process](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/start-process?view=powershell-5.1)
- [Get-Service](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-service?view=powershell-5.1)
- [Restart-Service](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/restart-service?view=powershell-5.1)
- [Process.Responding](https://learn.microsoft.com/dotnet/api/system.diagnostics.process.responding)
- [Working with software installations](https://learn.microsoft.com/powershell/scripting/samples/working-with-software-installations?view=powershell-5.1)

---
[← Урок 25](../06-skrypty/25-moduli-ta-profil.md) · [Зміст курсу](../../README.md) · [Урок 27. Інформація про комп’ютер →](27-informatsiya-pro-kompyuter.md)
