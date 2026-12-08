# Урок 12. Гарний вивід і підрахунки

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 11](11-filtruyemo-dani.md), [навчальні файли](../navchalni-faily.md)

## Що ви вмітимете після уроку

- показувати результат таблицею або списком (`Format-Table`, `Format-List`);
- переглядати й фільтрувати дані у вікні з таблицею (`Out-GridView`);
- рахувати кількість, суму, середнє, найбільше й найменше (`Measure-Object`);
- групувати однакові об’єкти (`Group-Object`);
- показувати розмір у мегабайтах замість байтів.

## Ситуація з життя

Ви хочете знати, скільки місця займають фото в «Зображеннях», яких файлів у «Завантаженнях» найбільше (PDF? відео? інсталятори?) і бачити розміри в зрозумілих мегабайтах, а не в мільйонах байтів. Провідник такої зведеної інформації не дає.

## Пояснення (~15 хв)

Як і в попередніх уроках, працюємо в навчальній папці:

```powershell
Set-Location $HOME\PS-Kurs\Lab
```

### 1. Таблиця чи список: Format-Table, Format-List

PowerShell сам вирішує, як показати результат: таблицею, якщо властивостей мало, або списком, якщо багато. Але ви можете вибрати самі.

**Таблиця з потрібними стовпцями.** П’ять найбільших файлів у «Завантаженнях»: назва, розмір і повний шлях:

```powershell
Get-ChildItem Downloads -File | Sort-Object Length -Descending | Select-Object -First 5 | Format-Table Name, Length, FullName -AutoSize
```

`-AutoSize` підганяє ширину стовпців під вміст, щоб текст не обрізався трикрапкою `...`.

**Список: кожна властивість з нового рядка.** Зручно, коли об’єкт один, а властивостей багато. Усе про найбільший файл у «Завантаженнях»:

```powershell
Get-ChildItem Downloads -File | Sort-Object Length -Descending | Select-Object -First 1 | Format-List *
```

Зірочка `*` означає «усі властивості». Так видно навіть ті, що не показуються за замовчуванням.

> [!IMPORTANT]
> Команди `Format-*` перетворюють об’єкти на «картинку» для екрана. Після них об’єктів уже немає, тому **`Format-Table` і `Format-List` ставте лише в самому кінці конвеєра**. Після них не можна сортувати, фільтрувати чи рахувати. Дозволені лише команди `Out-*`, наприклад `Out-File`, щоб записати таблицю в текстовий файл (див. «Типові помилки»).

### 2. Вікно з таблицею: Out-GridView

```powershell
Get-ChildItem Downloads -File | Out-GridView
```

Відкриється окреме вікно з таблицею. У ньому можна:

- клацнути заголовок стовпця, щоб відсортувати;
- ввести текст у поле **Filter** угорі, щоб швидко знайти рядок;
- натиснути **Add criteria**, щоб додати умову фільтра мишкою.

Закрийте вікно хрестиком, коли закінчите.

> [!NOTE]
> **PowerShell 7:** `Out-GridView` працює лише у Windows. Його прибрали в PowerShell 6 і повернули у версії 7.0, тож у старих статтях можна прочитати, що його немає.

### 3. Підрахунки: Measure-Object

Скільки файлів у «Завантаженнях»:

```powershell
Get-ChildItem Downloads -File | Measure-Object
```

```text
Count    : 20
Average  :
Sum      :
Maximum  :
Minimum  :
Property :
```

Скільки вони займають разом, а також найбільший і середній розмір:

```powershell
Get-ChildItem Downloads -File | Measure-Object -Property Length -Sum -Average -Maximum
```

```text
Count    : 20
Average  : 11853363,2
Sum      : 237067264
Maximum  : 52428800
Minimum  :
Property : Length
```

> **PowerShell 7:** у таблиці буде ще рядок `StandardDeviation` (стандартне відхилення). На нього можна не зважати.

> [!TIP]
> Щоб отримати суму одразу в мегабайтах або гігабайтах, візьміть результат у дужки і поділіть на `1MB` чи `1GB`:
> ```powershell
> (Get-ChildItem Downloads -File | Measure-Object -Property Length -Sum).Sum / 1MB
> ```
> ```text
> 226,0849609375
> ```
> Тобто приблизно 226 МБ.

### 4. Групування: Group-Object

Яких файлів у «Завантаженнях» найбільше:

```powershell
Get-ChildItem Downloads -File | Group-Object Extension | Sort-Object Count -Descending
```

