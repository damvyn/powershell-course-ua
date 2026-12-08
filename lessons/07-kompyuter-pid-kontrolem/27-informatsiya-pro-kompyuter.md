# Урок 27. Інформація про комп’ютер (CIM)

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md), [урок 21](../06-skrypty/21-umovy.md)

## Що ви вмітимете після уроку

- дізнаватися модель, серійний номер, процесор і обсяг пам’яті комп’ютера;
- перевіряти версію Windows і час останнього перезавантаження;
- бачити розмір і вільне місце всіх дисків;
- збирати все це в один «паспорт комп’ютера» і зберігати його у файл.

## Ситуація з життя

Ноутбук почав гальмувати, і ви телефонуєте в сервісний центр. Там одразу питають: яка модель і серійний номер, скільки оперативної пам’яті, яка версія Windows, коли ви востаннє перезавантажували комп’ютер і скільки вільного місця на диску. Шукати це по різних вікнах Windows довго, а серійний номер узагалі написаний дрібним шрифтом на днищі ноутбука. PowerShell збере всі відповіді за кілька секунд, а наприкінці уроку ви складете з них «паспорт комп’ютера», який можна просто переслати майстрові.

## Пояснення (~15 хв)

### 1. Що таке CIM

Windows веде внутрішній довідник про себе й «залізо»: процесор, пам’ять, диски, батарею, встановлену систему. Він складається з **класів**: кожен клас описує один вид пристрою чи частину системи. Назви потрібних нам класів починаються з `Win32_`, наприклад `Win32_OperatingSystem` (операційна система) чи `Win32_LogicalDisk` (диски).

Читає цей довідник команда `Get-CimInstance` (CIM — назва стандарту, за яким побудовано довідник). Для всього, що є в цьому уроці, права адміністратора **не потрібні**.

### 2. Windows і перезавантаження: `Win32_OperatingSystem`

```powershell
Get-CimInstance Win32_OperatingSystem
```

```text
SystemDirectory     Organization BuildNumber RegisteredUser SerialNumber            Version
---------------     ------------ ----------- -------------- ------------            -------
C:\WINDOWS\system32              26200       Andrii         00330-80000-00000-AA123 10.0.26200
```

Як і в усіх командах, на екрані лише кілька властивостей. Решту беремо самі. Збережіть об’єкт у змінну, щоб не звертатися до довідника щоразу:

```powershell
$os = Get-CimInstance Win32_OperatingSystem
$os | Select-Object Caption, Version, LastBootUpTime
```

```text
Caption                  Version    LastBootUpTime
-------                  -------    --------------
Microsoft Windows 11 Pro 10.0.26200 01.12.2026 8:15:42
```

- `Caption` — назва системи. У вас може бути `Home` замість `Pro` або `Windows 10`;
- `Version` — номер версії. Не дивуйтеся, що й у Windows 11 він починається з `10.0`: Windows 11 відрізняють за номером збірки, він від `22000` і вище. Ваш номер збірки, найімовірніше, буде іншим: він змінюється з великими оновленнями;
- `LastBootUpTime` — коли комп’ютер востаннє запускався.

