# Урок 24. Коли щось пішло не так

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 23](23-vlasni-funktsii.md), [навчальні файли](../navchalni-faily.md)

## Що ви вмітимете після уроку

- читати червоні повідомлення про помилки і знаходити в них головне;
- розрізняти помилки, після яких команда працює далі, і ті, що її зупиняють;
- керувати поведінкою команди при помилці параметром `-ErrorAction`;
- перехоплювати помилки в скрипті (`try` / `catch`) і показувати зрозуміле повідомлення.

## Ситуація з життя

Раз на тиждень ви копіюєте «Документи» на флешку. Написали для цього скрипт, але флешку вставляєте не завжди, а іноді вона отримує іншу літеру. Тоді скрипт засипає екран червоним текстом, а наприкінці все одно бадьоро пише «Копію створено!». Хочеться, щоб він чесно казав, що сталося, і не вдавав, ніби все гаразд.

## Підготовка

Створіть скрипт `backup.ps1` у папці `Scripts` ([урок 20](20-pershyi-skrypt.md#2-пишемо-скрипт-у-блокноті)) з таким вмістом. Замість `E:` напишіть літеру своєї флешки. Якщо флешки немає, залиште `E:`: так ви побачите помилку, з якою працюватимемо.

Поки ми тренуємося, скрипт копіює навчальну папку `Documents` з [навчальних файлів](../navchalni-faily.md): у ній 10 файлів, тож копія займе секунду і менше мегабайта на флешці. Коли скрипт буде готовий, замініть шлях на `$HOME\Documents`.

```powershell
# Копія «Документів» на флешку
$drive = "E:"
$date = Get-Date -Format "yyyy-MM-dd"
$destination = "$drive\Backup\$date"

Copy-Item "$HOME\PS-Kurs\Lab\Documents" -Destination $destination -Recurse
Write-Host "Копію створено: $destination" -ForegroundColor Green
```

## Пояснення (~15 хв)

### 1. Читаємо повідомлення про помилку

Запустіть скрипт без флешки:

```text
Copy-Item : Cannot find drive. A drive with the name 'E' does not exist.
At C:\Users\Andrii\PS-Kurs\Scripts\backup.ps1:6 char:1
+ Copy-Item "$HOME\PS-Kurs\Lab\Documents" -Destination $destination -Recurse
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (E:String) [Copy-Item], DriveNotFoundException
    + FullyQualifiedErrorId : DriveNotFound,Microsoft.PowerShell.Commands.CopyItemCommand

Копію створено: E:\Backup\2026-12-02
```

Повідомлення виглядає страшно, але читати його просто:

| Частина | Що означає |
|---|---|
| `Copy-Item :` | Яка команда повідомила про помилку |
| `Cannot find drive. A drive with the name 'E' does not exist.` | **Головне**: що саме не так. Диска E немає |
| `At ...backup.ps1:6 char:1` | Де: файл, рядок 6, символ 1 |
| `+ ~~~~` | Рядок команди, підкреслено місце помилки |
| `CategoryInfo`, `FullyQualifiedErrorId` | Службові подробиці, для початку їх можна не читати |

Завжди читайте **перший рядок**: здебільшого він уже пояснює, у чому річ. Якщо незрозуміло англійською, скопіюйте його в перекладач або пошук.

Остання помилка зберігається в змінній `$Error[0]`, тож її можна переглянути ще раз, навіть коли вона вже зникла з екрана:

```powershell
$Error[0]
```

### 2. Два види помилок

Зверніть увагу на останній рядок виводу: «Копію створено». Помилка не зупинила скрипт, і він виконав наступну команду, наче нічого не сталося.

Це тому, що в PowerShell є два види помилок:

- **Незупинні** (*non-terminating*). Команда повідомляє про помилку і працює далі, а скрипт продовжується. Так поводиться більшість команд: наприклад, `Get-ChildItem -Recurse` не може зайти в одну захищену папку, але решту показує. Тут це зручно.
- **Зупинні** (*terminating*). Команда не може працювати взагалі і зупиняється. Наприклад, помилка в записі самої команди.

Для копіювання на флешку незупинна помилка — погана новина: скрипт не має права казати «готово», якщо нічого не скопійовано.

### 3. Параметр `-ErrorAction`

Кожна команда має параметр `-ErrorAction`, який каже, що робити при **незупинній** помилці:

| Значення | Що відбувається |
|---|---|
| `Continue` | За замовчуванням: показати помилку і працювати далі |
| `SilentlyContinue` | Не показувати помилку і працювати далі |
| `Stop` | Зробити помилку **зупинною** |

`SilentlyContinue` ви вже бачили в [уроці 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#2-список-працює-з-командами-одразу): там він прибирав повідомлення про папки, до яких немає доступу. Це доречно, коли помилки очікувані і неважливі.

Для копії нам потрібен `Stop`: якщо копіювання не вдалося, далі йти не можна.

### 4. Перехоплюємо помилку: `try` і `catch`

Зупинну помилку можна **перехопити** і замість червоного тексту показати своє повідомлення:

```powershell
try {
    Copy-Item "$HOME\PS-Kurs\Lab\Documents" -Destination $destination -Recurse -ErrorAction Stop
    Write-Host "Копію створено: $destination" -ForegroundColor Green
}
catch {
    Write-Host "Не вдалося створити копію: $($_.Exception.Message)" -ForegroundColor Red
}
```

Як це працює:

1. PowerShell виконує команди в блоці `try` («спробуй») по черзі.
2. Якщо всі пройшли без зупинних помилок, блок `catch` пропускається.
3. Якщо на якійсь команді сталася зупинна помилка, решта блоку `try` **не виконується**, а PowerShell одразу переходить у `catch` («злови»).
4. У `catch` змінна `$_` — це сама помилка, а `$_.Exception.Message` — її головний текст, той самий перший рядок.

> [!IMPORTANT]
> `catch` спрацьовує **лише для зупинних** помилок. Тому командам усередині `try` додавайте `-ErrorAction Stop`, інакше незупинна помилка пролетить повз `catch` (див. «Типові помилки»).

Тепер без флешки скрипт виведе лише:

```text
Не вдалося створити копію: Cannot find drive. A drive with the name 'E' does not exist.
```

### 5. Краще попередити, ніж ловити

Багатьох помилок можна уникнути, перевіривши все заздалегідь умовою ([урок 21](21-umovy.md#3-перевіряємо-чи-щось-знайшлося)). Чи вставлена флешка, перевіряє `Test-Path`:

```powershell
if (-not (Test-Path "$drive\")) {
    Write-Warning "Флешку $drive не знайдено. Вставте її і запустіть скрипт ще раз."
    exit
}
```

- `Write-Warning` виводить жовте повідомлення з позначкою `WARNING:`.
- `exit` одразу завершує скрипт. Наступні рядки не виконаються.

Повний скрипт поєднує обидва підходи: спершу перевірка, а `try` / `catch` — на випадок несподіванок, наприклад якщо на флешці закінчиться місце:

```powershell
# Копія «Документів» на флешку
$drive = "E:"
$date = Get-Date -Format "yyyy-MM-dd"
$destination = "$drive\Backup\$date"

if (-not (Test-Path "$drive\")) {
    Write-Warning "Флешку $drive не знайдено. Вставте її і запустіть скрипт ще раз."
    exit
}

try {
    New-Item -ItemType Directory -Path "$drive\Backup" -Force -ErrorAction Stop | Out-Null
    Copy-Item "$HOME\PS-Kurs\Lab\Documents" -Destination $destination -Recurse -ErrorAction Stop
    Write-Host "Копію створено: $destination" -ForegroundColor Green
}
catch {
    Write-Host "Не вдалося створити копію: $($_.Exception.Message)" -ForegroundColor Red
}
```

> [!TIP]
> Щоб не дописувати `-ErrorAction Stop` до кожної команди, на початку скрипту можна написати `$ErrorActionPreference = "Stop"`. Тоді всі помилки в цьому скрипті стануть зупинними.

## Типові помилки

### ❌ `catch` не спрацьовує

```powershell
try {
    Copy-Item "$HOME\PS-Kurs\Lab\Documents" -Destination "E:\Backup" -Recurse
    Write-Host "Копію створено" -ForegroundColor Green
}
catch {
    Write-Host "Не вдалося створити копію" -ForegroundColor Red
}
```

**Що сталося:** на екрані червона помилка `Cannot find drive`, а одразу під нею зелене «Копію створено».

**Чому:** помилка `Copy-Item` незупинна. Команда повідомила про неї і «завершилася», тож `try` продовжився, а `catch` не отримав нічого.

### ✅ Правильно

Додайте `-ErrorAction Stop` до команд у `try`:

```powershell
Copy-Item "$HOME\PS-Kurs\Lab\Documents" -Destination "E:\Backup" -Recurse -ErrorAction Stop
```

---

### ❌ `SilentlyContinue` приховав справжню проблему

```powershell
Copy-Item "$HOME\PS-Kurs\Lab\Documents" -Destination "E:\Backup" -Recurse -ErrorAction SilentlyContinue
Write-Host "Копію створено" -ForegroundColor Green
```

**Що сталося:** жодної помилки, зелене «Копію створено», а на флешці порожньо.

**Чому:** `SilentlyContinue` не виправляє помилки, а лише ховає їх. Скрипт не знає, що копіювання не вдалося.

### ✅ Правильно

`SilentlyContinue` ставте лише там, де помилки очікувані й неважливі, як папки без доступу під час підрахунку розміру. Для важливих дій — `-ErrorAction Stop` і `try` / `catch`.

---

### ❌ Після помилки скрипт зробив не те і не там

Скрипт прибирає старі копії на флешці:

```powershell
Set-Location "E:\Backup\Old"
Remove-Item * -Recurse -WhatIf
```

```text
Set-Location : Cannot find drive. A drive with the name 'E' does not exist.
What if: Performing the operation "Remove Directory" on target "C:\Users\Andrii\PS-Kurs\Scripts\...".
What if: Performing the operation "Remove File" on target "C:\Users\Andrii\PS-Kurs\Scripts\backup.ps1".
```

**Що сталося:** флешки немає, `Set-Location` не спрацював, і ви лишилися в поточній папці. `Remove-Item *` збирався видалити **все в ній**, тобто ваші скрипти. Врятував лише `-WhatIf`.

**Чому:** помилка `Set-Location` незупинна, і скрипт продовжив роботу, хоча наступна команда розраховувала, що перехід удався.

### ✅ Правильно

Не покладайтеся на поточну папку в скриптах, які видаляють. Вказуйте повний шлях прямо в команді, тоді при помилці вона просто нічого не знайде:

```powershell
Remove-Item "E:\Backup\Old\*" -Recurse -WhatIf
```

А якщо перехід потрібен, зробіть його помилку зупинною: `Set-Location "E:\Backup\Old" -ErrorAction Stop`.

## Підсумок

| Що | Як |
|---|---|
| Головне в повідомленні | перший рядок |
| Остання помилка | `$Error[0]` |
| Сховати неважливі помилки | `-ErrorAction SilentlyContinue` |
| Зробити помилку зупинною | `-ErrorAction Stop` |
| Усі помилки скрипту зупинні | `$ErrorActionPreference = "Stop"` на початку |
| Перехопити помилку | `try { ... -ErrorAction Stop } catch { ... }` |
| Текст помилки в `catch` | `$_.Exception.Message` |
| Жовте попередження | `Write-Warning "текст"` |
| Завершити скрипт | `exit` |

## Перевір себе (~5 хв)

1. Яку частину червоного повідомлення варто читати насамперед?
2. Чим незупинна помилка відрізняється від зупинної?
3. Чому `catch` не спрацює для `Copy-Item` без `-ErrorAction Stop`?
4. Що в блоці `catch` лежить у змінній `$_`?
5. Чим небезпечний `-ErrorAction SilentlyContinue` для важливих дій?

<details>
<summary>Відповіді</summary>

1. Перший рядок: у ньому команда і що саме не так.
2. Після незупинної команда й скрипт працюють далі, а зупинна зупиняє команду.
3. Помилка `Copy-Item` незупинна, а `catch` ловить лише зупинні.
4. Сама помилка. Її текст — `$_.Exception.Message`.
5. Він ховає помилки, і скрипт продовжує, наче все вдалося.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Виконайте `Get-ChildItem "C:\Немає такої папки"`, а потім виведіть лише текст цієї помилки через `$Error[0]`.

<details>
<summary>Розв’язок</summary>

```powershell
Get-ChildItem "C:\Немає такої папки"
$Error[0].Exception.Message
```

</details>

**Завдання 2.** Напишіть `try` / `catch`, який читає навчальний файл `$HOME\PS-Kurs\Lab\Documents\нотатки.txt` і виводить кількість рядків, а якщо файлу немає, виводить «Файл не знайдено» жовтим кольором. Перевірте обидва випадки: для другого допишіть у назву файлу зайву літеру.

<details>
<summary>Розв’язок</summary>

```powershell
try {
    $lines = Get-Content "$HOME\PS-Kurs\Lab\Documents\нотатки.txt" -Encoding UTF8 -ErrorAction Stop
    "Рядків: $($lines.Count)"
}
catch {
    Write-Host "Файл не знайдено" -ForegroundColor Yellow
}
```

Для навчального файлу має бути `Рядків: 4`.

</details>

**Завдання 3** ⭐. Доповніть `backup.ps1`: після успішного копіювання хай скрипт порахує, скільки файлів скопійовано, і допише рядок у журнал `$HOME\PS-Kurs\backup-log.txt` у форматі `2026-12-02 20:15 OK файлів: 10` або `2026-12-02 20:15 ПОМИЛКА <текст помилки>`.

<details>
<summary>Розв’язок</summary>

```powershell
# Копія «Документів» на флешку з журналом
$drive = "E:"
$date = Get-Date -Format "yyyy-MM-dd"
$destination = "$drive\Backup\$date"
$log = "$HOME\PS-Kurs\backup-log.txt"
$time = Get-Date -Format "yyyy-MM-dd HH:mm"

if (-not (Test-Path "$drive\")) {
    Write-Warning "Флешку $drive не знайдено."
    Add-Content $log "$time ПОМИЛКА флешку не знайдено" -Encoding UTF8
    exit
}

try {
    New-Item -ItemType Directory -Path "$drive\Backup" -Force -ErrorAction Stop | Out-Null
    Copy-Item "$HOME\PS-Kurs\Lab\Documents" -Destination $destination -Recurse -ErrorAction Stop
    $count = (Get-ChildItem $destination -File -Recurse).Count
    Write-Host "Копію створено, файлів: $count" -ForegroundColor Green
    Add-Content $log "$time OK файлів: $count" -Encoding UTF8
}
catch {
    Write-Host "Не вдалося створити копію: $($_.Exception.Message)" -ForegroundColor Red
    Add-Content $log "$time ПОМИЛКА $($_.Exception.Message)" -Encoding UTF8
}
```

`Add-Content` з [уроку 7](../02-faily-ta-papky/07-tekstovi-faily.md#2-дописуємо-в-кінець-add-content) дописує рядок у кінець журналу, не стираючи попередні.

</details>

## Джерела

- [about_Try_Catch_Finally](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_try_catch_finally?view=powershell-5.1)
- [about_CommonParameters — `-ErrorAction`](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_commonparameters?view=powershell-5.1)
- [about_Preference_Variables — `$ErrorActionPreference`](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_preference_variables?view=powershell-5.1)
- [about_Automatic_Variables — `$Error`](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-5.1)
- [Write-Warning](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/write-warning?view=powershell-5.1)
- [Everything you wanted to know about exceptions](https://learn.microsoft.com/powershell/scripting/learn/deep-dives/everything-about-exceptions)

---
[← Урок 23](23-vlasni-funktsii.md) · [Зміст курсу](../../README.md) · [Урок 25. Модулі та профіль →](25-moduli-ta-profil.md)