```text
Count Name                      Group
----- ----                      -----
    5 .pdf                      {Інструкція_пральна_машина.pdf, Довідка_з_роботи.pdf, ...}
    3 .zip                      {Архів_документів_2023.zip, Музика.zip, Фото_з_весілля.zip}
...
```

Найбільше в навчальних «Завантаженнях» PDF-файлів, потім архівів. Далі йдуть розширення з двома файлами і з одним.

`Count` — скільки файлів у групі, `Name` — за чим згруповано (тут розширення), `Group` — самі файли.

> [!NOTE]
> **PowerShell 7:** `Group-Object` одразу сортує групи за назвою (`Name`). У 5.1 групи йдуть у тому порядку, у якому вперше трапилися. Якщо потрібен певний порядок, у будь-якій версії додавайте `Sort-Object`, як у прикладі вище.

### 5. Розмір у мегабайтах: обчислюваний стовпець

`Length` у байтах читати незручно. `Select-Object` уміє створити **новий стовпець**, значення якого обчислюється для кожного об’єкта:

```powershell
Get-ChildItem Downloads -File |
    Sort-Object Length -Descending |
    Select-Object -First 7 Name, @{ Name = "SizeMB"; Expression = { [math]::Round($_.Length / 1MB, 1) } }
```

```text
Name                         SizeMB
----                         ------
Фото_з_весілля.zip               50
Windows11.iso                    40
Відео_з_відпустки.mp4            30
Музика.zip                       28
printer_driver.exe               25
Архів_документів_2023.zip        22
Презентація.pptx                 15
```

Як читати запис `@{ ... }`:

