# Урок 29. Запуск за розкладом

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 20](../06-skrypty/20-pershyi-skrypt.md), [урок 7](../02-faily-ta-papky/07-tekstovi-faily.md)

## Що ви вмітимете після уроку

- запускати свій скрипт автоматично щодня або щотижня;
- перевіряти, чи завдання спрацювало і коли запуститься наступного разу;
- запускати завдання вручну, вимикати і видаляти його;
- розуміти, чому завдання «мовчки» не виконалося.

## Ситуація з життя

В [уроці 21](../06-skrypty/21-umovy.md#2-інакше-else-і-elseif) скрипт попереджав, коли на диску C мало місця. Але ви про нього забуваєте: згадуєте лише тоді, коли Windows сама повідомляє, що місця немає. А куди воно поділося і коли? Якби щодня записувати вільне місце в журнал, було б видно, коли саме воно почало зникати. Робити це вручну ніхто не буде, тож доручимо це Windows: **Планувальник завдань** сам запускатиме скрипт щоранку.

## Пояснення (~15 хв)

### 1. Скрипт, який будемо запускати

Створіть у Блокноті скрипт `disk-log.ps1` у папці `$HOME\PS-Kurs\Scripts` і збережіть його в кодуванні **UTF-8 з BOM**, як в [уроці 20](../06-skrypty/20-pershyi-skrypt.md#2-пишемо-скрипт-у-блокноті):

```powershell
# Щоденний запис вільного місця на диску C
$freeGB = [math]::Round((Get-PSDrive C).Free / 1GB, 1)
$line = "$(Get-Date -Format 'yyyy-MM-dd HH:mm') вільно $freeGB ГБ"
Add-Content -Path "$HOME\PS-Kurs\disk-log.txt" -Value $line -Encoding UTF8
```

`Add-Content` ([урок 7](../02-faily-ta-papky/07-tekstovi-faily.md#2-дописуємо-в-кінець-add-content)) щоразу дописує один рядок у кінець журналу, а якщо файлу ще немає, створює його. Перевірте скрипт вручну:

```powershell
& "$HOME\PS-Kurs\Scripts\disk-log.ps1"
Get-Content "$HOME\PS-Kurs\disk-log.txt" -Encoding UTF8
```

```text
2026-12-07 10:42 вільно 18.7 ГБ
```

Число в тексті записано з крапкою: так PowerShell завжди вставляє дробові числа в текст у лапках ([урок 27](../07-kompyuter-pid-kontrolem/27-informatsiya-pro-kompyuter.md#3-память-і-модель-win32_computersystem-win32_bios-win32_processor)). Для журналу це навіть зручніше: записи однакові на будь-якому комп’ютері.

Знак `&` запускає скрипт за повним шляхом у лапках ([урок 20](../06-skrypty/20-pershyi-skrypt.md#-запуск-без-)). Скрипт працює, тепер навчимо Windows запускати його самостійно.

### 2. Три частини завдання

Завдання в Планувальнику складається з трьох частин. Кожну створює окрема команда, і ми збережемо їх у змінні.

**Що запускати (дія).** Запускаємо програму `powershell.exe` і передаємо їй шлях до скрипту:

```powershell
$script = "$HOME\PS-Kurs\Scripts\disk-log.ps1"
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -WindowStyle Hidden -File `"$script`""
```

- `-NoProfile` — не завантажувати профіль ([урок 25](../06-skrypty/25-moduli-ta-profil.md#3-профіль-свої-команди-в-кожному-вікні)): скрипту він не потрібен, а запуск швидший;
- `-WindowStyle Hidden` — сховати вікно. Воно все одно може блимнути на мить, це нормально;
- `-File` і шлях до скрипту. Шлях узято в лапки `` `" ``, бо в ньому можуть бути пробіли, наприклад в імені користувача. Зворотний апостроф перед `"` означає «лапки всередині тексту, а не кінець тексту».

**Коли запускати (тригер):**

```powershell
$trigger = New-ScheduledTaskTrigger -Daily -At "09:00"
```

Інші варіанти розкладу:

| Розклад | Тригер |
|---|---|
| Щодня о 9:00 | `New-ScheduledTaskTrigger -Daily -At "09:00"` |
| Щопонеділка о 9:00 | `New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At "09:00"` |
| Раз на два дні о 21:00 | `New-ScheduledTaskTrigger -Daily -DaysInterval 2 -At "21:00"` |

**Додаткові умови (налаштування).** За замовчуванням Windows **не запускає** завдання, якщо ноутбук працює від батареї, і **пропускає** запуск, якщо о 9:00 комп’ютер був вимкнений. Для нашого журналу обидва правила зайві, тож змінимо їх:

```powershell
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable
```

- `-AllowStartIfOnBatteries` — запускати і від батареї;
- `-DontStopIfGoingOnBatteries` — не зупиняти, якщо зарядку відключили під час роботи;
- `-StartWhenAvailable` — якщо запуск пропущено, виконати при першій нагоді, щойно комп’ютер увімкнуть.

### 3. Реєструємо завдання

Тепер передамо всі три частини Планувальнику. Права адміністратора не потрібні: завдання запускатиметься від вашого імені, коли ви ввійшли в Windows.

```powershell
Register-ScheduledTask -TaskName "PS-Kurs disk-log" -Action $action -Trigger $trigger -Settings $settings -Description "Щоденний запис вільного місця на диску C"
```

```text
TaskPath                                       TaskName                          State
--------                                       --------                          -----
\                                              PS-Kurs disk-log                  Ready
```

`Ready` — завдання готове і чекає свого часу. Назву ми почали з `PS-Kurs`, щоб серед десятків системних завдань його легко було знайти.

Не чекати до ранку, а перевірити просто зараз можна, запустивши завдання вручну:

```powershell
Start-ScheduledTask -TaskName "PS-Kurs disk-log"
Get-Content "$HOME\PS-Kurs\disk-log.txt" -Encoding UTF8
```

```text
2026-12-07 10:42 вільно 18.7 ГБ
2026-12-07 10:45 вільно 18.7 ГБ
```

З’явився другий рядок, отже завдання працює.

> [!TIP]
> Звичне вікно Планувальника завдань відкривається командою `taskschd.msc`. Ваше завдання — у розділі **Бібліотека планувальника завдань**.

### 4. Чи спрацювало завдання

```powershell
Get-ScheduledTaskInfo -TaskName "PS-Kurs disk-log" | Select-Object LastRunTime, LastTaskResult, NextRunTime
```

```text
LastRunTime         LastTaskResult NextRunTime
-----------         -------------- -----------
07.12.2026 10:45:12              0 08.12.2026 9:00:00
```

- `LastRunTime` — коли завдання запускалося востаннє;
- `NextRunTime` — коли запуститься наступного разу;
- `LastTaskResult` — чим закінчився останній запуск. Найчастіші значення:

| `LastTaskResult` | Що означає |
|---|---|
| `0` | Усе гаразд |
| `267009` | Завдання виконується саме зараз |
| `267011` | Завдання ще жодного разу не запускалося |
| будь-яке інше число | Помилка: скрипт не знайдено або він зупинився з помилкою |

### 5. Вимкнути і видалити

Тимчасово вимкнути завдання і знову ввімкнути:

```powershell
Disable-ScheduledTask -TaskName "PS-Kurs disk-log"
Enable-ScheduledTask -TaskName "PS-Kurs disk-log"
```

Видалити завдання зовсім (сам скрипт і журнал залишаться):

```powershell
Unregister-ScheduledTask -TaskName "PS-Kurs disk-log"
```

PowerShell попросить підтвердження. Натисніть `Y` і **Enter**.

> [!WARNING]
> Видаляйте й вимикайте лише ті завдання, які створили самі. Решта в Планувальнику — системні: Windows через них оновлюється, перевіряє диски та робить резервні копії.

## Типові помилки

### ❌ Повторна реєстрація з тією самою назвою

Ви змінили розклад і ще раз виконали `Register-ScheduledTask` з тією самою назвою:

```text
Register-ScheduledTask : Cannot create a file when that file already exists.
```

**Чому:** завдання з такою назвою вже є, і Планувальник не замінює його без дозволу.

### ✅ Правильно

Додайте `-Force`, щоб замінити старе завдання новим:

```powershell
Register-ScheduledTask -TaskName "PS-Kurs disk-log" -Action $action -Trigger $trigger -Settings $settings -Force
```

---

### ❌ Шлях до скрипту без лапок

```powershell
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -File $script"
```

Завдання зареєструвалося, але журнал не поповнюється, а `Get-ScheduledTaskInfo` показує:

```text
LastTaskResult : 4294770688
```

**Що сталося:** ім’я користувача містить пробіл, наприклад `C:\Users\Andrii V\PS-Kurs\Scripts\disk-log.ps1`. Без лапок `powershell.exe` бачить лише `C:\Users\Andrii`, не знаходить такого файлу і завершується з помилкою. Вікно приховане, тому повідомлення про помилку ви не побачите: лишається тільки дивне число в `LastTaskResult`.

### ✅ Правильно

Завжди беріть шлях у лапки `` `" ``:

```powershell
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -WindowStyle Hidden -File `"$script`""
```

---

### ❌ Завдання на ноутбуці не запускається

`Get-ScheduledTaskInfo` через кілька днів показує:

```text
LastRunTime        LastTaskResult NextRunTime
-----------        -------------- -----------
30.11.1999 0:00:00         267011 08.12.2026 9:00:00
```

**Чому:** дата `30.11.1999` і `267011` означають, що завдання жодного разу не запускалося. Завдання зареєстрували без `$settings`, і о 9:00 ноутбук або працював від батареї, або був вимкнений. За замовчуванням у таких випадках Windows пропускає запуск.

### ✅ Правильно

Перереєструйте завдання з налаштуваннями з розділу 2:

```powershell
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable
Register-ScheduledTask -TaskName "PS-Kurs disk-log" -Action $action -Trigger $trigger -Settings $settings -Force
```

---

### ❌ Скрипт запускається вручну, а за розкладом ні

`Get-ScheduledTaskInfo` показує:

```text
LastTaskResult : 1
```

**Що сталося:** `1` означає, що `powershell.exe` запустився, але скрипт завершився помилкою. Найчастіші причини:

- політика виконання на цьому комп’ютері досі `Restricted` ([урок 20](../06-skrypty/20-pershyi-skrypt.md#3-запускаємо-скрипт)), і скрипти взагалі не запускаються;
- у скрипті помилка, яку ви не бачите, бо вікно приховане.

Буває й так, що скрипт «зависає» і `LastTaskResult` довго показує `267009`. Наприклад, `Invoke-WebRequest` без `-UseBasicParsing` чекає відповіді на попередження безпеки ([урок 18](../05-robota-z-danymy/18-json-i-dani-z-internetu.md#-invoke-webrequest-попереджає-про-ризик-виконання-скриптів)), але в прихованому вікні відповісти нікому.

### ✅ Правильно

Перш ніж ставити скрипт у розклад, запустіть його так само, як це робитиме Планувальник, але у звичайному вікні:

```powershell
powershell.exe -NoProfile -File "$HOME\PS-Kurs\Scripts\disk-log.ps1"
```

Тепер усі помилки й запитання ви побачите на екрані. Виправте їх, і тоді завдання за розкладом теж спрацює.

## Підсумок

| Що | Як |
|---|---|
| Що запускати | `` New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -File `"шлях`"" `` |
| Коли запускати | `New-ScheduledTaskTrigger -Daily -At "09:00"` |
| Запускати і від батареї, і після пропуску | `New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable` |
| Створити завдання | `Register-ScheduledTask -TaskName ... -Action ... -Trigger ... -Settings ...` |
| Запустити зараз | `Start-ScheduledTask -TaskName ...` |
| Чи спрацювало | `Get-ScheduledTaskInfo -TaskName ...` |
| Вимкнути / ввімкнути | `Disable-ScheduledTask`, `Enable-ScheduledTask` |
| Видалити | `Unregister-ScheduledTask -TaskName ...` |

## Перевір себе (~5 хв)

1. З яких трьох частин складається завдання і якими командами їх створюють?
2. Навіщо шлях до скрипту в `-Argument` брати в лапки `` `" ``?
3. Як перевірити завдання, не чекаючи на час за розкладом?
4. Що означає `LastTaskResult` зі значенням `0`, а що — `267011`?
5. Ви змінили розклад і хочете перереєструвати завдання з тією самою назвою. Що додати до `Register-ScheduledTask`?

<details>
<summary>Відповіді</summary>

1. Дія (`New-ScheduledTaskAction`), тригер (`New-ScheduledTaskTrigger`) і налаштування (`New-ScheduledTaskSettingsSet`).
2. Щоб шлях з пробілом, наприклад в імені користувача, не розірвався на частини.
3. `Start-ScheduledTask -TaskName ...`, а потім перевірити результат, наприклад журнал або `Get-ScheduledTaskInfo`.
4. `0` — останній запуск пройшов успішно. `267011` — завдання ще жодного разу не запускалося.
5. `-Force`.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Покажіть усі свої завдання, назви яких починаються з `PS-Kurs`, з їхнім станом.

<details>
<summary>Розв’язок</summary>

```powershell
Get-ScheduledTask -TaskName "PS-Kurs*" | Select-Object TaskName, State
```

```text
TaskName         State
--------         -----
PS-Kurs disk-log Ready
```

</details>

**Завдання 2.** Змініть розклад завдання `PS-Kurs disk-log`: хай записує вільне місце не щодня, а щопонеділка о 10:00. Перевірте `NextRunTime`.

<details>
<summary>Розв’язок</summary>

```powershell
$script   = "$HOME\PS-Kurs\Scripts\disk-log.ps1"
$action   = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -WindowStyle Hidden -File `"$script`""
$trigger  = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At "10:00"
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable

Register-ScheduledTask -TaskName "PS-Kurs disk-log" -Action $action -Trigger $trigger -Settings $settings -Force
(Get-ScheduledTaskInfo -TaskName "PS-Kurs disk-log").NextRunTime
```

`NextRunTime` має показати найближчий понеділок, 10:00.

</details>

**Завдання 3** ⭐. Створіть скрипт `downloads-weekly.ps1`, який записує у файл `$HOME\PS-Kurs\downloads-weekly.txt` дату, кількість файлів і загальний розмір навчальних «Завантажень» у МБ. Зареєструйте для нього завдання `PS-Kurs downloads-weekly`, яке запускається щоп’ятниці о 18:00, запустіть його вручну і перевірте файл. Наприкінці видаліть обидва завдання, якщо вони вам не потрібні.

<details>
<summary>Розв’язок</summary>

Скрипт `downloads-weekly.ps1` (UTF-8 з BOM, у папці `Scripts`):

```powershell
# Щотижневий підсумок «Завантажень»
$stats = Get-ChildItem "$HOME\PS-Kurs\Lab\Downloads" -File | Measure-Object Length -Sum
$sizeMB = [math]::Round($stats.Sum / 1MB, 2)
$line = "$(Get-Date -Format 'yyyy-MM-dd') файлів: $($stats.Count), МБ: $sizeMB"
Add-Content -Path "$HOME\PS-Kurs\downloads-weekly.txt" -Value $line -Encoding UTF8
```

Реєстрація і перевірка:

```powershell
$script   = "$HOME\PS-Kurs\Scripts\downloads-weekly.ps1"
$action   = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -WindowStyle Hidden -File `"$script`""
$trigger  = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Friday -At "18:00"
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable

Register-ScheduledTask -TaskName "PS-Kurs downloads-weekly" -Action $action -Trigger $trigger -Settings $settings
Start-ScheduledTask -TaskName "PS-Kurs downloads-weekly"
Get-Content "$HOME\PS-Kurs\downloads-weekly.txt" -Encoding UTF8
```

```text
2026-12-07 файлів: 20, МБ: 226.08
```

Якщо ви не змінювали навчальні файли після [створення](../navchalni-faily.md), у «Завантаженнях» 20 файлів на 226,08 МБ. Якщо в уроці 22 ви розкладали їх по папках, файлів буде менше: `Get-ChildItem` без `-Recurse` рахує лише ті, що лежать безпосередньо в `Downloads`.

Видалення:

```powershell
Unregister-ScheduledTask -TaskName "PS-Kurs downloads-weekly"
Unregister-ScheduledTask -TaskName "PS-Kurs disk-log"
```

</details>

## Джерела

- [New-ScheduledTaskAction](https://learn.microsoft.com/powershell/module/scheduledtasks/new-scheduledtaskaction)
- [New-ScheduledTaskTrigger](https://learn.microsoft.com/powershell/module/scheduledtasks/new-scheduledtasktrigger)
- [New-ScheduledTaskSettingsSet](https://learn.microsoft.com/powershell/module/scheduledtasks/new-scheduledtasksettingsset)
- [Register-ScheduledTask](https://learn.microsoft.com/powershell/module/scheduledtasks/register-scheduledtask)
- [Get-ScheduledTaskInfo](https://learn.microsoft.com/powershell/module/scheduledtasks/get-scheduledtaskinfo)
- [DisallowStartIfOnBatteries (налаштування за замовчуванням)](https://learn.microsoft.com/windows/win32/taskschd/taskschedulerschema-disallowstartifonbatteries-settingstype-element)
- [about_PowerShell_exe](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_powershell_exe?view=powershell-5.1)

---
[← Урок 28](28-merezha-ta-internet.md) · [Зміст курсу](../../README.md) · [Тест модуля 7 →](README.md#підсумковий-тест-модуля-7)
