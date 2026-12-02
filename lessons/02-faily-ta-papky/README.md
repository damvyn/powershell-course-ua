# Модуль 2. Файли та папки

У цьому модулі ви навчитеся ходити папками, створювати, копіювати й безпечно видаляти файли, читати й записувати текстові файли без «кракозябрів», а також дізнаєтеся, що в PowerShell «диском» буває не лише `C:`.

| Урок | Тема | Час |
|---|---|---|
| [5](05-perekhodymo-papkamy.md) | Переходимо папками | ~30 хв |
| [6](06-stvoryuyemo-kopiyuyemo-vydalyayemo.md) | Створюємо, копіюємо, видаляємо | ~30 хв |
| [7](07-tekstovi-faily.md) | Текстові файли | ~30 хв |
| [8](08-dysky-powershell.md) | Диски PowerShell | ~30 хв |
| [Тест](#підсумковий-тест-модуля-2) | 5 питань і 5 практичних завдань | ~20 хв |

## Підсумковий тест модуля 2

Спершу виконайте все самостійно і лише потім розгортайте відповіді. Якщо помилилися, поверніться до уроку, вказаного в дужках.

> [!WARNING]
> Практичні завдання створюють і видаляють файли. Виконуйте їх лише в папці `PS-Kurs`: перед початком запустіть `Set-Location $HOME\PS-Kurs`.

### Питання

**1.** Ви в папці `C:\Users\Olena\Documents\Звіти`. Куди вас переведе команда `Set-Location ..\..\Downloads`? *([урок 5](05-perekhodymo-papkamy.md#2-де-я-зараз-і-як-перейти-в-іншу-папку))*

**2.** Чому команда `Set-Location $HOME\Робочий стіл` не працює, хоча у Провіднику папка називається саме так? *([урок 5](05-perekhodymo-papkamy.md#-українська-назва-системної-папки))*

**3.** Колега запустив `Remove-Item "Старі звіти" -Recurse` і зрозумів, що видалив не ту папку. Чи можна відновити її з Кошика? Як було б правильно? *([урок 6](06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#4-видаляємо-remove-item))*

**4.** Що не так у цій команді і що з’явиться у файлі `лист.txt` на деяких комп’ютерах? *([урок 7](07-tekstovi-faily.md#5-що-таке-кодування-і-звідки-кракозябри))*

```powershell
Set-Content -Path "лист.txt" -Value "Шановний клієнте"
```

**5.** Яка різниця між `Get-ChildItem Env` і `Get-ChildItem Env:`? *([урок 8](08-dysky-powershell.md#2-змінні-середовища-диск-env))*

<details>
<summary>Відповіді на питання</summary>

1. До `C:\Users\Olena\Downloads`: перше `..` веде в `Documents`, друге — в `C:\Users\Olena`, а звідти в `Downloads`.
2. Справжня назва папки англійська — `Desktop`. Провідник лише показує її українською. Правильно: `Set-Location $HOME\Desktop` (або через `[Environment]::GetFolderPath('Desktop')`, якщо Робочий стіл перенесено в OneDrive).
3. Ні, `Remove-Item` видаляє повз Кошик. Правильно спершу запустити команду з `-WhatIf`, прочитати, що буде видалено, і лише потім запускати без `-WhatIf`.
4. Бракує `-Encoding UTF8`. Без нього Windows PowerShell 5.1 записує файл за старою таблицею Windows, і на комп’ютерах, де вона не українська, у файлі замість літер будуть знаки питання `??????? ???????`.
5. `Env` без двокрапки — це звичайна папка в поточній папці (найімовірніше, її немає, і буде помилка). `Env:` — диск зі змінними середовища.

</details>

### Практичні завдання

**Завдання 1.** Перейдіть у папку «Завантаження» і виведіть лише ZIP-архіви, що там лежать. Потім поверніться в `PS-Kurs` і перевірте, де ви, командою `Get-Location`. *([урок 5](05-perekhodymo-papkamy.md#2-де-я-зараз-і-як-перейти-в-іншу-папку))*

<details>
<summary>Розв’язок</summary>

```powershell
Set-Location $HOME\Downloads
Get-ChildItem *.zip
Set-Location $HOME\PS-Kurs
Get-Location
```

</details>

**Завдання 2.** Створіть папку `Домашнє\Квитанції` і в ній три порожні файли: `газ.pdf`, `світло.pdf`, `вода.pdf`. Скопіюйте всю папку `Домашнє` разом із вмістом у `Домашнє-резерв` і перевірте, що файли в копії є. *([урок 6](06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#2-копіюємо-copy-item))*

<details>
<summary>Розв’язок</summary>

```powershell
New-Item -ItemType Directory -Path "Домашнє\Квитанції"
New-Item -ItemType File -Path "Домашнє\Квитанції\газ.pdf"
New-Item -ItemType File -Path "Домашнє\Квитанції\світло.pdf"
New-Item -ItemType File -Path "Домашнє\Квитанції\вода.pdf"
Copy-Item -Path "Домашнє" -Destination "Домашнє-резерв" -Recurse
Get-ChildItem "Домашнє-резерв" -Recurse
```

Якщо в копії немає файлів, ви забули `-Recurse`.

</details>

**Завдання 3.** Видаліть із папки `Домашнє-резерв\Квитанції` лише файли, назва яких починається на «с» або «в». Спершу перевірте команду з `-WhatIf`. *([уроки 5](05-perekhodymo-papkamy.md#3-що-лежить-у-папці-get-childitem) і [6](06-stvoryuyemo-kopiyuyemo-vydalyayemo.md#4-видаляємо-remove-item))*

<details>
<summary>Підказка</summary>

Квадратні дужки в масці означають «один із цих символів»: `[ab]*` — усе, що починається на `a` або `b`.

</details>

<details>
<summary>Розв’язок</summary>

```powershell
Remove-Item -Path "Домашнє-резерв\Квитанції\[св]*.pdf" -WhatIf
Remove-Item -Path "Домашнє-резерв\Квитанції\[св]*.pdf"
```

`-WhatIf` має показати лише `світло.pdf` і `вода.pdf`.

</details>

**Завдання 4.** Створіть файл `журнал.txt` з рядком «Початок роботи», допишіть до нього ще два рядки з будь-якими подіями і виведіть **лише останній** рядок. Український текст має відображатися правильно. *([урок 7](07-tekstovi-faily.md#3-читаємо-файл-get-content))*

<details>
<summary>Розв’язок</summary>

```powershell
Set-Content -Path "журнал.txt" -Value "Початок роботи" -Encoding UTF8
Add-Content -Path "журнал.txt" -Value "Оплачено рахунок за газ" -Encoding UTF8
Add-Content -Path "журнал.txt" -Value "Надіслано звіт" -Encoding UTF8
Get-Content -Path "журнал.txt" -Encoding UTF8 -Tail 1
```

</details>

**Завдання 5.** Збережіть у файл `про-компютер.txt` три рядки: ім’я користувача, ім’я комп’ютера і відомості про диск C (`Get-PSDrive C`). Відкрийте файл у Блокноті. *([уроки 7](07-tekstovi-faily.md#4-зберігаємо-результат-команди-у-файл--і-) і [8](08-dysky-powershell.md#1-які-диски-бачить-powershell-get-psdrive))*

<details>
<summary>Розв’язок</summary>

```powershell
$env:USERNAME > про-компютер.txt
$env:COMPUTERNAME >> про-компютер.txt
Get-PSDrive C >> про-компютер.txt
notepad про-компютер.txt
```

Тут зручно використати `>` і `>>`: вони записують у файл усе, що команда вивела б на екран, разом із таблицею від `Get-PSDrive`.

</details>

---
[← Урок 8](08-dysky-powershell.md) · [Зміст курсу](../../README.md) · [Модуль 3. Об’єкти та конвеєр →](../03-obyekty-ta-konveyer/09-use-ye-obyektom.md)
