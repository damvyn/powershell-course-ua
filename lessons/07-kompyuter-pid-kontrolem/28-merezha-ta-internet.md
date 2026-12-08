# Урок 28. Мережа та інтернет

⏱ ~30 хв · Рівень: початковий · Потрібно: [урок 21](../06-skrypty/21-umovy.md), [урок 22](../06-skrypty/22-tsykly.md)

## Що ви вмітимете після уроку

- дізнаватися свою IP-адресу та адресу роутера;
- перевіряти, чи відповідає роутер, інтернет і конкретний сайт;
- з’ясовувати, на якому кроці «зламався» інтернет;
- завантажувати файли з інтернету командою.

## Ситуація з життя

Сторінки в браузері перестали відкриватися. Що зламалося: Wi-Fi на ноутбуці, роутер, інтернет у провайдера чи лише один сайт? Від відповіді залежить, що робити: перезавантажити роутер, дзвонити провайдерові чи просто почекати, поки сайт запрацює. Майстер перевіряє це по кроках, від ноутбука до сайту. У цьому уроці ви навчитеся робити так само, а наприкінці напишете скрипт, який пройде всі кроки сам.

## Пояснення (~15 хв)

### 1. Мережеві адаптери: `Get-NetAdapter`

**Адаптер** — це пристрій, через який комп’ютер підключається до мережі: Wi-Fi або мережевий кабель (Ethernet). Перший крок — переконатися, що він підключений:

```powershell
Get-NetAdapter | Select-Object Name, Status, LinkSpeed
```

```text
Name     Status       LinkSpeed
----     ------       ---------
Wi-Fi    Up           866.7 Mbps
Ethernet Disconnected 0 bps
```

- `Status` `Up` — адаптер підключений до мережі, `Disconnected` — ні (кабель не вставлений або Wi-Fi не під’єднаний до жодної мережі);
- `LinkSpeed` — швидкість зв’язку з роутером. Це не швидкість інтернету: вона показує лише, як швидко ноутбук «розмовляє» з роутером.

У цьому прикладі ноутбук під’єднаний через Wi-Fi, а кабель не вставлений, і це нормально. Якщо ж `Disconnected` у всіх адаптерів, далі перевіряти немає сенсу: під’єднайтеся до Wi-Fi.

### 2. Своя адреса й адреса роутера: `Get-NetIPConfiguration`

```powershell
Get-NetIPConfiguration
```

```text
InterfaceAlias       : Wi-Fi
InterfaceIndex       : 12
InterfaceDescription : Intel(R) Wi-Fi 6 AX201 160MHz
NetProfile.Name      : MyHome_5G
IPv4Address          : 192.168.0.105
IPv4DefaultGateway   : 192.168.0.1
DNSServer            : 192.168.0.1
```

Команда показує лише підключені адаптери. Найважливіші рядки:

- `NetProfile.Name` — назва мережі Wi-Fi, до якої ви під’єднані;
- `IPv4Address` — адреса вашого комп’ютера в домашній мережі;
- `IPv4DefaultGateway` — адреса **роутера**. Через нього проходить увесь ваш інтернет.

Запам’ятайте адресу роутера: вона знадобиться на наступному кроці. Найчастіше це `192.168.0.1` або `192.168.1.1`. Щоб узяти її в змінну:

```powershell
$gateway = (Get-NetIPConfiguration).IPv4DefaultGateway.NextHop | Select-Object -First 1
$gateway
```

```text
192.168.0.1
```

`Select-Object -First 1` тут на випадок, коли підключень кілька (наприклад, Wi-Fi і VPN): тоді роутерів теж буде кілька, а нам потрібна одна адреса.

### 3. Хто відповідає: `Test-Connection`

`Test-Connection` надсилає на адресу короткі сигнали («пінгує») і чекає відповіді. Перевіримо по черзі три кроки.

**Крок 1. Роутер.**

```powershell
Test-Connection $gateway -Count 2
```

```text
Source        Destination     IPV4Address      IPV6Address     Bytes    Time(ms)
------        -----------     -----------      -----------     -----    --------
MY-LAPTOP     192.168.0.1     192.168.0.1                      32       2
MY-LAPTOP     192.168.0.1     192.168.0.1                      32       3
```

