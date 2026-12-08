# PowerShell для звичайних користувачів

Безкоштовний курс українською мовою для тих, хто ніколи не працював з командним рядком. Ви навчитеся керувати файлами, отримувати інформацію про комп’ютер і автоматизувати рутинні справи за допомогою PowerShell.

- **Для кого:** звичайні користувачі Windows 10 і 11, без досвіду програмування чи адміністрування.
- **Версія:** Windows PowerShell 5.1, що вже встановлений у Windows. Відмінності PowerShell 7 позначено окремими блоками.
- **Формат:** 31 урок по ~30 хвилин (пояснення + питання + практика), після кожного з модулів 1–7 підсумковий тест, наприкінці фінальний проєкт.
- **Перевірка:** матеріал звірено з офіційною документацією [Microsoft Learn](https://learn.microsoft.com/powershell/); посилання наведено в кінці кожного уроку.

## Як навчатися

1. Проходьте уроки по черзі: кожен спирається на попередні.
2. Тримайте поруч відкрите вікно PowerShell і повторюйте кожен приклад самі. Читання без практики майже нічого не дає.
3. Спершу відповідайте на питання й розв’язуйте завдання самостійно, а вже потім розгортайте блок із відповіддю.
4. Не бійтеся червоного тексту. Помилка — це підказка, а розділ «Типові помилки» в кожному уроці пояснює, як її читати.
5. Після [уроку 4](lessons/01-znayomstvo/04-parametry-ta-psevdonimy.md#підготовка) створіть [навчальні файли](lessons/navchalni-faily.md): на них показано приклади й завдання всіх наступних уроків, тож ваші результати збігатимуться з тими, що в уроках.

> [!IMPORTANT]
> Усі вправи виконуйте в навчальній папці `PS-Kurs` у своїй домашній папці (`C:\Users\<ваше ім’я>\PS-Kurs`), а файли, які видаляєте, перейменовуєте чи переміщуєте, беріть лише з [навчальних](lessons/navchalni-faily.md). Ніколи не запускайте команди, яких не розумієте, від імені адміністратора.

## Зміст

### Модуль 1. Знайомство
- [Огляд модуля і підсумковий тест](lessons/01-znayomstvo/README.md)
- [Урок 1. Що таке PowerShell і навіщо він мені](lessons/01-znayomstvo/01-shcho-take-powershell.md)
- [Урок 2. Перші команди](lessons/01-znayomstvo/02-pershi-komandy.md)
- [Урок 3. Як знайти потрібну команду](lessons/01-znayomstvo/03-poshuk-komand.md)
- [Урок 4. Параметри та псевдоніми](lessons/01-znayomstvo/04-parametry-ta-psevdonimy.md)

### Модуль 2. Файли та папки
- [Огляд модуля і підсумковий тест](lessons/02-faily-ta-papky/README.md)
- [Урок 5. Переходимо папками](lessons/02-faily-ta-papky/05-perekhodymo-papkamy.md)
- [Урок 6. Створюємо, копіюємо, видаляємо](lessons/02-faily-ta-papky/06-stvoryuyemo-kopiyuyemo-vydalyayemo.md)
- [Урок 7. Текстові файли](lessons/02-faily-ta-papky/07-tekstovi-faily.md)
- [Урок 8. Диски PowerShell](lessons/02-faily-ta-papky/08-dysky-powershell.md)

### Модуль 3. Об’єкти та конвеєр
- [Огляд модуля і підсумковий тест](lessons/03-obyekty-ta-konveyer/README.md)
- [Урок 9. Усе є об’єктом](lessons/03-obyekty-ta-konveyer/09-use-ye-obyektom.md)
- [Урок 10. Конвеєр «|»](lessons/03-obyekty-ta-konveyer/10-konveyer.md)
- [Урок 11. Фільтруємо дані](lessons/03-obyekty-ta-konveyer/11-filtruyemo-dani.md)
- [Урок 12. Гарний вивід і підрахунки](lessons/03-obyekty-ta-konveyer/12-vyvid-i-pidrakhunky.md)

### Модуль 4. Змінні та типи даних
- [Огляд модуля і підсумковий тест](lessons/04-zminni-ta-typy-danykh/README.md)
- [Урок 13. Змінні](lessons/04-zminni-ta-typy-danykh/13-zminni.md)
- [Урок 14. Числа, дати, так/ні](lessons/04-zminni-ta-typy-danykh/14-chysla-daty-tak-ni.md)
- [Урок 15. Рядки](lessons/04-zminni-ta-typy-danykh/15-ryadky.md)
- [Урок 16. Списки та таблиці](lessons/04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md)

### Модуль 5. Робота з даними
- [Огляд модуля і підсумковий тест](lessons/05-robota-z-danymy/README.md)
- [Урок 17. CSV та Excel](lessons/05-robota-z-danymy/17-csv-ta-excel.md)
- [Урок 18. JSON і дані з інтернету](lessons/05-robota-z-danymy/18-json-i-dani-z-internetu.md)
- [Урок 19. XML коротко](lessons/05-robota-z-danymy/19-xml-korotko.md)

### Модуль 6. Скрипти
- [Огляд модуля і підсумковий тест](lessons/06-skrypty/README.md)
- [Урок 20. Перший скрипт](lessons/06-skrypty/20-pershyi-skrypt.md)
- [Урок 21. Умови](lessons/06-skrypty/21-umovy.md)
- [Урок 22. Цикли](lessons/06-skrypty/22-tsykly.md)
- [Урок 23. Власні функції](lessons/06-skrypty/23-vlasni-funktsii.md)
- [Урок 24. Коли щось пішло не так](lessons/06-skrypty/24-koly-shchos-pishlo-ne-tak.md)
- [Урок 25. Модулі та профіль](lessons/06-skrypty/25-moduli-ta-profil.md)

### Модуль 7. Комп’ютер під контролем
- [Огляд модуля і підсумковий тест](lessons/07-kompyuter-pid-kontrolem/README.md)
- [Урок 26. Програми та служби](lessons/07-kompyuter-pid-kontrolem/26-prohramy-ta-sluzhby.md)
- [Урок 27. Інформація про комп’ютер (CIM)](lessons/07-kompyuter-pid-kontrolem/27-informatsiya-pro-kompyuter.md)
- [Урок 28. Мережа та інтернет](lessons/07-kompyuter-pid-kontrolem/28-merezha-ta-internet.md)
- [Урок 29. Запуск за розкладом](lessons/07-kompyuter-pid-kontrolem/29-zapusk-za-rozkladom.md)

### Модуль 8. Віддалене керування (огляд)
- [Огляд модуля](lessons/08-viddalene-keruvannya/README.md)
- [Урок 30. Як PowerShell керує іншими комп’ютерами](lessons/08-viddalene-keruvannya/30-yak-powershell-keruye-inshymy-kompyuteramy.md)

### Модуль 9. Фінальний проєкт
- [Огляд модуля і що далі](lessons/09-finalnyi-proekt/README.md)
- [Урок 31. Наводимо лад у «Завантаженнях»](lessons/09-finalnyi-proekt/31-navodymo-lad-u-zavantazhennyakh.md)

## Позначки в уроках

> [!TIP]
> Порада, яка зекономить час.

> [!WARNING]
> Дія, яка може щось зіпсувати або видалити.

> [!NOTE]
> **PowerShell 7:** що в новій версії працює інакше.

## Автор і ліцензія

Автор: **Andrii Vyporkhaniuk**.

Матеріали курсу поширюються за ліцензією [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE). Ви можете вільно копіювати й змінювати курс за умови, що вкажете автора і поширюватимете змінену версію на тих самих умовах.
