# Radicale — clean local CalDAV fork

Форк [Kozea/Radicale](https://github.com/Kozea/Radicale) для локального календаря бота-напоминалки.
Лицензия — GNU GPL v3, см. `COPYING.md`.

## Что оставлено

- CalDAV-сервер (`radicale`), файловое хранилище `multifilesystem`;
- авторизация `htpasswd` и отключённая `none` (только localhost);
- права `owner_only`, `owner_write`, `authenticated`, `from_file`;
- локальный веб-интерфейс управления коллекциями (без внешних ресурсов);
- локальный `sharing` (отключён в рабочем конфиге).

## Что удалено

- внешние бэкенды авторизации: LDAP, OAuth2, IMAP, Dovecot, PAM и доверие заголовкам прокси;
- внешние хуки: SMTP/e-mail и RabbitMQ;
- CI, Docker, документация, сайт, интеграционные тесты и тестовые фикстуры upstream.

В коде сервера нет телеметрии, рекламы и обращений к внешним сервисам.

## Запуск

```bash
python -m radicale --config /path/to/radicale.conf
```

Рабочий конфиг и запуск находятся в основном проекте: `calendar/radicale.conf`, `calendar/server.py`.