Два рядки — дві відповіді. `Time(ms)` — за скільки мілісекунд прийшла відповідь. Від роутера вона має приходити за кілька мілісекунд.

**Крок 2. Інтернет за адресою.** `8.8.8.8` — загальнодоступний сервер Google, який завжди відповідає на такі сигнали:

```powershell
Test-Connection 8.8.8.8 -Count 2
```

**Крок 3. Інтернет за назвою сайту.** Щоб відкрити `google.com`, комп’ютер спершу має дізнатися адресу сайту за його назвою. Якщо крок 2 пройшов, а цей ні, проблема саме в пошуку адрес:

```powershell
Test-Connection google.com -Count 2
```

Як читати результат:

| Роутер | `8.8.8.8` | `google.com` | Де проблема | Що робити |
|---|---|---|---|---|
| ❌ | — | — | Wi-Fi або роутер | Перепідключіться до Wi-Fi, перезавантажте роутер |
| ✅ | ❌ | — | Провайдер | Перезавантажте роутер; якщо не допомогло — дзвоніть провайдерові |
| ✅ | ✅ | ❌ | Пошук адрес сайтів (DNS) | Перезавантажте роутер і комп’ютер |
| ✅ | ✅ | ✅ | Інтернет працює | Проблема в конкретному сайті або браузері |

Для скрипту табличка з відповідями не потрібна: досить «так» чи «ні». Це дає параметр `-Quiet`:

```powershell
Test-Connection 8.8.8.8 -Count 2 -Quiet
```

```text
True
```

