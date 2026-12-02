# Урок 11. Фільтруємо дані

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 10](10-konveyer.md), [навчальні файли](../navchalni-faily.md)

## Що ви вмітимете після уроку

- залишати в конвеєрі лише ті об’єкти, що відповідають умові (`Where-Object`);
- порівнювати числа, текст і дати операторами `-eq`, `-gt`, `-lt`, `-like`, `-match`;
- поєднувати кілька умов через `-and`, `-or`, `-not`;
- знаходити великі й давні файли, щоб звільнити місце.

## Ситуація з життя

У «Завантаженнях» роками збираються інсталятори й архіви. Хочеться знайти файли, **більші за 20 МБ**, яких ви **не відкривали понад пів року**. Сортування з [уроку 10](10-konveyer.md#2-сортуємо-sort-object) тут не допоможе: потрібен фільтр за двома умовами одночасно.

## Пояснення (~15 хв)

Як і в [уроці 10](10-konveyer.md#пояснення-15-хв), працюємо в навчальній папці, де `Downloads` — навчальні «Завантаження»:

```powershell
Set-Location $HOME\PS-Kurs\Lab
```

Приклади нижче показують результати для навчальних файлів, створених **сьогодні**. Якщо ви створили їх кілька днів тому, умови з датами можуть дати трохи інший список: просто [створіть файли заново](../navchalni-faily.md#повернути-все-як-було).

### 1. Where-Object і `$_`

Почнемо з першої умови нашого завдання: файли, більші за 20 МБ.

> [!IMPORTANT]
> У PowerShell для порівняння **не використовують** звичні знаки `=`, `>` і `<`. Замість них пишуть оператори з дефісом: `-eq`, `-gt`, `-lt`. Знак `=` означає «присвоїти значення», а `>` — «записати у файл» ([урок 7](../02-faily-ta-papky/07-tekstovi-faily.md#4-зберігаємо-результат-команди-у-файл--і-)). Що буде, якщо їх переплутати, дивіться в «Типових помилках».

> [!TIP]
> PowerShell розуміє скорочення розмірів: `1KB`, `20MB`, `2GB`. Пишіть їх **без пробілу**. `20MB` — це 20 971 520 байтів, рахувати самому не треба.

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.Length -gt 20MB }
```

Що тут відбувається:

1. `Get-ChildItem` знаходить усі файли в «Завантаженнях». Кожен файл — це окремий об’єкт з властивостями `Name`, `Length`, `LastWriteTime` тощо ([урок 9](09-use-ye-obyektom.md#1-що-таке-обєкт)).
2. Конвеєр передає ці об’єкти в `Where-Object` **не всі разом, а по одному**, як деталі на конвеєрі.
3. Кожен файл, що надійшов, `Where-Object` кладе в спеціальну змінну `$_`. Тому `$_` щоразу означає **той файл, який перевіряється саме зараз**.
4. Для цього файлу `Where-Object` виконує умову у фігурних дужках. Якщо вона правдива (`True`), файл іде далі конвеєром. Якщо хибна (`False`), файл відкидається.
5. Потім надходить наступний файл, `$_` тепер означає вже його, і все повторюється, доки файли не закінчаться.

Ось як це виглядає для трьох навчальних файлів:

| Файл, що надійшов у `$_` | `$_.Length` | `$_.Length -gt 20MB` | Результат |
|---|---|---|---|
| `Договір_оренди.pdf` | 839 680 (820 КБ) | `False` | відкинуто |
| `Windows11.iso` | 41 943 040 (40 МБ) | `True` | пропущено далі |
| `мем.jpg` | 307 200 (300 КБ) | `False` | відкинуто |

З цих трьох на екран потрапить лише `Windows11.iso`. А всього у навчальних «Завантаженнях» більших за 20 МБ файлів шість:

```text
    Directory: C:\Users\Andrii\PS-Kurs\Lab\Downloads

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        12.07.2025     12:30       26214400 printer_driver.exe
-a----        20.10.2025     12:30       41943040 Windows11.iso
-a----        24.12.2024     12:30       23068672 Архів_документів_2023.zip
-a----        19.03.2026     12:30       31457280 Відео_з_відпустки.mp4
-a----        30.09.2025     12:30       29360128 Музика.zip
-a----        27.07.2026     12:30       52428800 Фото_з_весілля.zip
```

Як читати запис:

- `{ ... }` — фігурні дужки, у яких записана умова;
- `$_` — поточний об’єкт (тут — файл), який `Where-Object` отримав від попередньої команди. `$_.Length` — його розмір;
- `-gt` — оператор «більше» (**g**reater **t**han);
- `20MB` — 20 мегабайтів.

Разом: «пропусти файл, якщо його розмір більший за 20 МБ».

### 2. Оператори порівняння

| Оператор | Означає | Англійською | Приклад |
|---|---|---|---|
| `-eq` | дорівнює | **eq**ual | `$_.Extension -eq ".pdf"` |
| `-ne` | не дорівнює | **n**ot **e**qual | `$_.Extension -ne ".tmp"` |
| `-gt` | більше | **g**reater **t**han | `$_.Length -gt 20MB` |
| `-ge` | більше або дорівнює | **g**reater or **e**qual | `$_.Length -ge 1GB` |
| `-lt` | менше | **l**ess **t**han | `$_.LastWriteTime -lt (Get-Date).AddMonths(-6)` |
| `-le` | менше або дорівнює | **l**ess or **e**qual | `$_.Length -le 1KB` |
| `-like` | схоже на маску з `*` і `?` | like | `$_.Name -like "*звіт*"` |
| `-match` | відповідає шаблону | match | `$_.Name -match "2026"` |

Порівняння тексту за замовчуванням **не розрізняє** великі й малі літери: `"PDF" -eq "pdf"` дає `True`.

Тепер друга умова нашого завдання: файли, які не змінювали понад пів року. `(Get-Date).AddMonths(-6)` — це дата пів року тому ([урок 9](09-use-ye-obyektom.md#4-виконуємо-дію-методи)), а `-lt` («менше») для дат означає «раніше»:

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.LastWriteTime -lt (Get-Date).AddMonths(-6) }
```

> [!NOTE]
> Дата останнього **відкриття** файлу (`LastAccessTime`) у Windows часто не оновлюється, щоб не сповільнювати диск, тому ми перевіряємо дату останньої **зміни** (`LastWriteTime`). Для інсталяторів і архівів у «Завантаженнях» це майже завжди дата, коли файл завантажили.

**Спробуйте самі:**

1. Порівняйте обидві дати для перших трьох навчальних файлів:

```powershell
Get-ChildItem Downloads -File | Select-Object -First 3 -Property Name, LastWriteTime, LastAccessTime
```

```text
Name               LastWriteTime       LastAccessTime
----               -------------       --------------
player_setup.exe   04.11.2026 12:30:02 24.11.2026 12:30:01
printer_driver.exe 12.07.2025 12:30:02 24.11.2026 12:30:01
screenshot_1.png   16.11.2026 12:30:02 24.11.2026 12:30:01
```

Жоден із цих файлів ви не відкривали, а `LastAccessTime` в усіх — день, коли ви створили навчальні файли. Зі справжніми файлами буває й навпаки: файл відкривали вчора, а дата не оновилася. Саме тому фільтрувати за `LastAccessTime` ненадійно.

2. Тепер навпаки: знайдіть файли, які з’явилися в «Завантаженнях» за останні 7 днів. Це все, що ви завантажили цього тижня:

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.LastWriteTime -gt (Get-Date).AddDays(-7) }
```

У навчальних «Завантаженнях» таких файлів чотири: `screenshot_2.png`, `Довідка_з_роботи.pdf`, `мем.jpg` і `Рахунок_листопад.pdf`.

`-gt` («більше») для дат означає «пізніше».

### 3. Кілька умов: -and, -or, -not

| Оператор | Означає |
|---|---|
| `-and` | обидві умови правдиві |
| `-or` | хоча б одна умова правдива |
| `-not` | навпаки: правдиве стає хибним |

Тепер з’єднаємо обидві умови із завдання на початку уроку — файли великі **і** давні:

```powershell
Get-ChildItem Downloads -File |
    Where-Object { ($_.Length -gt 20MB) -and ($_.LastWriteTime -lt (Get-Date).AddMonths(-6)) } |
    Select-Object Name, Length, LastWriteTime
```

```text
Name                        Length LastWriteTime
----                        ------ -------------
printer_driver.exe        26214400 12.07.2025 12:30:02
Windows11.iso             41943040 20.10.2025 12:30:02
Архів_документів_2023.zip 23068672 24.12.2024 12:30:02
Відео_з_відпустки.mp4     31457280 19.03.2026 12:30:02
Музика.zip                29360128 30.09.2025 12:30:02
```

З шести великих файлів залишилося п’ять: `Фото_з_весілля.zip` завантажено лише чотири місяці тому, тому він не пройшов другу умову. Ці п’ять файлів разом займають 145 МБ.

> [!TIP]
> Круглі дужки навколо кожної умови не обов’язкові: без них команда спрацює так само. Але вони значно полегшують читання довгих виразів: одразу видно, де закінчується одна умова й починається інша. У курсі ми завжди братимемо умови в дужки.

А щоб побачити серед «Завантажень» лише інсталятори **або** архіви:

```powershell
Get-ChildItem Downloads -File | Where-Object { ($_.Extension -eq ".exe") -or ($_.Extension -eq ".zip") }
```

Результат: два інсталятори `.exe` і три архіви `.zip`.

### 4. Коротший запис

Для простої умови з однією властивістю можна обійтися без `{ }` і `$_`:

```powershell
Get-ChildItem Downloads -File | Where-Object Length -gt 20MB
```

Це те саме, що `Where-Object { $_.Length -gt 20MB }`. Але для кількох умов (`-and`, `-or`) або для обчислень на кшталт `(Get-Date).AddMonths(-6)` потрібен повний запис з фігурними дужками.

> [!TIP]
> Якщо команда має власний фільтр, використовуйте спершу його: він працює швидше. Наприклад, `Get-ChildItem -Filter *.pdf` швидше, ніж `Get-ChildItem | Where-Object { $_.Extension -eq ".pdf" }`, особливо у великих папках.

> [!NOTE]
> **PowerShell 7:** з’явилися короткі оператори з інших мов програмування: тернарний `умова ? так : ні` і `??` («якщо порожньо, то…»). У 5.1 їх немає. Для фільтрації вони не потрібні, у курсі ми обходимося без них.

## Типові помилки

### ❌ `>` замість `-gt`

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.Length > 20MB }
```

**Що сталося:** команда нічого не вивела, а в поточній папці з’явився файл з назвою `20MB`.

**Чому:** `>` — це не «більше», а перенаправлення у файл ([урок 7](../02-faily-ta-papky/07-tekstovi-faily.md#4-зберігаємо-результат-команди-у-файл--і-)). PowerShell записав розмір кожного файлу у файл `20MB`, а умова завжди виявлялася «порожньою», тому жоден файл фільтр не пройшов.

### ✅ Правильно

```powershell
Remove-Item .\20MB                        # прибираємо випадковий файл
Get-ChildItem Downloads -File | Where-Object { $_.Length -gt 20MB }
```

---

### ❌ `=` замість `-eq`

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.Extension = ".zip" }
```

```text
'Extension' is a ReadOnly property.
```

**Чому:** `=` означає «присвоїти». PowerShell спробував **змінити** розширення кожного файлу на `.zip`, але змінювати цю властивість не можна. З іншими об’єктами таке присвоєння могло б спрацювати й непомітно зіпсувати дані.

### ✅ Правильно

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.Extension -eq ".zip" }
```

---

### ❌ `-like` без зірочок

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.Name -like ".zip" }
```

**Що сталося:** порожній результат, хоча ZIP-архіви в «Завантаженнях» є.

**Чому:** без `*` оператор `-like` працює як `-eq`: шукає файл, назва якого **точно** дорівнює `.zip`.

### ✅ Правильно

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.Name -like "*.zip" }
```

---

### ❌ Пробіл у розмірі

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.Length -gt 20 MB }
```

```text
Unexpected token 'MB' in expression or statement.
```

**Чому:** `20 MB` з пробілом — це число `20` і незрозуміле слово `MB`.

### ✅ Правильно

Пишіть разом: `20MB`.

## Підсумок

| Що | Як |
|---|---|
| Фільтр | `... \| Where-Object { умова }` |
| Поточний об’єкт | `$_`, його властивість — `$_.Назва` |
| Порівняння | `-eq -ne -gt -ge -lt -le` |
| Пошук за маскою | `-like "*текст*"` |
| Кілька умов | `-and`, `-or`, `-not` |
| Розміри | `1KB`, `20MB`, `2GB` (без пробілу) |
| Дата в минулому | `(Get-Date).AddMonths(-6)` |
| Короткий запис | `Where-Object Length -gt 20MB` |

## Перевір себе (~5 хв)

1. Що означає `$_` у `Where-Object { $_.Length -gt 1MB }`?
2. Чому в умові не можна писати `>` замість `-gt`?
3. Яка умова знайде файли з розширенням `.jpg` **або** `.png`?
4. Чим `-like "звіт"` відрізняється від `-like "звіт*"`?
5. Як записати умову «файл змінено протягом останніх 7 днів»?

<details>
<summary>Відповіді</summary>

1. Поточний об’єкт у конвеєрі, тобто файл, який зараз перевіряється.
2. `>` записує результат у файл. Умова не спрацює, а в папці з’явиться зайвий файл.
3. `{ ($_.Extension -eq ".jpg") -or ($_.Extension -eq ".png") }`.
4. `"звіт"` знайде лише назву, що точно дорівнює «звіт», а `"звіт*"` — усі назви, що **починаються** зі «звіт».
5. `{ $_.LastWriteTime -gt (Get-Date).AddDays(-7) }`.

</details>

## Практика (~10 хв)

Усі завдання виконуйте в навчальній папці (`Set-Location $HOME\PS-Kurs\Lab`).

**Завдання 1** (легке). Знайдіть у навчальних «Завантаженнях» усі ZIP-архіви за допомогою `Where-Object`. Спробуйте і повний, і короткий запис.

<details>
<summary>Розв’язок</summary>

```powershell
Get-ChildItem Downloads -File | Where-Object { $_.Extension -eq ".zip" }
Get-ChildItem Downloads -File | Where-Object Extension -eq .zip
```

Обидві команди мають знайти три архіви.

</details>

**Завдання 2.** Знайдіть у навчальній папці `Pictures` (разом із вкладеними папками) усі фото `.jpg`, які більші за 4 МБ. Виведіть лише назву й розмір, від найбільшого до найменшого.

<details>
<summary>Розв’язок</summary>

```powershell
Get-ChildItem Pictures -Filter *.jpg -Recurse |
    Where-Object { $_.Length -gt 4MB } |
    Sort-Object Length -Descending |
    Select-Object Name, Length
```

```text
Name                     Length
----                     ------
IMG_20260713_091544.jpg 5222400
IMG_20260712_183455.jpg 4403200
```

Фільтр за розширенням тут зроблено параметром `-Filter`: так швидше, ніж через `Where-Object`.

</details>

**Завдання 3** ⭐. Знайдіть у навчальних «Завантаженнях» інсталятори (`.exe` і `.msi`), старші за 3 місяці, і перевірте з `-WhatIf`, що їх можна видалити. Самі файли не видаляйте, якщо не впевнені.

<details>
<summary>Розв’язок</summary>

```powershell
Get-ChildItem Downloads -File |
    Where-Object { (($_.Extension -eq ".exe") -or ($_.Extension -eq ".msi")) -and ($_.LastWriteTime -lt (Get-Date).AddMonths(-3)) } |
    Remove-Item -WhatIf
```

`-WhatIf` має показати лише `printer_driver.exe`: `player_setup.exe` завантажено менше місяця тому.

Зовнішні дужки навколо пари з `-or` одразу показують задум: «(`.exe` **або** `.msi`) **і** старший за 3 місяці». Без них PowerShell виконує `-and` і `-or` просто зліва направо, і в довшій умові легко помилитися, що з чим поєднано.

</details>

## Джерела

- [Where-Object](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/where-object?view=powershell-5.1)
- [about_Comparison_Operators](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_comparison_operators?view=powershell-5.1)
- [about_Logical_Operators](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_logical_operators?view=powershell-5.1)
- [about_Automatic_Variables — `$_`](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-5.1)
- [about_Numeric_Literals — суфікси KB, MB, GB](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_numeric_literals?view=powershell-5.1)
- [What’s new in PowerShell 7.0 — тернарний оператор і `??`](https://learn.microsoft.com/powershell/scripting/whats-new/what-s-new-in-powershell-70)

---
[← Урок 10](10-konveyer.md) · [Зміст курсу](../../README.md) · [Урок 12. Гарний вивід і підрахунки →](12-vyvid-i-pidrakhunky.md)