Скільки комп’ютер працює без перезавантаження? Відніміть цю дату від поточної, як у [уроці 14](../04-zminni-ta-typy-danykh/14-chysla-daty-tak-ni.md#3-дати):

```powershell
$uptime = (Get-Date) - $os.LastBootUpTime
"Без перезавантаження: $($uptime.Days) дн. $($uptime.Hours) год."
```

```text
Без перезавантаження: 6 дн. 4 год.
```

> [!NOTE]
> Якщо ви щовечора вимикаєте комп’ютер, а тут бачите кілька днів, це не помилка. У Windows 10 і 11 за замовчуванням увімкнено **швидкий запуск**: під час **Завершення роботи** система не вимикається повністю, а «засинає». Повністю перезапускає Windows лише пункт **Перезавантаження**. Саме тому в сервісі часто радять почати з перезавантаження.

### 3. Пам’ять і модель: `Win32_ComputerSystem`, `Win32_BIOS`, `Win32_Processor`

Модель, виробник і загальний обсяг оперативної пам’яті:

```powershell
$pc = Get-CimInstance Win32_ComputerSystem
$pc | Select-Object Manufacturer, Model, @{ Name = "MemoryGB"; Expression = { [math]::Round($_.TotalPhysicalMemory / 1GB) } }
```

```text
Manufacturer Model            MemoryGB
------------ -----            --------
HP           HP ProBook 450 G9      16
```

Серійний номер записаний у вбудованій програмі материнської плати (BIOS), тому він у класі `Win32_BIOS`. Процесор — у `Win32_Processor`:

```powershell
(Get-CimInstance Win32_BIOS).SerialNumber
(Get-CimInstance Win32_Processor).Name
```

```text
5CD2345XYZ
12th Gen Intel(R) Core(TM) i5-1235U
```

На комп’ютерах, які складали самостійно, замість серійного номера часто стоїть `Default string` або `To be filled by O.E.M.`: виробник материнської плати просто не заповнив це поле.

А скільки пам’яті вільно зараз? Це властивість `FreePhysicalMemory` у `$os`. Увага: вона, як і `TotalVisibleMemorySize`, у **кілобайтах**, а не в байтах. Щоб отримати гігабайти, ділимо на `1MB` (у гігабайті 1024 × 1024 кілобайти):

```powershell
$freeGB  = [math]::Round($os.FreePhysicalMemory / 1MB, 1)
$totalGB = [math]::Round($os.TotalVisibleMemorySize / 1MB, 1)
"Вільно пам’яті: $freeGB ГБ з $totalGB ГБ"
```

```text
Вільно пам’яті: 5.2 ГБ з 15.7 ГБ
```

`15.7` замість `16`, бо частину пам’яті забирає вбудована відеокарта.

> [!NOTE]
> Чому тут крапка, а не кома, як у таблицях? Коли число вставлено в текст у подвійних лапках, PowerShell завжди пише його з **крапкою**, незалежно від регіонального формату Windows ([урок 14](../04-zminni-ta-typy-danykh/14-chysla-daty-tak-ni.md#3-дати)). Так текст однаковий на будь-якому комп’ютері. Число, виведене окремо (`$freeGB`) або в таблиці, показується за регіональним форматом: `5,2`.

### 4. Диски: `Win32_LogicalDisk`

`Get-PSDrive` з [уроку 8](../02-faily-ta-papky/08-dysky-powershell.md#1-які-диски-бачить-powershell-get-psdrive) показує вільне місце, але не загальний розмір диска. `Win32_LogicalDisk` показує обидва. Параметр `-Filter` відбирає лише потрібні диски: `DriveType=3` — це звичайні жорсткі диски й SSD усередині комп’ютера, без флешок і DVD.

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID,
        @{ Name = "SizeGB"; Expression = { [math]::Round($_.Size / 1GB, 1) } },
        @{ Name = "FreeGB"; Expression = { [math]::Round($_.FreeSpace / 1GB, 1) } }
```

```text
DeviceID SizeGB FreeGB
-------- ------ ------
C:        237,5   18,7
```

Тут розміри вже в байтах, тому ділимо на `1GB`, як зазвичай.

Щоб узяти один конкретний диск, порівняйте `DeviceID`. Значення пишеться в **одинарних** лапках усередині подвійних:

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
```

### 5. «Паспорт комп’ютера»

Зберемо все в один об’єкт ([урок 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#4-власний-обєкт-pscustomobject)):

```powershell
$os   = Get-CimInstance Win32_OperatingSystem
$pc   = Get-CimInstance Win32_ComputerSystem
$disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"

$passport = [PSCustomObject]@{
    Manufacturer = $pc.Manufacturer
    Model        = $pc.Model
    SerialNumber = (Get-CimInstance Win32_BIOS).SerialNumber
    Processor    = (Get-CimInstance Win32_Processor).Name
    MemoryGB     = [math]::Round($pc.TotalPhysicalMemory / 1GB)
    Windows      = $os.Caption
    Build        = $os.BuildNumber
    LastBoot     = $os.LastBootUpTime
    FreeOnC_GB   = [math]::Round($disk.FreeSpace / 1GB, 1)
}
$passport
```

```text
Manufacturer : HP
Model        : HP ProBook 450 G9
SerialNumber : 5CD2345XYZ
Processor    : 12th Gen Intel(R) Core(TM) i5-1235U
MemoryGB     : 16
Windows      : Microsoft Windows 11 Pro
Build        : 26200
LastBoot     : 01.12.2026 8:15:42
FreeOnC_GB   : 18,7
```

Властивостей більше чотирьох, тому PowerShell сам показує об’єкт списком. Збережіть паспорт у файл і відкрийте його:

```powershell
$passport | Out-File "$HOME\PS-Kurs\паспорт.txt"
notepad "$HOME\PS-Kurs\паспорт.txt"
```

Цей текст можна скопіювати в лист чи месенджер.

> [!TIP]
> Є і готова команда `Get-ComputerInfo` (у Windows PowerShell 5.1 і в PowerShell 7), яка збирає сотні властивостей одразу. Але вона працює повільно, а більшість її рядків звичайному користувачеві не потрібні. Свій паспорт швидший і містить лише потрібне.

## Типові помилки

### ❌ Одруківка в назві класу

```powershell
Get-CimInstance Win32_OperatingSytem
```

```text
Get-CimInstance : Invalid class
```

**Чому:** «Invalid class» — «немає такого класу». У назві пропущено літеру: `Sytem` замість `System`.

### ✅ Правильно

Набирайте назву класу частково і натискайте **Tab**: PowerShell доповнить її так само, як назви команд.

```powershell
Get-CimInstance Win32_OperatingSystem
```

---

### ❌ Пам’ять «0 ГБ»

```powershell
[math]::Round($os.FreePhysicalMemory / 1GB, 1)
```

```text
0
```

**Чому:** `FreePhysicalMemory` вже в кілобайтах. Поділивши кілобайти на `1GB`, ви отримали терабайти.

### ✅ Правильно

```powershell
[math]::Round($os.FreePhysicalMemory / 1MB, 1)
```

---

### ❌ Фільтр без лапок навколо значення

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DeviceID=C:"
```

```text
Get-CimInstance : Invalid query
```

**Чому:** у фільтрі текстове значення має бути в одинарних лапках. Без них довідник не розуміє запит. Числа, як у `DriveType=3`, лапок не потребують.

### ✅ Правильно

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
```

---

### ❌ Стара команда `Get-WmiObject` з порад в інтернеті

```powershell
Get-WmiObject Win32_OperatingSystem
```

**Що сталося:** у Windows PowerShell 5.1 команда працює. У PowerShell 7 на Windows вона теж спрацює, але помітно повільніше, а на Linux чи macOS — повідомить, що такої команди немає.

**Чому:** `Get-WmiObject` — старша команда, яку ви часто побачите в порадах з інтернету. З PowerShell 7 її прибрали. На Windows PowerShell 7 тихо запускає для неї у фоні Windows PowerShell 5.1 (це називається *режим сумісності*) і передає звідти результат. Тому вона працює повільніше, а отримані об’єкти — лише копії, у яких немає методів.

### ✅ Правильно

Замініть `Get-WmiObject` на `Get-CimInstance`: назва класу та сама, і така команда швидко й однаково працює в обох версіях.

```powershell
Get-CimInstance Win32_OperatingSystem
```

## Підсумок

| Що дізнатися | Клас і властивість |
|---|---|
| Версія Windows | `Win32_OperatingSystem`: `Caption`, `Version`, `BuildNumber` |
| Останнє перезавантаження | `Win32_OperatingSystem`: `LastBootUpTime` |
| Вільна пам’ять (у КБ) | `Win32_OperatingSystem`: `FreePhysicalMemory` |
| Виробник, модель, уся пам’ять | `Win32_ComputerSystem`: `Manufacturer`, `Model`, `TotalPhysicalMemory` |
| Серійний номер | `Win32_BIOS`: `SerialNumber` |
| Процесор | `Win32_Processor`: `Name` |
| Диски | `Win32_LogicalDisk -Filter "DriveType=3"`: `DeviceID`, `Size`, `FreeSpace` |

## Перевір себе (~5 хв)

1. Яким класом дізнатися модель комп’ютера, а яким — серійний номер?
2. Чому `FreePhysicalMemory` ділимо на `1MB`, щоб отримати гігабайти?
3. Ви щовечора вимикаєте комп’ютер, а `LastBootUpTime` показує дату тижневої давнини. Чому?
4. Що відбирає фільтр `"DriveType=3"`?
5. Ви знайшли в інтернеті команду з `Get-WmiObject`. На що її краще замінити і чому?

<details>
<summary>Відповіді</summary>

1. Модель — `Win32_ComputerSystem` (`Model`), серійний номер — `Win32_BIOS` (`SerialNumber`).
2. Вона в кілобайтах, а в гігабайті 1024 × 1024 = `1MB` кілобайтів.
3. Через швидкий запуск: **Завершення роботи** не перезапускає Windows повністю, це робить лише **Перезавантаження**.
4. Внутрішні жорсткі диски й SSD, без флешок і DVD.
5. На `Get-CimInstance` з тією самою назвою класу. `Get-WmiObject` прибрали з PowerShell 7: на Windows він там працює лише через повільний режим сумісності, а на інших системах його немає.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Виведіть, скільки повних годин минуло від останнього запуску Windows.

<details>
<summary>Розв’язок</summary>

```powershell
$os = Get-CimInstance Win32_OperatingSystem
$uptime = (Get-Date) - $os.LastBootUpTime
[math]::Floor($uptime.TotalHours)
```

`TotalHours` — увесь проміжок у годинах з дробовою частиною, а `[math]::Floor` відкидає дробову частину. `$uptime.Hours` не підійде: це лише години понад цілі дні, від 0 до 23.

</details>

**Завдання 2.** Напишіть скрипт `battery.ps1`, який показує заряд батареї у відсотках (клас `Win32_Battery`, властивість `EstimatedChargeRemaining`). На стаціонарному комп’ютері батареї немає, і `Get-CimInstance` нічого не поверне: тоді скрипт має вивести «Батареї немає».

<details>
<summary>Розв’язок</summary>

```powershell
# Заряд батареї
$battery = Get-CimInstance Win32_Battery

if (-not $battery) {
    "Батареї немає"
} elseif ($battery.EstimatedChargeRemaining -lt 20) {
    Write-Host "Заряд: $($battery.EstimatedChargeRemaining) %. Підключіть зарядку!" -ForegroundColor Red
} else {
    "Заряд: $($battery.EstimatedChargeRemaining) %"
}
```

Порожній результат — не помилка: просто пристроїв цього виду на комп’ютері немає. `-not $battery` означає «якщо в змінній нічого немає». Перевірка `$battery.Count -eq 0` тут не підійде: у Windows PowerShell 5.1 в одного об’єкта `Get-CimInstance` немає властивості `Count`, і скрипт працював би лише випадково.

</details>

**Завдання 3** ⭐. Створіть скрипт `pc-passport.ps1` з паспортом із розділу 5, але додайте у паспорт вільну оперативну пам’ять у ГБ, а файл зберігайте в папку `$HOME\PS-Kurs` з датою в назві: `паспорт-2026-12-07.txt`.

<details>
<summary>Розв’язок</summary>

```powershell
# Паспорт комп’ютера
$os   = Get-CimInstance Win32_OperatingSystem
$pc   = Get-CimInstance Win32_ComputerSystem
$disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"

$passport = [PSCustomObject]@{
    Manufacturer = $pc.Manufacturer
    Model        = $pc.Model
    SerialNumber = (Get-CimInstance Win32_BIOS).SerialNumber
    Processor    = (Get-CimInstance Win32_Processor).Name
    MemoryGB     = [math]::Round($pc.TotalPhysicalMemory / 1GB)
    FreeMemoryGB = [math]::Round($os.FreePhysicalMemory / 1MB, 1)
    Windows      = $os.Caption
    Build        = $os.BuildNumber
    LastBoot     = $os.LastBootUpTime
    FreeOnC_GB   = [math]::Round($disk.FreeSpace / 1GB, 1)
}

$file = "$HOME\PS-Kurs\паспорт-$(Get-Date -Format 'yyyy-MM-dd').txt"
$passport | Out-File $file
"Збережено: $file"
```

`$( ... )` усередині тексту в подвійних лапках вставляє результат команди ([урок 15](../04-zminni-ta-typy-danykh/15-ryadky.md#2-властивості-в-тексті--)).

</details>

## Джерела

- [Get-CimInstance](https://learn.microsoft.com/powershell/module/cimcmdlets/get-ciminstance?view=powershell-5.1)
- [Win32_OperatingSystem](https://learn.microsoft.com/windows/win32/cimwin32prov/win32-operatingsystem)
- [Win32_ComputerSystem](https://learn.microsoft.com/windows/win32/cimwin32prov/win32-computersystem)
- [Win32_LogicalDisk](https://learn.microsoft.com/windows/win32/cimwin32prov/win32-logicaldisk)
- [Win32_BIOS](https://learn.microsoft.com/windows/win32/cimwin32prov/win32-bios)
- [Win32_Battery](https://learn.microsoft.com/windows/win32/cimwin32prov/win32-battery)
- [Differences between Windows PowerShell 5.1 and PowerShell 7.x](https://learn.microsoft.com/powershell/scripting/whats-new/differences-from-windows-powershell)
- [about_Windows_PowerShell_Compatibility](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_windows_powershell_compatibility)

---
[← Урок 26](26-prohramy-ta-sluzhby.md) · [Зміст курсу](../../README.md) · [Урок 28. Мережа та інтернет →](28-merezha-ta-internet.md)
