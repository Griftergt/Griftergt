

# Домашнее задание. 12
Первые шаги с Ansible

## Цель задания
- написать первые шаги с Ansible.
## Задание
- необходимо использовать модуль yum/apt;
- конфигурационные файлы должны быть взяты из шаблона jinja2 с переменными;
- после установки nginx должен быть в режиме enabled в systemd;
- должен быть использован notify для старта nginx после установки;
- сайт должен слушать на нестандартном порту — 8080, для этого использовать переменные в Ansible.


## Выполнение
Развёрнуто окружение
<img width="2299" height="235" alt="environment" src="https://github.com/user-attachments/assets/36017ea4-ee61-4471-a87a-26c676e640b7" />
<img width="1076" height="145" alt="ssh" src="https://github.com/user-attachments/assets/a6afc69b-a2c6-448d-b109-042fb73adb3e" />


Запущен плейбук
<img width="1384" height="491" alt="ansible-playbook" src="https://github.com/user-attachments/assets/33e06fca-d9d2-442b-9153-a519b71d13b9" />

Проверено соединение
<img width="811" height="616" alt="curl" src="https://github.com/user-attachments/assets/81f9c3d9-b0ac-4b5d-a228-07fe6ed58f3d" />
<img width="825" height="413" alt="http" src="https://github.com/user-attachments/assets/76b4f1f1-a3a9-419b-add8-5405b83fbf84" />


```bash

```
