# Ansible Lab: Nginx & Git Management

Этот репозиторий содержит плейбуки Ansible для настройки учебного сервера.

## Файлы
- `playbook.yml` - установка и запуск Nginx.
- `install-git.yml` - установка Git.
- `remove-git.yml` - удаление Git.
- `inventory.ini` - инвентаризация (замените IP и пользователя на свои).

## Запуск
Для запуска используйте:
```bash
ansible-playbook playbook.yml -K
ansible-playbook install-git.yml -K
ansible-playbook remove-git.yml -K