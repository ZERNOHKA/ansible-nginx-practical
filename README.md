# Ansible: переменные и шаблоны

В `playbook.yml` можно поменять название сайта, папку и порт. Ansible создаёт папку, записывает HTML и конфиг из `templates/`, потом проверяет конфиг и перечитывает Nginx.

Для запуска нужен отдельный Linux с SSH, Python 3 и запущенным Nginx. На рабочем сервере лучше не запускать: плейбук заменяет `/etc/nginx/nginx.conf`.

Пример `inventory.ini`. Хост и пользователя надо заменить на свои:

```ini
[web]
lab ansible_host=lab.example.invalid ansible_user=student
```

## Как проверить

```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
ansible-playbook -i inventory.ini playbook.yml --check --diff
ansible-playbook -i inventory.ini playbook.yml
```

Если `sudo` просит пароль, к двум последним командам можно добавить `-K`.

Туннель запускается в отдельном терминале:

```bash
ssh -N -L 127.0.0.1:18080:127.0.0.1:8080 student@lab.example.invalid
```

На `http://127.0.0.1:18080/` должна открыться страница «Учебный сайт». Потом в `playbook.yml` меняем `app_name` на любое другое название, а `nginx_port` на `8081`. Снова запускаем плейбук и вместо старого туннеля открываем этот:

```bash
ssh -N -L 127.0.0.1:18081:127.0.0.1:8081 student@lab.example.invalid
```

На `http://127.0.0.1:18081/` будет новое название. Оба порта проверены через `curl` по туннелю. Если запустить плейбук ещё раз без правок, каталог и оба шаблона покажут `ok`, а перечитывание Nginx снова покажет `changed`.
