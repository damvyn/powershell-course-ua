# Урок 20. Перший скрипт

⏱ ~30 хв · Рівень: початковий · Потрібно: [модуль 5](../05-robota-z-danymy/README.md), [навчальні файли](../navchalni-faily.md)

## Що ви вмітимете після уроку

- зберігати команди у файл-скрипт `.ps1` і запускати його;
- дозволяти запуск своїх скриптів (політика виконання);
- зберігати скрипти в кодуванні, з яким українські літери не ламаються;
- пояснювати команди в скрипті коментарями.

## Ситуація з життя

Пам’ятаєте щотижневе прибирання «Завантажень» з [уроку 13](../04-zminni-ta-typy-danykh/13-zminni.md#2-збережемо-всі-значення-для-прибирання)? Щоразу ви відкриваєте PowerShell і знову набираєте ті самі змінні й ту саму довгу команду, бо після закриття вікна змінні [зникають](../04-zminni-ta-typy-danykh/13-zminni.md#5-скільки-живе-змінна). Набагато зручніше один раз записати всі рядки у файл і потім запускати його однією командою. Такий файл і називається **скриптом**.

## Пояснення (~15 хв)

### 1. Що таке скрипт

**Скрипт** — це звичайний текстовий файл з командами PowerShell і розширенням `.ps1`. Коли ви його запускаєте, PowerShell виконує рядки по черзі, зверху вниз, так само, як якби ви вводили їх самі.

Створимо папку для своїх скриптів ([урок 6](../02-faily-ta-papky/06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#1-створюємо-new-item)):

```powershell
New-Item -ItemType Directory -Path "$HOME\PS-Kurs\Scripts" -Force | Out-Null
```

### 2. Пишемо скрипт у Блокноті

```powershell
notepad "$HOME\PS-Kurs\Scripts\downloads-report.ps1"
```

Блокнот скаже, що такого файлу немає, і запитає, чи створити його. Натисніть **Так**. Вставте в нього ці рядки:

```powershell
# Звіт про великі старі файли в «Завантаженнях»
$downloads = "$HOME\PS-Kurs\Lab\Downloads"
$minSize   = 20MB
$cutoff    = (Get-Date).AddMonths(-6)

$bigFiles = Get-ChildItem $downloads -File |
    Where-Object { ($_.Length -gt $minSize) -and ($_.LastWriteTime -lt $cutoff) }

"Знайдено файлів: $($bigFiles.Count)"
"Займають, МБ: " + [math]::Round(($bigFiles | Measure-Object Length -Sum).Sum / 1MB, 1)
$bigFiles | Sort-Object Length -Descending | Select-Object Name, LastWriteTime
```

Скрипт працює з [навчальними «Завантаженнями»](../navchalni-faily.md). Щоб він прибирав справжні, досить змінити один рядок: `$downloads = "$HOME\Downloads"`.

Тут немає нічого нового: ті самі змінні з [уроку 13](../04-zminni-ta-typy-danykh/13-zminni.md#3-змінна-зберігає-результат-команди), фільтр з [уроку 11](../03-obyekty-ta-konveyer/11-filtruyemo-dani.md#3-кілька-умов--and--or--not) і `$( )` у тексті з [уроку 15](../04-zminni-ta-typy-danykh/15-ryadky.md#2-властивості-в-тексті--). Рядок, що закінчується на `|`, PowerShell продовжує на наступному рядку, тому довгий конвеєр можна розбити, щоб його було зручно читати.

> [!IMPORTANT]
> Windows PowerShell 5.1 правильно читає українські літери в скрипті, лише якщо файл збережено в кодуванні **UTF-8 з BOM** (про кодування — в [уроці 7](../02-faily-ta-papky/07-tekstovi-faily.md#5-що-таке-кодування-і-звідки-кракозябри)). Блокнот за замовчуванням зберігає просто UTF-8, без BOM, тому кодування треба вибрати вручну.

Збережіть файл так:

1. У Блокноті виберіть **Файл** → **Зберегти як**.
2. Унизу вікна, у списку **Кодування**, виберіть **UTF-8 з BOM**.
3. Переконайтеся, що назва файлу `downloads-report.ps1`, і натисніть **Зберегти**. Погодьтеся замінити файл.

### 3. Запускаємо скрипт

Перейдіть у папку зі скриптом ([урок 5](../02-faily-ta-papky/05-perekhodymo-papkamy.md#2-де-я-зараз-і-як-перейти-в-іншу-папку)) і запустіть його, написавши `.\` перед назвою:

```powershell
Set-Location "$HOME\PS-Kurs\Scripts"
.\downloads-report.ps1
```

`.\` означає «з поточної папки». Найімовірніше, першого разу ви побачите червоне повідомлення:

```text
.\downloads-report.ps1 : File C:\Users\Andrii\PS-Kurs\Scripts\downloads-report.ps1 cannot be loaded because running
scripts is disabled on this system. For more information, see about_Execution_Policies at
https:/go.microsoft.com/fwlink/?LinkID=135170.
```

Це не помилка в скрипті. Так спрацювала **політика виконання** — захисне налаштування, яке у Windows 10 і 11 за замовчуванням має значення `Restricted`: окремі команди можна вводити, а запускати скрипти не можна. Подивитися поточне значення:

```powershell
Get-ExecutionPolicy
```

```text
Restricted
```

> [!WARNING]
> Політика виконання захищає від випадкового запуску чужих скриптів, наприклад завантажених з інтернету. Значення `RemoteSigned`, яке ми встановимо, дозволяє запускати скрипти, **створені на вашому комп’ютері**, а завантажені — лише якщо їх підписав довірений автор. Не ставте значення `Unrestricted` чи `Bypass` «щоб більше не заважало»: так ви вимкнете цей захист. На робочому комп’ютері політику може задавати адміністратор, і змінити її ви не зможете. Тоді зверніться до нього.

Дозвольте своїм скриптам запускатися. Права адміністратора для цього не потрібні, бо параметр `-Scope CurrentUser` змінює налаштування лише для вас:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

PowerShell попросить підтвердити зміну. Введіть `Y` і натисніть **Enter**. Налаштування зберігається, тож робити це треба лише раз.

Запустіть скрипт ще раз:

```powershell
.\downloads-report.ps1
```

```text
Знайдено файлів: 5
Займають, МБ: 145

Name                      LastWriteTime
----                      -------------
Windows11.iso             20.10.2025 12:30:02
Відео_з_відпустки.mp4     19.03.2026 12:30:02
Музика.zip                30.09.2025 12:30:02
printer_driver.exe        12.07.2025 12:30:02
Архів_документів_2023.zip 24.12.2024 12:30:02
```

Ті самі п’ять файлів, що й в [уроці 11](../03-obyekty-ta-konveyer/11-filtruyemo-dani.md#3-кілька-умов--and--or--not). Дати у вас будуть інші: вони залежать від дня, коли ви створили навчальні файли.

> [!TIP]
> Почніть набирати назву скрипту і натисніть **Tab**: PowerShell сам допише її разом з `.\`.

### 4. Коментарі

Перший рядок скрипту починається з `#`. Це **коментар**: PowerShell його пропускає, а людям він пояснює, що робить скрипт. Через пів року ви самі будете вдячні собі за такі пояснення.

```powershell
$minSize = 20MB    # коментар можна писати й у кінці рядка
```

Для довгого пояснення на кілька рядків є `<# ... #>`:

```powershell
<#
    Звіт про великі старі файли в «Завантаженнях».
    Нічого не видаляє, лише показує.
#>
```

### 5. Інші способи запуску й редагування

**З Провідника.** Подвійне клацання по `.ps1` відкриває скрипт у Блокноті, а не запускає його. Так Windows захищає від випадкового запуску. Щоб запустити, клацніть файл правою кнопкою миші → **Виконати за допомогою PowerShell** (в англійській Windows — **Run with PowerShell**). Вікно закриється одразу після завершення, і ви не встигнете нічого прочитати. Щоб воно чекало, допишіть у кінець скрипту:

```powershell
Read-Host "Натисніть Enter, щоб закрити"
```

`Read-Host` виводить текст і чекає, поки користувач щось введе й натисне **Enter**. В [уроці 21](21-umovy.md) ви використаєте його, щоб запитувати в користувача значення.

**У PowerShell ISE** ([урок 1](../01-znayomstvo/01-shcho-take-powershell.md#6-редактор-powershell-ise)). Відкрийте скрипт командою `ise "$HOME\PS-Kurs\Scripts\downloads-report.ps1"`. Угорі — текст скрипту з підсвічуванням, унизу — консоль. Клавіша **F5** запускає весь скрипт, **F8** — лише виділені рядки. ISE зберігає скрипти в UTF-8 з BOM, тож кодування вибирати не треба.

> [!NOTE]
> **Visual Studio Code** — безкоштовний редактор, у якому зручно писати скрипти для PowerShell 7. Він зберігає файли в UTF-8 **без** BOM, тож для Windows PowerShell 5.1 кодування треба змінити: клацніть **UTF-8** у рядку стану внизу → **Save with Encoding** → **UTF-8 with BOM**.

## Типові помилки

### ❌ Запуск без `.\`

```powershell
downloads-report.ps1
```

```text
downloads-report.ps1 : The term 'downloads-report.ps1' is not recognized as the name of a cmdlet, function, script
file, or operable program.
...
Suggestion [3,General]: The command downloads-report.ps1 was not found, but does exist in the current location.
Windows PowerShell does not load commands from the current location by default. If you trust this command, instead
type: ".\downloads-report.ps1".
```

**Чому:** PowerShell не шукає команди в поточній папці, щоб випадково не запустити файл, підкинутий у неї під назвою звичної команди. Підказка внизу повідомлення прямо каже, що робити.

### ✅ Правильно

```powershell
.\downloads-report.ps1
```

Або повний шлях з будь-якої папки: `& "$HOME\PS-Kurs\Scripts\downloads-report.ps1"`. Знак `&` означає «запусти», він потрібен, коли шлях записано в лапках.

---

### ❌ Скрипт з українським текстом не запускається

Скрипт, у якому все правильно, у Windows PowerShell 5.1 навіть не починає працювати, а видає червоні повідомлення з дивними літерами:

```text
Unexpected token 'Р°Р№Р»С–РІ:' in expression or statement.
The string is missing the terminator: ".
```

**Чому:** файл збережено в UTF-8 без BOM, а Windows PowerShell 5.1 читає такі скрипти за старою кодовою таблицею Windows. Кожна українська літера займає в UTF-8 два байти, і PowerShell бачить замість неї дві «чужі» літери: `Р°` замість `а`, `С„` замість `ф`. Деякі з цих «чужих» знаків, наприклад `„` і `“`, PowerShell вважає лапками. Тоді текст у лапках «розривається» посередині, і скрипт ламається ще до запуску.

Такі знаки дають літери **т, ф, Б, В, Г, Д, є, Є, ґ**, тож у скрипті з будь-яким українським реченням помилка майже гарантована. Якщо цих літер у тексті немає, скрипт запуститься, але замість українських слів виведе «кракозябри» на кшталт `Р—РЅР°Р№РґРµРЅРѕ`.

### ✅ Правильно

Відкрийте скрипт у Блокноті, **Файл** → **Зберегти як** → **Кодування: UTF-8 з BOM** → **Зберегти**. PowerShell 7 читає UTF-8 і без BOM, але з BOM скрипт працюватиме в обох версіях.

---

### ❌ Файл став `downloads-report.ps1.txt`

Ви зберегли скрипт у Блокноті, а PowerShell каже, що такого файлу немає. `Get-ChildItem "$HOME\PS-Kurs\Scripts"` показує:

```text
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        2026-12-02     20:14            512 downloads-report.ps1.txt
```

**Чому:** у вікні збереження був вибраний тип **Текстові документи (\*.txt)**, і Блокнот дописав `.txt`. У Провіднику розширення часто приховані, тож цього не видно.

### ✅ Правильно

Перейменуйте файл ([урок 6](../02-faily-ta-papky/06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#3-переміщуємо-і-перейменовуємо-move-item-rename-item)):

```powershell
Rename-Item "$HOME\PS-Kurs\Scripts\downloads-report.ps1.txt" -NewName "downloads-report.ps1"
```

Надалі у вікні **Зберегти як** вибирайте **Тип файлу: Усі файли (\*.\*)**.

---

### ❌ Завантажений скрипт не запускається

Ви завантажили скрипт з інтернету або отримали поштою, а він не запускається навіть після `RemoteSigned`:

```text
.\backup.ps1 : File C:\Users\Andrii\Downloads\backup.ps1 cannot be loaded. The file
C:\Users\Andrii\Downloads\backup.ps1 is not digitally signed. You cannot run this script on the current system.
```

**Чому:** Windows позначає завантажені файли як «з інтернету». `RemoteSigned` запускає такі скрипти, лише якщо вони підписані. Так і задумано: чужий скрипт може зробити з комп’ютером що завгодно.

### ✅ Правильно

Спершу відкрийте скрипт у Блокноті і переконайтеся, що розумієте, що він робить, і довіряєте автору. Лише тоді зніміть позначку:

```powershell
Unblock-File "$HOME\Downloads\backup.ps1"
```

Те саме вручну: правою кнопкою на файлі → **Властивості** → унизу вкладки **Загальні** поставте прапорець **Розблокувати** → **OK**.

## Підсумок

| Що | Як |
|---|---|
| Скрипт | текстовий файл `.ps1` з командами |
| Кодування для 5.1 | **UTF-8 з BOM** |
| Запустити з поточної папки | `.\назва.ps1` |
| Запустити за повним шляхом | `& "шлях\назва.ps1"` |
| Поточна політика виконання | `Get-ExecutionPolicy` |
| Дозволити свої скрипти | `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` |
| Розблокувати завантажений скрипт | `Unblock-File шлях` |
| Коментар | `# текст` або `<# ... #>` |
| Почекати на Enter | `Read-Host "текст"` |

## Перевір себе (~5 хв)

1. Чим скрипт відрізняється від звичайного текстового файлу?
2. Чому скрипт не запускається просто за назвою, без `.\`?
3. Що дозволяє політика `RemoteSigned`, а що ні?
4. Чому скрипт з українським текстом, збережений Блокнотом за замовчуванням, у Windows PowerShell 5.1 не запускається або виводить кракозябри?
5. Що станеться, якщо двічі клацнути `.ps1` у Провіднику?

<details>
<summary>Відповіді</summary>

1. Лише розширенням `.ps1`, за яким PowerShell розуміє, що це команди для виконання.
2. PowerShell не шукає команди в поточній папці, щоб не запустити випадково підкинутий файл.
3. Дозволяє скрипти, створені на цьому комп’ютері, а завантажені — лише підписані довіреним автором.
4. Блокнот зберігає UTF-8 без BOM, а Windows PowerShell 5.1 читає такі файли за старою кодовою таблицею. Частина українських літер перетворюється на знаки, схожі на лапки, і скрипт ламається. Треба зберігати в UTF-8 з BOM.
5. Скрипт відкриється в Блокноті, а не запуститься.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Створіть скрипт `hello.ps1`, який виводить `Привіт, ` та ваше ім’я користувача (`$env:USERNAME`) і сьогоднішню дату у форматі `yyyy-MM-dd`. Збережіть його в UTF-8 з BOM і запустіть.

<details>
<summary>Розв’язок</summary>

Вміст `hello.ps1`:

```powershell
# Вітання з датою
"Привіт, $env:USERNAME!"
"Сьогодні " + (Get-Date -Format "yyyy-MM-dd")
```

Запуск:

```powershell
Set-Location "$HOME\PS-Kurs\Scripts"
.\hello.ps1
```

</details>

**Завдання 2.** Допишіть у `downloads-report.ps1` коментарі до кожного блоку і рядок `Read-Host` у кінці. Запустіть скрипт з Провідника через **Виконати за допомогою PowerShell**.

<details>
<summary>Розв’язок</summary>

```powershell
# Звіт про великі старі файли в «Завантаженнях»

# Налаштування: де шукати, від якого розміру і з якої дати
$downloads = "$HOME\PS-Kurs\Lab\Downloads"
$minSize   = 20MB
$cutoff    = (Get-Date).AddMonths(-6)

# Пошук файлів
$bigFiles = Get-ChildItem $downloads -File |
    Where-Object { ($_.Length -gt $minSize) -and ($_.LastWriteTime -lt $cutoff) }

# Результат
"Знайдено файлів: $($bigFiles.Count)"
"Займають, МБ: " + [math]::Round(($bigFiles | Measure-Object Length -Sum).Sum / 1MB, 1)
$bigFiles | Sort-Object Length -Descending | Select-Object Name, LastWriteTime

Read-Host "Натисніть Enter, щоб закрити"
```

</details>

**Завдання 3** ⭐. Створіть скрипт `rates.ps1`, який виводить сьогоднішній курс долара і євро НБУ ([урок 18](../05-robota-z-danymy/18-json-i-dani-z-internetu.md#2-отримуємо-дані-invoke-restmethod)) і зберігає їх у файл `rates.txt` у тій самій папці `Scripts`.

<details>
<summary>Розв’язок</summary>

```powershell
# Курси долара і євро НБУ на сьогодні
$rates = Invoke-RestMethod "https://bank.gov.ua/NBUStatService/v1/statdirectory/exchange?json"
$selected = $rates | Where-Object { $_.cc -in "USD", "EUR" } | Select-Object cc, txt, rate
$selected
$selected | Out-File "$HOME\PS-Kurs\Scripts\rates.txt"
```

</details>

## Джерела

- [about_Scripts](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_scripts?view=powershell-5.1)
- [about_Execution_Policies](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-5.1)
- [Set-ExecutionPolicy](https://learn.microsoft.com/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-5.1)
- [Unblock-File](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/unblock-file?view=powershell-5.1)
- [about_Comments](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_comments?view=powershell-5.1)
- [about_Character_Encoding](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_character_encoding?view=powershell-5.1)
- [PowerShell 101: Execution policy](https://learn.microsoft.com/powershell/scripting/learn/ps101/01-getting-started#execution-policy)

---
[← Модуль 5](../05-robota-z-danymy/README.md) · [Зміст курсу](../../README.md) · [Урок 21. Умови →](21-umovy.md)
