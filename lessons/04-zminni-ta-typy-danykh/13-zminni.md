# Урок 13. Змінні

⏱ ~30 хв · Рівень: початковий · Потрібно: [модуль 3](../03-obyekty-ta-konveyer/README.md)

## Що ви вмітимете після уроку

- зберігати шлях, дату чи результат команди у змінній і використовувати його багато разів;
- розуміти, що змінна зберігає об’єкти, а не просто текст;
- розуміти, скільки «живе» змінна;
- користуватися готовими змінними PowerShell: `$HOME`, `$PWD`, `$null`.

## Ситуація з життя

Раз на тиждень ви наводите лад у «Завантаженнях»: дивитеся великі файли, старі файли, рахуєте, скільки місця вони займають. Щоразу доводиться набирати той самий шлях `$HOME\Downloads`, ту саму дату «пів року тому» і той самий фільтр. Якщо десь помилитися в одній літері, результат буде не той. Краще один раз запам’ятати ці значення під короткими назвами і далі користуватися ними.

## Пояснення (~15 хв)

### 1. Що таке змінна

**Змінна** — це назва, під якою PowerShell запам’ятовує значення. Як підписана коробка: кладете в неї щось один раз, а потім звертаєтеся до вмісту за підписом.

Назва змінної завжди починається зі знака `$`. Значення кладуть знаком `=`:

```powershell
$downloads = "$HOME\Downloads"
```

Тепер `$downloads` означає шлях до «Завантажень». Щоб подивитися значення, просто введіть назву змінної:

```powershell
$downloads
```

```text
C:\Users\Andrii\Downloads
```

Використовуємо в команді замість довгого шляху:

```powershell
Get-ChildItem $downloads -File
```

> [!TIP]
> Назви змінних пишіть **англійськими словами**, без пробілів: `$downloads`, `$cutoff`, `$bigFiles`. Їх легко читати, і так роблять у більшості прикладів в інтернеті й у документації. Якщо назва з кількох слів, пишіть їх разом, кожне наступне з великої літери: `$bigFiles`, `$dueDate`. PowerShell дозволяє і кириличні назви, але тоді доведеться весь час перемикати розкладку, а у скриптах, якими ви поділитеся, такі назви можуть відобразитися неправильно. Великі й малі літери PowerShell не розрізняє: `$Downloads` і `$downloads` — та сама змінна.

### 2. Збережемо всі значення для прибирання

