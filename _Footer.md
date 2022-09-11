* SECRET_KEY - CSRF токен джанги;
* BOT_TOKEN - нужно создать бота через [BotFather](https://t.me/BotFather) в телеграм. После создания - получаем токен бота;
* API_URL - урл или ip, где расположен Django;
* Авторизация в апи сделана через пользователя в Django:
> API_AUTH_USER,
> API_AUTH_PASSWORD

* POSTGRES_USER - имя пользователя бд;
* POSTGRES_PASSWORD - пароль бд;

* Для создания суперюзера (можно использовать для авторизации в аги):
> ADMIN_NAME,
> ADMIN_PASSWORD