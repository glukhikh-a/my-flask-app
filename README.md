# Лабораторная работа 2. Веб-приложение с уязвимостями

Учебный проект для лабораторной. Сделала маленькое Flask-приложение «VulnApp» —
регистрация, вход и комментарии в профиле. В нём специально оставлены две
уязвимости (SQL-инъекция и XSS), я показываю, как они ломают сайт, а потом
исправляю и проверяю, что атаки больше не проходят.

> **Дисклеймер.** Это учебный проект по информационной безопасности
> (классификация [OWASP Top 10](https://owasp.org/Top10/)). Приложение
> специально уязвимо, запускала и проверяла всё только у себя локально, на
> `127.0.0.1`. Скрипт `exploit.py` обращается только к этому адресу и не
> предназначен для атак на чужие сайты.

## Файлы

- `app.py` — приложение (уязвимая версия)
- `patch.diff` — патч
- `exploit.py` — скрипт, который пробует обе атаки и пишет, получилось или нет

## Как запустить

```bash
pip install flask requests
python3 app.py
```

Открываю http://127.0.0.1:5000. Тестовый пользователь уже создан:
`admin / Sup3rSecretAdminPass!`.

Эксплойт запускаю вторым терминалом, пока сайт работает:

```bash
python3 exploit.py          # обе атаки
python3 exploit.py sqli     # только SQL-инъекция
python3 exploit.py xss      # только XSS
```

Патч:

```bash
patch -p1 < patch.diff
pip install werkzeug
```

---

# Часть 1. Как ломается уязвимая версия

## SQL-инъекция при входе

Запрос к базе в `login()` собирается прямо из кусков строки:

```python
query = f"SELECT * FROM users WHERE username='{username}' AND password='{password}'"
```

Всё, что человек впишет в поле логина, летит прямо в SQL-запрос. Если
написать `admin' --`, получится:

```sql
SELECT * FROM users WHERE username='admin' --' AND password='что угодно'
```

Два дефиса — это комментарий в SQL, всё после них база просто не видит. Из
запроса пропадает проверка пароля, остаётся только «найди admin». Сайт его
находит и пускает внутрь, хотя пароль я не знаю.

Проверила руками: обычный неверный пароль не пускает —

<img width="900" height="650" alt="02_login_wrong_password" src="https://github.com/user-attachments/assets/78e73d3f-5268-4a99-b9bd-053db5110d1b" />


— а стоит в логине написать `admin' --`, пароль можно ставить любой:

<img width="900" height="650" alt="03_sqli_payload_typed" src="https://github.com/user-attachments/assets/f88b272c-b71b-4dba-9c1f-fbf906b1bdbd" />


И сайт меня впускает под admin:

<img width="900" height="650" alt="04_sqli_logged_in_as_admin" src="https://github.com/user-attachments/assets/d3d659e9-a125-4e11-b9e4-c3ce5d83c462" />


*Наверху написано «Вы вошли как admin», хотя настоящий пароль я ни разу не
вводила.*

## XSS в комментариях

В шаблоне профиля текст комментария выводится без защиты:

```jinja2
{{ c.text|safe }}
```

Flask обычно сам экранирует спецсимволы, чтобы `<script>` не выполнялся как
код. Фильтр `|safe` эту защиту специально отключает.

Зашла обычным пользователем `hacker1` и написала в комментарии:

```html
<script>alert('XSS: ' + document.cookie)</script>
```

<img width="900" height="650" alt="06_xss_payload_typed" src="https://github.com/user-attachments/assets/89086be2-cad8-453f-bdbd-99128b247c65" />


После отправки видимого текста нет — вместо него сработал `alert()`, браузер
выполнил код как настоящий JavaScript, а не показал его как текст:

<img width="900" height="650" alt="08_xss_comment_saved" src="https://github.com/user-attachments/assets/e35b2dd0-b065-44ce-a0ea-17ebaf82d2e8" />


Самое неприятное — этот код срабатывает у любого, кто просто откроет эту
страницу, даже без логина. Открыла тот же профиль из отдельной вкладки как
посторонний человек — и окно выскочило снова:

<img width="900" height="650" alt="09_xss_fires_for_visitor" src="https://github.com/user-attachments/assets/44616f8b-4da0-47de-a403-30867c9cad5e" />


## Что показывает exploit.py

```
=== SQL-инъекция (/login) ===
username: admin' --
код ответа: 302
Location: /profile/admin
Успех: вошли под admin без пароля

=== Хранимая XSS (/profile) ===
Уязвимо: <script> пришёл в HTML без экранирования
```

---

# Часть 2. Патч

## Фикс SQL-инъекции

Поменяла сборку строки на параметризованный запрос:

```python
user = db.execute(
    "SELECT * FROM users WHERE username = ?",
    (username,),
).fetchone()

if user and check_password_hash(user["password"], password):
    ...
```

Теперь username уходит в базу как обычное значение, а не как часть команды.
`admin' --` ищется как буквальное имя пользователя — такого нет, вход не
проходит. Заодно пароли теперь хранятся хешем, а не в открытом виде.

Повторяю ту же инъекцию уже на исправленной версии:

<img width="900" height="650" alt="11_patched_sqli_blocked" src="https://github.com/user-attachments/assets/2118985c-caef-41ff-ada6-de5d1a68d07e" />


## Фикс XSS

Убрала `|safe`:

```jinja2
{{ c.text }}
```

Jinja2 снова сам экранирует спецсимволы. Пробую тот же payload ещё раз:

<img width="900" height="650" alt="12_patched_xss_escaped" src="https://github.com/user-attachments/assets/7c200535-5ec1-4bff-b350-6906204778bf" />

*Теперь `<script>...</script>` просто виден как обычный текст рядом с именем
`hacker1`. Никакого окна, код не выполнился.*

## Что показывает exploit.py после патча

```
=== SQL-инъекция (/login) ===
код ответа: 200
Не сработало

=== Хранимая XSS (/profile) ===
Не уязвимо: payload экранирован
```

## Сравнение

| Что проверяла        | До патча                          | После патча                     |
|------------------------|--------------------------------------|---------------------------------|
| SQL-инъекция при входе | вошла под admin без пароля          | вход не проходит                |
| XSS в комментариях     | код выполняется, alert срабатывает  | текст показывается как обычный  |