`True`, якщо прийшла хоч одна відповідь, і `False`, якщо жодної. Такий результат одразу годиться для `if` ([урок 21](../06-skrypty/21-umovy.md#3-перевіряємо-чи-щось-знайшлося)).

> [!NOTE]
> **PowerShell 7:** `Test-Connection` показує таблицю з іншими стовпцями (`Ping`, `Address`, `Latency`, `Status`), але `-Count` і `-Quiet` працюють так само.

### 4. Чи працює конкретний сайт: `Test-NetConnection`

Багато сайтів не відповідають на «пінг» з міркувань безпеки, хоча в браузері відкриваються. Надійніше перевірити так, як це робить браузер: підключитися до сайту на **порт** 443. Порт — це «номер дверей» на сервері, і 443 — двері для сайтів з адресою `https://`.

```powershell
Test-NetConnection microsoft.com -Port 443
```

```text
ComputerName     : microsoft.com
RemoteAddress    : 20.70.246.20
RemotePort       : 443
InterfaceAlias   : Wi-Fi
SourceAddress    : 192.168.0.105
TcpTestSucceeded : True
```

`TcpTestSucceeded : True` — сайт приймає з’єднання. Для скрипту знову зручніше просте «так чи ні»:

```powershell
Test-NetConnection microsoft.com -Port 443 -InformationLevel Quiet
```

```text
True
```

Якщо сайт не відповідає, команда чекає близько 20 секунд, перш ніж повернути `False`, і показує жовті попередження. Це нормально.

### 5. Завантажуємо файл: `Invoke-WebRequest -OutFile`

В [уроці 18](../05-robota-z-danymy/18-json-i-dani-z-internetu.md#2-отримуємо-дані-invoke-restmethod) ви отримували з інтернету дані. Звичайний файл завантажує `Invoke-WebRequest` з параметром `-OutFile`: він вказує, куди зберегти файл. Завантажимо текст ліцензії цього курсу:

```powershell
$url = "https://raw.githubusercontent.com/damvyn/powershell-course-ua/main/LICENSE"
Invoke-WebRequest $url -OutFile "$HOME\PS-Kurs\licenziya.txt" -UseBasicParsing
Get-Content "$HOME\PS-Kurs\licenziya.txt" -TotalCount 2
```

```text

Attribution-ShareAlike 4.0 International
```

`-UseBasicParsing` потрібен у Windows PowerShell 5.1, щоб не з’являлося попередження про ризик виконання скриптів ([урок 18](../05-robota-z-danymy/18-json-i-dani-z-internetu.md#-invoke-webrequest-попереджає-про-ризик-виконання-скриптів)). Якщо все вдалося, `Invoke-WebRequest` нічого не виводить, тому ми одразу показали два перші рядки завантаженого файлу. Перший рядок ліцензії порожній, а назва ліцензії в другому.

> [!WARNING]
> Завантажуйте файли лише з адрес, яким довіряєте. Програми (`.exe`) і скрипти (`.ps1`) з невідомих сайтів можуть зашкодити комп’ютеру.

## Типові помилки

### ❌ «Пінгуємо» сайт, який не відповідає на пінг

```powershell
Test-Connection microsoft.com -Count 2
```

```text
Test-Connection : Testing connection to computer 'microsoft.com' failed: Error due to lack of resources
```

**Що сталося:** здається, що сайт не працює, хоча в браузері він відкривається.

**Чому:** багато серверів не відповідають на «пінг» з міркувань безпеки або відповідають не завжди. У вас `microsoft.com` цілком може відповісти, але покладатися на це не варто. Дивний текст «lack of resources» («нестача ресурсів») Windows PowerShell 5.1 показує, коли просто не дочекався відповіді.

### ✅ Правильно

Сайти перевіряйте підключенням на порт 443:

```powershell
Test-NetConnection microsoft.com -Port 443
```

---

### ❌ Одруківка в назві сайту

```powershell
Test-Connection gooogle-typo.invalid -Count 2
```

```text
Test-Connection : Testing connection to computer 'gooogle-typo.invalid' failed: No such host is known
```

У PowerShell 7 текст інший: `Cannot resolve the target name.`

**Чому:** «No such host is known» — «такий сайт невідомий». Ми навмисно взяли назву, якої точно немає. Зі «справжніми» одруківками буває по-різному: деякі з них, наприклад `gogle.com`, власники відомих сайтів купують, щоб перенаправляти до себе, і тоді помилки не буде. Комп’ютер не знайшов адресу для цієї назви: у ній помилка або не працює пошук адрес (DNS).

### ✅ Правильно

Перевірте написання. Якщо назва правильна, перевірте за таблицею з розділу 3, чи відповідає `8.8.8.8`.

---

### ❌ Папки для завантаження немає

```powershell
Invoke-WebRequest $url -OutFile "$HOME\PS-Kurs\Документи\licenziya.txt" -UseBasicParsing
```

```text
Invoke-WebRequest : Could not find a part of the path 'C:\Users\Andrii\PS-Kurs\Документи\licenziya.txt'.
```

**Чому:** `-OutFile` сам папок не створює, а папки `Документи` у `PS-Kurs` немає.

### ✅ Правильно

Спершу створіть папку, як у [уроці 22](../06-skrypty/22-tsykly.md#-папки-немає-а-move-item-переміщує):

```powershell
New-Item -ItemType Directory -Path "$HOME\PS-Kurs\Документи" -Force | Out-Null
Invoke-WebRequest $url -OutFile "$HOME\PS-Kurs\Документи\licenziya.txt" -UseBasicParsing
```

## Підсумок

| Що | Як |
|---|---|
| Чи підключено Wi-Fi або кабель | `Get-NetAdapter \| Select-Object Name, Status, LinkSpeed` |
| Своя адреса і адреса роутера | `Get-NetIPConfiguration` |
| Адреса роутера в змінну | `(Get-NetIPConfiguration).IPv4DefaultGateway.NextHop` |
| Чи відповідає адреса | `Test-Connection 8.8.8.8 -Count 2` |
| Так чи ні для скрипту | `Test-Connection ... -Quiet` |
| Чи працює сайт | `Test-NetConnection сайт -Port 443` |
| Завантажити файл | `Invoke-WebRequest адреса -OutFile шлях -UseBasicParsing` |

## Перевір себе (~5 хв)

1. Що означає `LinkSpeed` у `Get-NetAdapter`? Чи це швидкість інтернету?
2. Де в результаті `Get-NetIPConfiguration` адреса роутера?
3. Роутер і `8.8.8.8` відповідають, а `google.com` ні. Де проблема?
4. Чому `Test-Connection` для сайту може повідомити про помилку, хоча сайт працює? Як перевірити правильно?
5. Що повертає `Test-Connection` з параметром `-Quiet`?

<details>
<summary>Відповіді</summary>

1. Швидкість зв’язку комп’ютера з роутером. Швидкість інтернету може бути значно меншою.
2. У рядку `IPv4DefaultGateway`.
3. У пошуку адрес сайтів за назвою (DNS).
4. Багато серверів не відповідають на «пінг». Перевіряти треба підключенням до порту 443: `Test-NetConnection microsoft.com -Port 443`.
5. `True`, якщо прийшла хоч одна відповідь, інакше `False`.

</details>

## Практика (~10 хв)

**Завдання 1** (легке). Виведіть лише назву мережі Wi-Fi, свою IP-адресу та адресу роутера.

<details>
<summary>Розв’язок</summary>

```powershell
Get-NetIPConfiguration | Select-Object @{ Name = "Network";  Expression = { $_.NetProfile.Name } },
                                       @{ Name = "IPAddress"; Expression = { $_.IPv4Address.IPAddress } },
                                       @{ Name = "Router";   Expression = { $_.IPv4DefaultGateway.NextHop } }
```

```text
Network   IPAddress     Router
-------   ---------     ------
MyHome_5G 192.168.0.105 192.168.0.1
```

`IPv4Address` і `IPv4DefaultGateway` — це об’єкти зі своїми властивостями, тому саму адресу беремо з `.IPAddress` і `.NextHop`.

</details>

**Завдання 2.** Напишіть скрипт `net-check.ps1`, який проходить три кроки з розділу 3 і пише, де проблема, за таблицею з того самого розділу.

<details>
<summary>Розв’язок</summary>

```powershell
# Діагностика інтернету
$gateway = (Get-NetIPConfiguration).IPv4DefaultGateway.NextHop | Select-Object -First 1

if ($gateway -eq $null) {
    Write-Host "Немає підключення до мережі. Під’єднайтеся до Wi-Fi або вставте кабель." -ForegroundColor Red
} elseif (-not (Test-Connection $gateway -Count 2 -Quiet)) {
    Write-Host "Роутер ($gateway) не відповідає. Перезавантажте роутер." -ForegroundColor Red
} elseif (-not (Test-Connection 8.8.8.8 -Count 2 -Quiet)) {
    Write-Host "Роутер працює, а інтернету немає. Перезавантажте роутер або дзвоніть провайдерові." -ForegroundColor Yellow
} elseif (-not (Test-Connection google.com -Count 2 -Quiet)) {
    Write-Host "Інтернет є, але не працює пошук адрес сайтів (DNS). Перезавантажте роутер і комп’ютер." -ForegroundColor Yellow
} else {
    Write-Host "Інтернет працює." -ForegroundColor Green
}
```

Порядок перевірок важливий, як в [уроці 21](../06-skrypty/21-umovy.md#-неправильний-порядок-перевірок): кожна наступна має сенс, лише якщо попередня пройшла.

</details>

**Завдання 3** ⭐. Напишіть скрипт `sites-check.ps1`, який перевіряє список сайтів (`google.com`, `bank.gov.ua`, `learn.microsoft.com`, `github.com`) підключенням на порт 443 і виводить таблицю: сайт і чи він працює.

<details>
<summary>Розв’язок</summary>

```powershell
# Перевірка сайтів
$sites = @("google.com", "bank.gov.ua", "learn.microsoft.com", "github.com")

foreach ($site in $sites) {
    [PSCustomObject]@{
        Site  = $site
        Works = Test-NetConnection $site -Port 443 -InformationLevel Quiet
    }
}
```

```text
Site                Works
----                -----
google.com           True
bank.gov.ua          True
learn.microsoft.com  True
github.com           True
```

Кожен `[PSCustomObject]` у циклі стає рядком спільної таблиці ([урок 16](../04-zminni-ta-typy-danykh/16-spysky-ta-tablytsi.md#4-власний-обєкт-pscustomobject)).

</details>

## Джерела

- [Get-NetAdapter](https://learn.microsoft.com/powershell/module/netadapter/get-netadapter)
- [Get-NetIPConfiguration](https://learn.microsoft.com/powershell/module/nettcpip/get-netipconfiguration)
- [Test-Connection](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/test-connection?view=powershell-5.1)
- [Test-NetConnection](https://learn.microsoft.com/powershell/module/nettcpip/test-netconnection)
- [Invoke-WebRequest](https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/invoke-webrequest?view=powershell-5.1)

---
[← Урок 27](27-informatsiya-pro-kompyuter.md) · [Зміст курсу](../../README.md) · [Урок 29. Запуск за розкладом →](29-zapusk-za-rozkladom.md)
