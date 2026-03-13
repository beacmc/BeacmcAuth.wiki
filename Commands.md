# Command list

| Command         | Description                    | Permission       |
|-----------------|--------------------------------|----------------|
| /login <password> | Log in to your account        | NONE     |
| /register <password> | Register a new account      | NONE   |
| /changepassword <old> <new> | Change your password | NONE |
| /logout         | Log out of your account        | NONE    |
| /secret         | Setting up a security question        | NONE    |
| /link `(configurable)`         | Account linking confirmation        | NONE    |
| /email         | Email setup        | NONE    |
| /premium         | Switches the account to premium status        | beacmcauth.premium    |
| /crack         | Switches the account to crack status        | beacmcauth.crack    |
| /auth         | Administrative commands        | beacmcauth.admin    |
| /alts         | Search for alternative accounts        | beacmcauth.admin    |

# Детальное объяснение

Команда `/login (пароль)`

Алиасы `/log`, `/l`

Заддержка: **~10 секунд**

***

Команда `/register (пароль) (пароль)`

Алиасы `/reg`

Заддержка: **~10 секунд**

> В конфигурации можно выключить модуль `repeat-password` и для регистрации игроки должны будут ввести `/register (пароль)`

***

Команда `/changepassword (старый пароль) (новый пароль)`

Алиасы `/changepass`, `/cpass`, `/cp`

Заддержка: **~10 секунд**