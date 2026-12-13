# Настройка Docker (Ansible)

Автоматическая установка Docker Engine, CLI и Docker Compose на серверы Ubuntu, настройка ротации логов и прав пользователей.

## Запуск

1. Создайте рабочий файл инвентаря из шаблона и укажите в нём IP-адрес сервера и SSH-пользователя:
```bash
cp inventory.example.yml inventory.yml
```

2. При необходимости поправьте переменные в `site.yml` (список пользователей `docker_users` и лимиты логов).

3. Запустите плейбук:
```bash
ansible-playbook -i inventory.yml site.yml
```
или (если инвентарь указан в `ansible.cfg`):
```bash
ansible-playbook site.yml
```

## Проверка на сервере

```bash
sudo su - deploy
docker ps
```
