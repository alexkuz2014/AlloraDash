# Allora Dashboard

**[Русский](README.md) · [English](README.ru.md#english) · [Українська](README.uk.md)**

Allora помогает RP-семье собирать людей, разбирать заявки и жалобы и сверять баллы. В [полной русской версии](README.md) пять обычных задач и весь каталог. [Как получить доступ](FAQ.md#как-получить-доступ).

## English

### Everyday work for an RP family

**Get people together. Review applications and complaints. Check points.** Allora is a Discord bot and web dashboard for RP families that play Majestic RP. Your family can organize in Discord and use Allora to see what happened and what still needs a decision.

**[How to get access](FAQ.md#how-to-get-access)** · [Five everyday tasks](#five-everyday-tasks) · [Feature catalog](#feature-catalog) · [FAQ](FAQ.md#english)

![Diagram, not a screenshot: Allora helps families organize gatherings, review applications, handle complaints, and check points.](assets/overview.svg)

### Five everyday tasks

#### Get people together

Instead of pinging people one by one, send a quick Discord call or open sign-ups. **Signing up does not confirm attendance:** check who replied and who showed up separately.

<details>
<summary>One example: an attack or defense alert</summary>

When Telegram intake and Discord permissions are configured and automatic cards and threads are enabled, a supported alert can produce a Discord card with the time and map square from the message. The thread starts from that card. Members can mark themselves, and organizers can see who signed up.

The family can sort the sign-ups into its main roster and backups. A manually configured sign-up offers primary and additional places and a reserve. That does not mean the automatic card creates two separate lists. Allora does not read caps directly from the game or determine results.

</details>

#### Review an application

Instead of looking for answers in DMs, have the applicant use the form and let a reviewer make a decision. **The answers and decision stay together.** Assigning a Discord role is a separate action.

#### Handle a complaint or warning

Instead of piecing together several chats, send the complaint for review or open an Allora warning. **The reason, status and decision are on record.** This does not issue or cancel a Majestic sanction.

#### Check points

Instead of reconstructing balances from messages, open the points area. **Members can check their balance and available award history.** These are community points, not game currency.

#### Remember the next task

Instead of sending another manual ping, configure a reminder or an alert for a chosen role. **The schedule shows when and where the alert is meant to appear.**

### Feature catalog

Open the section you need. Available tools depend on community settings, permissions and connected services.

<details>
<summary>Зібрати людей і нагадати</summary>

- **Швидкий виклик.** Покличте людей у потрібний канал Discord; у повідомленні видно, що час збиратися.
- **Збори й події.** Відкрийте запис і, для ручного набору, налаштуйте місця й резерв; перевіряйте присутність окремо.
- **Прийом із Telegram.** Налаштуйте прийом підтримуваних сповіщень; у Discord може з’явитися картка й гілка від неї.
- **Сповіщення.** Відкрийте свою стрічку вебпанелі, щоб побачити повідомлення про доступні події й рішення.
- **Таймери й нагадування.** Поставте нагадування, щоб не тримати його в голові.
- **Будильники сервера.** Заплануйте сигнал для потрібної ролі Discord.

</details>

<details>
<summary>Прийняти людей і вести склад</summary>

- **Заявки на вступ.** Зберіть відповіді у формі й збережіть рішення за заявкою в одному місці.
- **Кнопки ролей.** Покажіть доступні ролі Discord на панелі, щоб учасники могли вибрати дозволені.
- **Досьє учасників.** Відкрийте профіль і доступну вам історію; переносний профіль — лише за згодою учасника.
- **Кадрові завдання.** Зафіксуйте доручення й нагадування, щоб завдання не загубилося в чаті.
- **Входи й виходи.** Увімкніть картки входу й виходу, щоб бачити зміни на сервері Discord.
- **Дні народження й стаж.** Зберігайте сімейні дати й стаж учасників окремо від розкладу каптів.
- **Реферали.** Перегляньте, хто запросив учасника, і врахуйте винагороду, якщо її передбачено.

</details>

<details>
<summary>Розглянути звернення й записи</summary>

- **Догани й попередження.** Зафіксуйте причину й статус внутрішнього попередження Allora; це не впливає на ігрові покарання.
- **Відпрацювання доган.** Прийміть відпрацювання на перевірку; модератор бачить окрему заявку та результат.
- **Апеляції на догани.** Подайте апеляцію на внутрішню догану й відстежте рішення сім’ї.
- **Скарги учасників.** Передайте скаргу на розгляд замість обговорення в загальному чаті.
- **Тікети.** Відкрийте окреме звернення, щоб обговорення не загубилося в загальній стрічці.
- **Логи сервера.** Перегляньте доступні записи подій Discord у налаштованому журналі.
- **Журнал дій.** Перевірте, хто й яку доступну дію виконав в Allora.
- **AFK і відсутність.** Подайте запит на відсутність; сім’я бачить його стан і період.

</details>

<details>
<summary>Облікувати внесок і винагороди</summary>

- **Активність і статистика.** Перегляньте доступний огляд чату й голосу; це не підтвердження присутності на капті.
- **Бали й винагороди.** Обліковуйте бали спільноти та переглядайте історію нарахувань; це не ігрова валюта.
- **Голосовий бонус на МП.** Враховуйте бонус за голосову активність, якщо це передбачено налаштуваннями події.
- **Щоденна винагорода.** Перевірте, чи доступна винагорода за правилами спільноти.
- **Досягнення.** Звірте досягнутий етап за умовами спільноти.
- **Квести.** Надішліть виконане завдання на розгляд; рішення залишиться пов’язаним із ним.
- **Розіграші.** Налаштуйте розіграш і перегляньте його результат у спільноті.

</details>

<details>
<summary>Вести запаси й домовленості</summary>

- **Магазин та інвентар.** Зробіть внутрішню покупку й перевірте її статус або власний інвентар.
- **Ігри й кейси.** Відкрийте доступний кейс спільноти й перевірте отриманий предмет в інвентарі.
- **Склад і облік.** Ведіть записи про запаси й операції спільноти; це не ігровий склад.
- **Контракти.** Налаштуйте форму й розгляд контракту спільноти; це не ігровий контракт Majestic.

</details>

<details>
<summary>Узгодити й опублікувати</summary>

- **Публікації.** Підготуйте анонс і заплануйте його публікацію замість ручного копіювання.
- **Опитування.** Зберіть відповіді голосуванням і перегляньте підсумок без підрахунку повідомлень.
- **Сценарії.** Налаштуйте повторювану дію за доступною умовою замість ручного повторення.
- **Робочі звіти.** Подайте звіт у налаштованому процесі, щоб його можна було знайти окремо від скарг.
- **Щоденники.** Ведіть записи за встановленим порядком і користуйтеся налаштованими нагадуваннями.

</details>

<details>
<summary>Робочі інструменти в Discord і вебі</summary>

- **Головна й кабінет.** Відкрийте доступні вам розділи та свої майбутні події у вебпанелі.
- **Приватні голосові.** Скористайтеся налаштованим входом у Discord для окремої голосової кімнати.
- **Довідкові команди.** Швидко знайдіть доступну довідкову інформацію просто в Discord.
- **ШІ-помічник.** Знайдіть інформацію або отримайте підказку, якщо ШІ ввімкнено; рішення залишається за людиною.
- **Музика.** Керуйте доступним відтворенням у голосових каналах Discord.

</details>

[How to get access](FAQ.md#how-to-get-access) · [Architecture](ARCHITECTURE.md) · [Updates](UPDATES.md) · [Activity and observations](ACTIVITY.md)

Allora is an independent community tool, not an official Majestic RP service. This repository provides documentation and a diagram, not a live dashboard, public demo or bot download.
