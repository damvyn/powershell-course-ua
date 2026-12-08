# Модуль 7. Комп’ютер під контролем

У цьому модулі PowerShell стане вашим інструментом обслуговування комп’ютера: ви знайдете й закриєте програму, що «зависла», перезапустите службу друку, складете «паспорт комп’ютера» для сервісного центру, з’ясуєте, де саме зник інтернет, і доручите Windows запускати ваші скрипти за розкладом.

| Урок | Тема | Час |
|---|---|---|
| [26](26-prohramy-ta-sluzhby.md) | Програми та служби | ~30 хв |
| [27](27-informatsiya-pro-kompyuter.md) | Інформація про комп’ютер (CIM) | ~30 хв |
| [28](28-merezha-ta-internet.md) | Мережа та інтернет | ~30 хв |
| [29](29-zapusk-za-rozkladom.md) | Запуск за розкладом | ~30 хв |
| [Тест](#підсумковий-тест-модуля-7) | 5 питань і 5 практичних завдань | ~25 хв |

## Підсумковий тест модуля 7

Спершу виконайте все самостійно і лише потім розгортайте відповіді. Якщо помилилися, поверніться до уроку, вказаного в дужках.

### Питання

**1.** У вас відкрито три вікна Блокнота, і «зависло» лише одне. Як закрити саме його, не чіпаючи інших? *([урок 26](26-prohramy-ta-sluzhby.md#2-закриваємо-одну-програму-за-номером))*

**2.** Команда `Restart-Service Spooler` завершилася повідомленням «cannot be stopped due to the following error: Cannot open Spooler service on computer '.'». Що це означає і що зробити? *([урок 26](26-prohramy-ta-sluzhby.md#-перезапуск-служби-у-звичайному-вікні))*

**3.** Чому `[math]::Round($os.FreePhysicalMemory / 1GB, 1)` завжди дає `0`? *([урок 27](27-informatsiya-pro-kompyuter.md#-память-0-гб))*

**4.** Роутер відповідає на `Test-Connection`, а `8.8.8.8` — ні. Де, найімовірніше, проблема і що робити? *([урок 28](28-merezha-ta-internet.md#3-хто-відповідає-test-connection))*

**5.** Ви зареєстрували завдання на ноутбуці без налаштувань, а через кілька днів `LastTaskResult` усе ще `267011`. Чому? *([урок 29](29-zapusk-za-rozkladom.md#-завдання-на-ноутбуці-не-запускається))*

<details>
<summary>Відповіді на питання</summary>

1. Знайти його номер за заголовком вікна (`Get-Process notepad | Select-Object Id, MainWindowTitle`) або за `Responding`, а потім `Stop-Process -Id номер -WhatIf` і, якщо все правильно, без `-WhatIf`. Якщо у Windows 11 `-WhatIf` показує лише один процес Блокнота на всі вікна, окремо закрити не вийде: збережіть потрібне в інших вікнах, а потім закривайте.
2. Немає прав керувати службою: звичайне вікно може лише дивитися на служби. Виконайте команду у вікні адміністратора: `Start-Process powershell -Verb RunAs`.
3. `FreePhysicalMemory` уже в кілобайтах, тож ділити на гігабайт у байтах неправильно. Щоб отримати ГБ, ділимо на `1MB`.
4. У провайдера: домашня мережа працює, а далі роутера сигнал не проходить. Перезавантажте роутер, а якщо не допомогло, дзвоніть провайдерові.
5. `267011` означає, що завдання ще жодного разу не запускалося. За замовчуванням Windows не запускає завдання від батареї і пропускає запуск, якщо комп’ютер був вимкнений. Потрібно перереєструвати завдання з `New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable` і `-Force`.

</details>

### Практичні завдання

**Завдання 1.** Покажіть три програми, які займають найбільше пам’яті, з номером, назвою, заголовком вікна і пам’яттю в МБ. *([урок 26](26-prohramy-ta-sluzhby.md#1-хто-займає-память))*

<details>
<summary>Розв’язок</summary>

```powershell
Get-Process |
    Sort-Object WorkingSet -Descending |
    Select-Object -First 3 Id, ProcessName, MainWindowTitle, @{ Name = "MemoryMB"; Expression = { [math]::Round($_.WorkingSet / 1MB) } }
```

У фонових процесів заголовка вікна немає, тому `MainWindowTitle` у них порожній.

</details>

**Завдання 2.** Порахуйте, скільки програм встановлено на комп’ютері, і виведіть за абеткою ті, в назві яких є `Microsoft`, з версіями. *([урок 26](26-prohramy-ta-sluzhby.md#5-які-програми-встановлено))*

<details>
<summary>Розв’язок</summary>

```powershell
$uninstallKeys = @(
    "HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"
    "HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*"
    "HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"
)
$apps = Get-ItemProperty $uninstallKeys | Where-Object { $_.DisplayName -ne $null }

"Встановлено програм: $($apps.Count)"
$apps |
    Where-Object { $_.DisplayName -like "*Microsoft*" } |
    Sort-Object DisplayName |
    Select-Object DisplayName, DisplayVersion
```

Число може трохи відрізнятися від списку в **Параметрах**: деякі програми записані в реєстрі двічі, а деякі (наприклад, з Microsoft Store) — деінде.

</details>

**Завдання 3.** Напишіть скрипт `disks.ps1`, який для кожного внутрішнього диска виводить букву, розмір і вільне місце в ГБ та відсоток вільного місця, а для дисків, де вільно менше 10 %, ще й жовте попередження. *(уроки [27](27-informatsiya-pro-kompyuter.md#4-диски-win32_logicaldisk), [21](../06-skrypty/21-umovy.md#1-якщо-то-if) і [22](../06-skrypty/22-tsykly.md#1-для-кожного-foreach))*

<details>
<summary>Розв’язок</summary>

```powershell
# Розмір і вільне місце внутрішніх дисків
foreach ($disk in Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3") {
    $sizeGB  = [math]::Round($disk.Size / 1GB, 1)
    $freeGB  = [math]::Round($disk.FreeSpace / 1GB, 1)
    $percent = [math]::Round($disk.FreeSpace / $disk.Size * 100)
    "$($disk.DeviceID) розмір $sizeGB ГБ, вільно $freeGB ГБ ($percent %)"
    if ($percent -lt 10) {
        Write-Warning "На диску $($disk.DeviceID) вільно менше 10 %"
    }
}
```

```text
C: розмір 237.5 ГБ, вільно 18.7 ГБ (8 %)
WARNING: На диску C: вільно менше 10 %
```

</details>

**Завдання 4.** Напишіть скрипт `rates-download.ps1`: якщо сайт `bank.gov.ua` доступний на порту 443, завантажте курси валют НБУ (`https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json`) у файл `$HOME\PS-Kurs\rates.json`, інакше виведіть червоне «Сайт НБУ недоступний». *([урок 28](28-merezha-ta-internet.md#4-чи-працює-конкретний-сайт-test-netconnection), [розділ 5](28-merezha-ta-internet.md#5-завантажуємо-файл-invoke-webrequest--outfile))*

<details>
<summary>Розв’язок</summary>

```powershell
# Завантаження курсів НБУ
$url  = "https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json"
$file = "$HOME\PS-Kurs\rates.json"

if (Test-NetConnection bank.gov.ua -Port 443 -InformationLevel Quiet) {
    Invoke-WebRequest $url -OutFile $file -UseBasicParsing
    "Збережено: $file"
} else {
    Write-Host "Сайт НБУ недоступний" -ForegroundColor Red
}
```

Прочитати збережений файл можна так, як в [уроці 18](../05-robota-z-danymy/18-json-i-dani-z-internetu.md#5-зберігаємо-у-файл-і-читаємо-назад).

</details>

**Завдання 5.** Зареєструйте завдання `PS-Kurs rates`, яке запускає скрипт із завдання 4 щодня о 8:00 і спрацьовує навіть на ноутбуці від батареї та після пропущеного запуску. Запустіть його вручну і переконайтеся, що `LastTaskResult` дорівнює `0`, а файл `rates.json` оновився. *([урок 29](29-zapusk-za-rozkladom.md#2-три-частини-завдання))*

<details>
<summary>Розв’язок</summary>

```powershell
$script   = "$HOME\PS-Kurs\Scripts\rates-download.ps1"
$action   = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -WindowStyle Hidden -File `"$script`""
$trigger  = New-ScheduledTaskTrigger -Daily -At "08:00"
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable

Register-ScheduledTask -TaskName "PS-Kurs rates" -Action $action -Trigger $trigger -Settings $settings
Start-ScheduledTask -TaskName "PS-Kurs rates"

Get-ScheduledTaskInfo -TaskName "PS-Kurs rates" | Select-Object LastRunTime, LastTaskResult
(Get-Item "$HOME\PS-Kurs\rates.json").LastWriteTime
```

Якщо `LastTaskResult` дорівнює `267009`, завдання ще виконується: зачекайте кілька секунд і повторіть останні дві команди. Коли завдання більше не потрібне: `Unregister-ScheduledTask -TaskName "PS-Kurs rates"`.

</details>

---
[← Урок 29](29-zapusk-za-rozkladom.md) · [Зміст курсу](../../README.md) · [Модуль 8. Віддалене керування →](../08-viddalene-keruvannya/README.md)