- `Name = "SizeMB"` — назва нового стовпця. Пишіть її англійською, як і назви інших властивостей (`Name`, `Length`). Як показати на екрані український заголовок, ви дізнаєтеся в [уроці 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#таблиця-з-українськими-заголовками);
- `Expression = { ... }` — як обчислити значення. `$_` — поточний файл, як у `Where-Object`;
- `[math]::Round(число, 1)` — округлити до одного знака після коми.

> [!TIP]
> Цей запис довгий, але його не треба запам’ятовувати. Скопіюйте його собі в нотатки й підставляйте потрібну властивість і дільник (`1KB`, `1MB`, `1GB`).

## Типові помилки

### ❌ Format-Table посеред конвеєра

```powershell
Get-ChildItem Downloads -File | Format-Table Name, Length | Measure-Object Length -Sum
```

```text
Measure-Object : The property "Length" cannot be found in the input for any objects.
```

**Чому:** `Format-Table` повертає не файли, а службові об’єкти для малювання таблиці на екрані. Наступна команда отримує саме їх, а властивості `Length` у них немає.

> **PowerShell 7:** тут помилки не буде: команда мовчки нічого не поверне. Це навіть гірше, тож правило те саме: `Format-Table` лише в кінці.

### ✅ Правильно

Рахуйте, сортуйте й фільтруйте **до** `Format-Table`, а її ставте лише в кінець:

```powershell
Get-ChildItem Downloads -File | Measure-Object Length -Sum
Get-ChildItem Downloads -File | Sort-Object Length -Descending | Format-Table Name, Length -AutoSize
```

Після `Format-Table` можна поставити лише команди `Out-*`. Наприклад, щоб зберегти таблицю в текстовий файл ([урок 7](../02-faily-ta-papky/07-tekstovi-faily.md#4-зберігаємо-результат-команди-у-файл--і-)):

```powershell
Get-ChildItem Downloads -File | Format-Table Name, Length -AutoSize | Out-File завантаження.txt
```

---

### ❌ Сума без `-Property`

```powershell
Get-ChildItem Downloads -File | Measure-Object -Sum
```

```text
Measure-Object : Input object "player_setup.exe" is not numeric.
```

**Чому:** без `-Property` команда намагається додати самі файли, а не їх розміри. Файл — не число.

### ✅ Правильно

```powershell
Get-ChildItem Downloads -File | Measure-Object -Property Length -Sum
```

---

### ❌ Обрізані стовпці

```powershell
Get-ChildItem Downloads -File | Select-Object FullName, Length, LastWriteTime
```

Довгі шляхи в стовпці `FullName` закінчуються трикрапкою `...`, або PowerShell показує результат списком замість таблиці.

**Чому:** вікну бракує ширини, щоб показати всі стовпці повністю.

### ✅ Правильно

Залиште менше стовпців, додайте `-AutoSize` або подивіться результат у вікні:

```powershell
Get-ChildItem Downloads -File | Format-Table FullName, Length -AutoSize
Get-ChildItem Downloads -File | Select-Object FullName, Length, LastWriteTime | Out-GridView
```

## Підсумок

| Команда | Що робить |
|---|---|
| `Format-Table Влас1, Влас2 -AutoSize` | Таблиця (лише в кінці конвеєра) |
| `Format-List *` | Усі властивості списком |
| `Out-GridView` | Вікно з таблицею, сортуванням і фільтром |
| `Measure-Object` | Кількість об’єктів |
| `Measure-Object -Property Length -Sum -Average -Maximum` | Сума, середнє, максимум |
| `Group-Object Властивість` | Групує однакові значення |
| `@{ Name = "..."; Expression = { ... } }` | Обчислюваний стовпець у `Select-Object` |

## Перевір себе (~5 хв)

1. Чому `Format-Table` не можна ставити перед `Measure-Object`?
2. Яка команда покаже **всі** властивості одного файлу?
3. Як дізнатися, скільки процесів зараз запущено?
4. Що покаже стовпець `Count` після `Group-Object Extension`?
5. Навіщо ділити `Length` на `1MB`?

<details>
<summary>Відповіді</summary>

1. `Format-Table` перетворює об’єкти на службові об’єкти для екрана. У них немає властивостей ваших даних, наприклад `Length`, тож рахувати нічого.
2. `Get-Item шлях | Format-List *`.
3. `Get-Process | Measure-Object` (стовпець `Count`).
4. Скільки файлів з кожним розширенням.
5. Щоб отримати розмір у мегабайтах замість байтів.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Порахуйте, скільки служб Windows зараз запущено.

<details>
<summary>Розв’язок</summary>

```powershell
Get-Service | Where-Object Status -eq Running | Measure-Object
```

</details>

**Завдання 2.** Дізнайтеся, скільки мегабайтів займають усі фото `.jpg` у навчальній папці `Pictures` разом із вкладеними папками.

<details>
<summary>Розв’язок</summary>

```powershell
(Get-ChildItem $HOME\PS-Kurs\Lab\Pictures -Filter *.jpg -Recurse | Measure-Object -Property Length -Sum).Sum / 1MB
```

```text
20,01953125
```

П’ять фото займають трохи більше за 20 МБ. Для своїх справжніх фото замініть шлях на `$HOME\Pictures` і поділіть на `1GB`: там, найімовірніше, рахунок іде на гігабайти.

</details>

**Завдання 3** ⭐. Згрупуйте файли з навчальних «Завантажень» за розширенням і для кожної групи покажіть розширення, кількість файлів і загальний розмір у МБ. Відкрийте результат в `Out-GridView`.

<details>
<summary>Підказка</summary>

У кожної групи є властивість `Group` — це файли групи. Їх можна передати в `Measure-Object` всередині обчислюваного стовпця: `($_.Group | Measure-Object Length -Sum).Sum`.

</details>

<details>
<summary>Розв’язок</summary>

```powershell
Get-ChildItem Downloads -File |
    Group-Object Extension |
    Select-Object Name, Count, @{ Name = "TotalMB"; Expression = { [math]::Round(($_.Group | Measure-Object Length -Sum).Sum / 1MB, 1) } } |
    Out-GridView
```

У вікні клацніть заголовок `TotalMB`, щоб побачити, які файли займають найбільше місця. На першому місці будуть архіви `.zip`: рівно 100 МБ.

</details>

## Джерела

- [Using Format commands to change output view](https://learn.microsoft.com/powershell/scripting/samples/using-format-commands-to-change-output-view)
- [Format-Table](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/format-table?view=powershell-5.1)
- [Format-List](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/format-list?view=powershell-5.1)
- [Out-GridView](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/out-gridview?view=powershell-5.1)
- [Measure-Object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/measure-object?view=powershell-5.1)
- [Group-Object](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/group-object?view=powershell-5.1)
- [Select-Object — обчислювані властивості](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_calculated_properties?view=powershell-5.1)
- [Out-File](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/out-file?view=powershell-5.1)
- [Differences between Windows PowerShell 5.1 and PowerShell 7.x](https://learn.microsoft.com/powershell/scripting/whats-new/differences-from-windows-powershell)

---
[← Урок 11](11-filtruyemo-dani.md) · [Зміст курсу](../../README.md) · [Тест модуля 3 →](README.md#підсумковий-тест-модуля-3)
