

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

Содержтмие файлов
```bash
padmin@Besm-M:/raid0/dz12/ansible$ la
.vagrant  Vagrantfile  ansible.cfg  nginx.yml  staging  templates
padmin@Besm-M:/raid0/dz12/ansible$ cat Vagrantfile 
# -*- mode: ruby -*-
# vim: set ft=ruby :

MACHINES = {
  :nginx => {
        :box_name => "generic/ubuntu2204",
        :vm_name => "nginx",
        :net => [
           ["192.168.11.150",  2, "255.255.255.0", "mynet"],
        ]
  }
}

Vagrant.configure("2") do |config|

  MACHINES.each do |boxname, boxconfig|

    config.vm.define boxname do |box|
   
      box.vm.box = boxconfig[:box_name]
      box.vm.host_name = boxconfig[:vm_name]
      
      box.vm.provider "virtualbox" do |v|
        v.memory = 768
        v.cpus = 1
       end

      boxconfig[:net].each do |ipconf|
        box.vm.network("private_network", ip: ipconf[0], adapter: ipconf[1], netmask: ipconf[2])
      end

      if boxconfig.key?(:public)
        box.vm.network "public_network", boxconfig[:public]
      end

      box.vm.provision "shell", inline: <<-SHELL
        mkdir -p ~root/.ssh
        cp ~vagrant/.ssh/auth* ~root/.ssh
        sudo sed -i 's/\#PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config
        systemctl restart sshd
      SHELL
    end
  end
end
padmin@Besm-M:/raid0/dz12/ansible$ cat ansible.cfg 
[defaults]
inventory = staging/hosts
remote_user = vagrant
host_key_checking = False
retry_files_enabled = False
padmin@Besm-M:/raid0/dz12/ansible$ cat nginx.yml 
---
- name: NGINX | Install and configure NGINX
  hosts: nginx
  become: true
  vars:
    nginx_listen_port: 8080

  tasks:
    - name: NGINX | Install NGINX package
      apt:
        name: nginx
        state: present
        update_cache: yes
      tags:
        - nginx-package

    - name: NGINX | Create NGINX config file from template
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/sites-available/default
      notify: restart nginx
      tags:
        - nginx-configuration

  handlers:
    - name: restart nginx
      systemd:
        name: nginx
        state: restarted
        enabled: yes

padmin@Besm-M:/raid0/dz12/ansible$ cat templates/nginx.conf.j2 
server {
    listen {{ nginx_listen_port }} default_server;
    listen [::]:{{ nginx_listen_port }} default_server;

    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
padmin@Besm-M:/raid0/dz12/ansible$ cat staging/hosts 
[web]
nginx ansible_host=127.0.0.1 ansible_port=2222 ansible_user=vagrant ansible_private_key_file=.vagrant/machines/nginx/virtualbox/private_key

```
