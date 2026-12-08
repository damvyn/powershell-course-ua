# Урок 30. Як PowerShell керує іншими комп’ютерами

⏱ ~20 хв · Рівень: огляд · Потрібно: [модуль 7](../07-kompyuter-pid-kontrolem/README.md)

> [!NOTE]
> Це **оглядовий** урок, без практики. Віддалене керування потрібне здебільшого системним адміністраторам на роботі, а вдома його вмикати не варто (чому — у розділі 4). Тут ви дізнаєтеся, як воно влаштоване, щоб розуміти команди, які трапляються в порадах і робочих інструкціях. Виконувати приклади не потрібно.

## Що ви дізнаєтеся

- що таке віддалене керування і для чого його використовують;
- як виглядають команди `Enter-PSSession` і `Invoke-Command`;
- що потрібно, щоб один комп’ютер виконував команди з іншого;
- чому вдома краще користуватися іншими способами допомоги.

## Ситуація з життя

Уявіть, що ви відповідаєте за комп’ютери в невеликому офісі: їх десять, і в бухгалтерії знову скаржаться, що закінчується місце на диску. Обійти всі столи й на кожному виконати команду з [уроку 27](../07-kompyuter-pid-kontrolem/27-informatsiya-pro-kompyuter.md#4-диски-win32_logicaldisk) довго. Набагато зручніше, сидячи за своїм столом, запитати всі десять комп’ютерів однією командою і отримати одну спільну таблицю. Саме так працюють адміністратори, і саме це вміє PowerShell.

## Пояснення (~15 хв)

### 1. Ідея: команда виконується там, результат приходить сюди

Ви пишете команду у своєму вікні PowerShell, вона мережею потрапляє на інший комп’ютер, **виконується там** і повертає результат вам. Усе, що ви вивчили в курсі — `Get-ChildItem`, `Get-Service`, `Get-CimInstance`, умови й цикли, — працює і віддалено без змін: змінюється лише те, **де** виконується команда.

Для цього Windows використовує службу **WinRM** (Windows Remote Management). На комп’ютері, яким керують, вона «слухає» мережу і приймає команди від тих, кому це дозволено.

### 2. Два способи: «зайти» або «надіслати»

**Зайти на інший комп’ютер: `Enter-PSSession`.** Це наче сісти за чужий стіл, тільки віддалено:

```powershell
Enter-PSSession -ComputerName PC-BUH-01
```

```text
[PC-BUH-01]: PS C:\Users\admin\Documents>
```

Назва комп’ютера в квадратних дужках на початку запрошення нагадує: усе, що ви зараз введете, виконується **там**. Наприклад, `Get-PSDrive C` покаже диск C бухгалтерського комп’ютера, а не вашого. Повернутися до себе — команда `Exit-PSSession`.

**Надіслати команду кільком комп’ютерам: `Invoke-Command`.** Команди передаються у фігурних дужках, як блок у `Where-Object` чи `foreach`:

```powershell
Invoke-Command -ComputerName PC-BUH-01, PC-BUH-02, PC-KADRY-01 -ScriptBlock {
    $disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
    [math]::Round($disk.FreeSpace / 1GB, 1)
}
```

Команда виконується на всіх трьох комп’ютерах **одночасно**, а результати приходять разом. До кожного результату PowerShell сам додає властивість `PSComputerName` — назву комп’ютера, звідки він прийшов. Тому, якщо блок повертає об’єкти, з них легко зробити спільну таблицю:

```powershell
Invoke-Command -ComputerName PC-BUH-01, PC-BUH-02, PC-KADRY-01 -ScriptBlock {
    Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
} | Select-Object PSComputerName, @{ Name = "FreeGB"; Expression = { [math]::Round($_.FreeSpace / 1GB, 1) } }
```

```text
PSComputerName FreeGB
-------------- ------
PC-BUH-01         4,2
PC-KADRY-01      61,8
PC-BUH-02        12,5
```

Порядок рядків щоразу може бути іншим: хто з комп’ютерів відповів першим, той і вгорі. Якщо порядок важливий, додайте `Sort-Object PSComputerName`.

| Спосіб | Коли зручний |
|---|---|
| `Enter-PSSession` | Розібратися з проблемою на **одному** комп’ютері, вводячи команди по черзі |
| `Invoke-Command` | Виконати те саме на **багатьох** комп’ютерах або в скрипті |

### 3. Що для цього потрібно

Віддалене керування за замовчуванням **вимкнене** у Windows 10 і 11 (на серверних версіях Windows воно ввімкнене). Щоб воно запрацювало, мають виконуватися всі умови:

- **На комп’ютері, яким керують**, адміністратор один раз виконав `Enable-PSRemoting`. Ця команда запускає службу WinRM і відкриває для неї доступ у брандмауері. На комп’ютері, **з якого** керують, нічого вмикати не треба.
- **Мережа позначена як приватна або доменна.** У мережі, позначеній у Windows як **загальнодоступна** (кафе, готель), `Enable-PSRemoting` на Windows 10 і 11 за замовчуванням відмовиться працювати.
- **У вас є права адміністратора на тому комп’ютері.** Звичайному користувачеві віддалений доступ за замовчуванням не дозволено.
- **Комп’ютери «довіряють» один одному.** В офісі, де всі комп’ютери входять у спільний **домен** (єдину систему облікових записів організації), це виконується саме собою. Між домашніми комп’ютерами, що не входять у домен, доведеться додатково налаштовувати «довірені комп’ютери» (`TrustedHosts`) і щоразу вводити пароль. Це складніше і менш безпечно.

Тому віддалене керування — інструмент для робочої мережі, яку налаштовує адміністратор. Найімовірніше, саме там ви його й побачите.

### 4. Безпека і що робити вдома

> [!WARNING]
> Не вмикайте віддалене керування на домашньому комп’ютері «про всяк випадок». `Enable-PSRemoting` відкриває на комп’ютері «двері», через які можна виконувати будь-які команди, і його потрібно правильно захищати. А `Disable-PSRemoting` скасовує не всі зміни, які зробила команда вмикання: частину налаштувань доведеться прибирати вручну.

Якщо ви хочете допомогти батькам чи друзям з їхнім комп’ютером, є простіший і безпечніший спосіб: вбудована в Windows 10 і 11 програма **Швидка допомога** (Quick Assist). Відкривається вона клавішами **Ctrl + Win + Q** або через меню **Пуск**. Ви, як помічник, вибираєте допомогу іншій людині й отримуєте одноразовий код, людина вводить його у себе, і ви бачите її екран. Керувати ним ви зможете лише тоді, коли вона це дозволить. Помічникові потрібен обліковий запис Microsoft, а людині, якій допомагають, — ні.

> [!CAUTION]
> Шахраї часто телефонують від імені «служби підтримки Microsoft» або банку і просять відкрити Швидку допомогу. Дозволяйте підключення лише людині, якій ви **самі** звернулися по допомогу. Microsoft ніколи не телефонує першою з проханням дати доступ до комп’ютера.

> [!NOTE]
> **PowerShell 7** уміє віддалене керування ще й через **SSH** — спосіб, яким здавна керують комп’ютерами з Linux і macOS. Так можна керувати комп’ютерами з різними системами з одного вікна. Для звичайного користувача Windows це не потрібно.

## Що ви можете побачити замість результату

### ❌ На комп’ютері не ввімкнено віддалене керування

```powershell
Enter-PSSession -ComputerName PC-BUH-01
```

```text
Enter-PSSession : Connecting to remote server PC-BUH-01 failed with the following error message : WinRM cannot
complete the operation. Verify that the specified computer name is valid, that the computer is accessible over the
network, and that a firewall exception for the WinRM service is enabled and allows access from this computer. ...
```

**Чому:** на `PC-BUH-01` не виконали `Enable-PSRemoting`, або комп’ютер вимкнений, або назву написано з помилкою. Повідомлення перелічує всі три причини: перевіряйте їх по черзі. Перевірити, чи комп’ютер узагалі доступний у мережі, можна `Test-Connection` з [уроку 28](../07-kompyuter-pid-kontrolem/28-merezha-ta-internet.md#3-хто-відповідає-test-connection).

---

### ❌ Вмикання в загальнодоступній мережі

```powershell
Enable-PSRemoting
```

```text
Set-WSManQuickConfig : ... WinRM firewall exception will not work since one of the network connection types on this
machine is set to Public. Change the network connection type to either Domain or Private and try again.
```

**Чому:** Windows захищає вас: у загальнодоступній мережі (кафе, готель, вокзал) відкривати «двері» для віддалених команд небезпечно. Це правильна поведінка, а не помилка, яку треба обходити.

## Підсумок

| Що | Як |
|---|---|
| Працювати на іншому комп’ютері | `Enter-PSSession -ComputerName назва`, вихід — `Exit-PSSession` |
| Одна команда на багатьох комп’ютерах | `Invoke-Command -ComputerName назва1, назва2 -ScriptBlock { ... }` |
| Звідки прийшов результат | властивість `PSComputerName` |
| Дозволити керувати цим комп’ютером | `Enable-PSRemoting` (адміністратор, лише за потреби) |
| Допомогти рідним з комп’ютером | програма **Швидка допомога** |

## Перевір себе (~5 хв)

1. На якому комп’ютері виконується команда з блоку `-ScriptBlock` у `Invoke-Command`?
2. Як зрозуміти, що ви зараз працюєте на іншому комп’ютері після `Enter-PSSession`?
3. На якому з двох комп’ютерів потрібно виконати `Enable-PSRemoting`: на тому, з якого керують, чи на тому, яким керують?
4. Як дізнатися, з якого комп’ютера прийшов кожен рядок результату `Invoke-Command`?
5. Чим краще скористатися, щоб допомогти мамі налаштувати її ноутбук через інтернет?

<details>
<summary>Відповіді</summary>

1. На віддаленому, тобто на кожному з перелічених у `-ComputerName`. Вам повертається лише результат.
2. На початку запрошення з’являється назва комп’ютера в квадратних дужках, наприклад `[PC-BUH-01]: PS C:\...>`.
3. На тому, **яким** керують. На комп’ютері, з якого надсилають команди, нічого вмикати не треба.
4. За властивістю `PSComputerName`, яку PowerShell додає до кожного результату.
5. Програмою **Швидка допомога**: вона не потребує налаштувань, а бачити екран і керувати ним можна лише з дозволу людини, якій допомагають.

</details>

## Джерела

- [about_Remote](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_remote?view=powershell-5.1)
- [about_Remote_Requirements](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_remote_requirements?view=powershell-5.1)
- [Enter-PSSession](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/enter-pssession?view=powershell-5.1)
- [Invoke-Command](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/invoke-command?view=powershell-5.1)
- [Enable-PSRemoting](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/enable-psremoting?view=powershell-5.1)
- [Disable-PSRemoting](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/disable-psremoting?view=powershell-5.1)
- [PowerShell remoting over SSH](https://learn.microsoft.com/powershell/scripting/security/remoting/ssh-remoting-in-powershell)
- [Use Quick Assist to help users](https://learn.microsoft.com/windows/client-management/client-tools/quick-assist)

---
[← Модуль 7](../07-kompyuter-pid-kontrolem/README.md) · [Зміст курсу](../../README.md) · [Модуль 9. Фінальний проєкт →](../09-finalnyi-proekt/README.md)
