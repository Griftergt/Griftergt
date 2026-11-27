# Домашнее задание. 11
Практика с SELinux

## Цель задания
- Работать с SELinux: диагностировать проблемы и модифицировать политики SELinux для корректной работы приложений, если это требуется.
## Задание
Реализация аналога ps ax
1. Запустить nginx на нестандартном порту 3-мя разными способами:
- переключатели setsebool;
- добавление нестандартного порта в имеющийся тип;
- формирование и установка модуля SELinux.
3. Обеспечить работоспособность приложения при включенном selinux:
- развернуть приложенный стенд https://github.com/mbfx/otus-linux-adm/tree/master/selinux_dns_problems;
- выяснить причину неработоспособности механизма обновления зоны (см. README);
- предложить решение (или решения) для данной проблемы;
- выбрать одно из решений для реализации, предварительно обосновав выбор;
- реализовать выбранное решение и продемонстрировать его работоспособность.


## Выполнение
Развёрнут первый стенд. Вместо VirtualBox используется HyperV


```bash

[root@selinux ~]# systemctl status firewalld
○ firewalld.service - firewalld - dynamic firewall daemon
     Loaded: loaded (/usr/lib/systemd/system/firewalld.service; disabled; preset: enabled)
     Active: inactive (dead)
       Docs: man:firewalld(1)
[root@selinux ~]# nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
[root@selinux ~]# getenforce
Enforcing
[root@selinux ~]# systemctl status nginx
× nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)
     Active: failed (Result: exit-code) since Fri 2026-11-27 06:45:18 UTC; 16min ago
    Process: 5232 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 5233 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=1/FAILURE)
        CPU: 14ms

Nov 27 06:45:18 selinux systemd[1]: Starting The nginx HTTP and reverse proxy server...
Nov 27 06:45:18 selinux nginx[5233]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Nov 27 06:45:18 selinux nginx[5233]: nginx: [emerg] bind() to 0.0.0.0:4881 failed (13: Permission denied)
Nov 27 06:45:18 selinux nginx[5233]: nginx: configuration file /etc/nginx/nginx.conf test failed
Nov 27 06:45:18 selinux systemd[1]: nginx.service: Control process exited, code=exited, status=1/FAILURE
Nov 27 06:45:18 selinux systemd[1]: nginx.service: Failed with result 'exit-code'.
Nov 27 06:45:18 selinux systemd[1]: Failed to start The nginx HTTP and reverse proxy server.


```
Способ 1: Использование переключателей setsebool

Разрешим в SELinux работу nginx на порту TCP 4881 c помощью переключателей setsebool
```bash
[root@selinux ~]# grep nginx /var/log/audit/audit.log | audit2why
type=AVC msg=audit(1795761918.297:714): avc:  denied  { name_bind } for  pid=5233 comm="nginx" src=4881 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:unreserved_port_t:s0 tclass=tcp_socket permissive=0

        Was caused by:
        The boolean nis_enabled was set incorrectly.
        Description:
        Allow nis to enabled

        Allow access by executing:
        # setsebool -P nis_enabled 1

[root@selinux ~]# setsebool -P nis_enabled on
[root@selinux ~]# systemctl restart nginx
systemctl status nginx
● nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)
     Active: active (running) since Fri 2026-11-27 07:15:45 UTC; 8ms ago
    Process: 14913 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 14914 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 14915 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 14916 (nginx)
      Tasks: 3 (limit: 11684)
     Memory: 2.9M
        CPU: 23ms
     CGroup: /system.slice/nginx.service
             ├─14916 "nginx: master process /usr/sbin/nginx"
             ├─14917 "nginx: worker process"
             └─14918 "nginx: worker process"

Nov 27 07:15:45 selinux systemd[1]: Starting The nginx HTTP and reverse proxy server...
Nov 27 07:15:45 selinux nginx[14914]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Nov 27 07:15:45 selinux nginx[14914]: nginx: configuration file /etc/nginx/nginx.conf test is successful
Nov 27 07:15:45 selinux systemd[1]: Started The nginx HTTP and reverse proxy server.

[root@selinux ~]# getsebool -a | grep nis_enabled
nis_enabled --> on

```


Откатимся для следующего этапа
```bash
[root@selinux ~]# setsebool -P nis_enabled off
systemctl restart nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.


```


Способ 2: Добавление нестандартного порта в имеющийся тип
```bash


```

```bash


```

```bash


```


```bash


```


```bash


```


```bash


```


```bash


```


```bash


```