Пам’ятаєте умову з [уроку 11](../03-obyekty-ta-konveyer/11-filtruyemo-dani.md#3-кілька-умов--and--or--not): файли, більші за 100 МБ, які не змінювали понад пів року? Збережемо обидві межі:

```powershell
$minSize = 100MB
$cutoff = (Get-Date).AddMonths(-6)
```

Подивіться, що лежить у `$cutoff`:

```powershell
$cutoff
```

```text
25 травня 2026 р. 21:30:12
```

Тепер довга команда з [уроку 11](../03-obyekty-ta-konveyer/11-filtruyemo-dani.md#3-кілька-умов--and--or--not) читається майже як речення:

```powershell
Get-ChildItem $downloads -File | Where-Object { ($_.Length -gt $minSize) -and ($_.LastWriteTime -lt $cutoff) }
```

Хочете іншу межу, наприклад 500 МБ? Змініть лише змінну, команду переписувати не треба:

```powershell
$minSize = 500MB
```

Нове значення просто замінює старе.

### 3. Змінна зберігає результат команди

У змінну можна покласти не лише число чи текст, а й **результат цілої команди**:

```powershell
$bigFiles = Get-ChildItem $downloads -File | Where-Object { ($_.Length -gt $minSize) -and ($_.LastWriteTime -lt $cutoff) }
```

На екрані нічого не з’явиться: результат пішов у змінну, а не на екран. Тепер з ним можна працювати далі, не шукаючи файли повторно:

```powershell
$bigFiles                                              # показати знайдені файли
$bigFiles.Count                                        # скільки їх
($bigFiles | Measure-Object Length -Sum).Sum / 1GB     # скільки ГБ займають
$bigFiles | Sort-Object Length -Descending | Select-Object -First 3
```

> [!IMPORTANT]
> У змінній зберігаються **об’єкти** ([урок 9](../03-obyekty-ta-konveyer/09-use-ye-obyektom.md#1-що-таке-обєкт)), а не текст з екрана. Тому в `$bigFiles` у кожного файлу є всі властивості: `Name`, `Length`, `LastWriteTime` тощо. Їх можна сортувати, фільтрувати й рахувати, як у модулі 3.

> [!NOTE]
> Змінна — це **знімок** на момент виконання команди. Якщо після цього ви видалите чи завантажите файли, `$bigFiles` про це не дізнається. Щоб оновити, виконайте команду з присвоєнням ще раз.

### 4. Готові змінні PowerShell

Деякі змінні PowerShell створює сам. Деякі ви вже знаєте:

| Змінна | Що в ній |
|---|---|
| `$HOME` | Ваша домашня папка ([урок 4](../01-znayomstvo/04-parametry-ta-psevdonimy.md#4-перемикачі-параметри-без-значення)) |
| `$PWD` | Поточна папка, у якій ви зараз (те саме, що `Get-Location`) |
| `$PSVersionTable` | Відомості про версію PowerShell ([урок 1](../01-znayomstvo/01-shcho-take-powershell.md#7-яка-версія-у-мене)) |
| `$_` | Поточний об’єкт у конвеєрі ([урок 11](../03-obyekty-ta-konveyer/11-filtruyemo-dani.md#1-where-object-і-_)) |
| `$true`, `$false` | «Так» і «ні» ([урок 14](14-chysla-daty-tak-ni.md#4-так-чи-ні-true-і-false)) |
| `$null` | «Нічого», порожнє значення |

> [!WARNING]
> Не давайте своїм змінним назв готових змінних, наприклад `$HOME` чи `$PWD`. Деякі з них PowerShell не дозволить змінити, а інші зміняться, і команди, що на них покладаються, почнуть працювати неправильно.

### 5. Скільки живе змінна

Усі змінні, які ви створили, **зникають після закриття вікна** PowerShell. Як зберегти їх надовго, ви дізнаєтеся в модулі 6 (скрипти та профіль).

## Типові помилки

### ❌ Забули `$`

```powershell
downloads = "$HOME\Downloads"
```

```text
downloads : The term 'downloads' is not recognized as the name of a cmdlet, function, script file, or
operable program.
```

**Чому:** без `$` PowerShell вважає `downloads` назвою команди і шукає таку команду.

### ✅ Правильно

```powershell
$downloads = "$HOME\Downloads"
```

---

### ❌ Помилка в назві змінної

```powershell
$minSize = 100MB
Get-ChildItem $downloads -File | Where-Object { $_.Length -gt $minSise }
```

**Що сталося:** команда вивела **всі** файли, а не лише великі. Жодної помилки.

**Чому:** змінної `$minSise` (з «s» замість «z») не існує. PowerShell мовчки підставив замість неї `$null` («нічого»), а будь-який розмір файлу більший за «нічого».

### ✅ Правильно

Перевірте назву змінної, ввівши її окремо: якщо на екрані порожньо, змінна не існує або порожня.

```powershell
$minSise        # порожньо: такої змінної немає
$minSize        # 104857600
```

> [!TIP]
> Набирайте назви змінних з **Tab**: введіть `$min` і натисніть **Tab**, PowerShell допише назву сам. Так помилитися значно важче.

---

### ❌ Змінна зникла

Учора ви створили `$downloads`, сьогодні відкрили PowerShell і пишете `Get-ChildItem $downloads`, а бачите вміст **поточної** папки, а не «Завантажень».

**Чому:** змінні живуть лише до закриття вікна. `$downloads` тепер не існує, тобто дорівнює `$null`, і `Get-ChildItem` без шляху показує поточну папку.

### ✅ Правильно

У новому вікні створіть змінні знову. Щоб не набирати їх щоразу, збережіть рядки з присвоєннями в текстовий файл і копіюйте звідти. Пізніше ви навчитеся робити з таких рядків скрипт (модуль 6).

## Підсумок

| Що | Як |
|---|---|
| Створити або змінити змінну | `$name = значення` |
| Подивитися значення | `$name` |
| Зберегти результат команди | `$name = команда` |
| Властивість об’єкта зі змінної | `$name.Count`, `$name.Length` |
| Скільки живе змінна | до закриття вікна PowerShell |
| «Нічого» | `$null` |

## Перевір себе (~5 хв)

1. Що зберігається в змінній після `$f = Get-ChildItem $HOME\Downloads -File`: текст з екрана чи об’єкти?
2. Чому після `$bigFiles = ...` на екрані нічого не з’являється?
3. Ви видалили половину файлів, але `$bigFiles.Count` показує стару кількість. Чому?
4. Що підставить PowerShell, якщо назву змінної написано з помилкою?
5. Що станеться з вашими змінними після закриття вікна PowerShell?

<details>
<summary>Відповіді</summary>

1. Об’єкти-файли з усіма властивостями.
2. Результат команди потрапив у змінну, а не на екран.
3. Змінна — знімок на момент виконання команди. Треба виконати присвоєння ще раз.
4. `$null` («нічого»), без жодної помилки.
5. Вони зникнуть. У новому вікні їх треба створити знову.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Створіть змінну `$docs` зі шляхом до папки «Документи» і виведіть за її допомогою лише файли `.docx` у цій папці.

<details>
<summary>Розв’язок</summary>

```powershell
$docs = "$HOME\Documents"
Get-ChildItem $docs -Filter *.docx
```

Якщо «Документи» в OneDrive: `$docs = [Environment]::GetFolderPath('MyDocuments')` ([урок 5](../02-faily-ta-papky/05-perekhodymo-papkamy.md#-робочий-стіл-або-документи-не-там)).

</details>

**Завдання 2.** Збережіть у змінну `$newFiles` усі файли з «Завантажень», завантажені за останні 7 днів. Потім окремими командами виведіть їх кількість і назву найбільшого з них.

<details>
<summary>Розв’язок</summary>

```powershell
$downloads = "$HOME\Downloads"
$newFiles = Get-ChildItem $downloads -File | Where-Object { $_.LastWriteTime -gt (Get-Date).AddDays(-7) }
$newFiles.Count
($newFiles | Sort-Object Length -Descending | Select-Object -First 1).Name
```

</details>

**Завдання 3** ⭐. Порахуйте, скільки місця в гігабайтах звільниться, якщо видалити з «Завантажень» усі файли, старші за рік. Межу «рік тому» збережіть у змінну `$cutoff`, знайдені файли — у `$oldFiles`. Перевірте видалення з `-WhatIf`, але не видаляйте.

<details>
<summary>Розв’язок</summary>

```powershell
$downloads = "$HOME\Downloads"
$cutoff = (Get-Date).AddYears(-1)
$oldFiles = Get-ChildItem $downloads -File | Where-Object { $_.LastWriteTime -lt $cutoff }
$oldFiles.Count
($oldFiles | Measure-Object Length -Sum).Sum / 1GB
$oldFiles | Remove-Item -WhatIf
```

Змінну з файлами можна передати конвеєром будь-якій команді, як результат звичайної команди.

</details>

## Джерела

- [about_Variables](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_variables?view=powershell-5.1)
- [about_Automatic_Variables](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-5.1)
- [about_Null](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_null?view=powershell-5.1)

---
[← Модуль 3](../03-obyekty-ta-konveyer/README.md) · [Зміст курсу](../../README.md) · [Урок 14. Числа, дати, так/ні →](14-chysla-daty-tak-ni.md)
