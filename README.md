<img width="2557" height="1155" alt="1_1" src="https://github.com/user-attachments/assets/beed66c5-728a-4b7f-9652-ed83b8ab2160" />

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
[root@selinux ~]# semanage port -l | grep http
http_cache_port_t              tcp      8080, 8118, 8123, 10001-10010
http_cache_port_t              udp      3130
http_port_t                    tcp      80, 81, 443, 488, 8008, 8009, 8443, 9000
pegasus_http_port_t            tcp      5988
pegasus_https_port_t           tcp      5989
[root@selinux ~]# semanage port -a -t http_port_t -p tcp 4881
[root@selinux ~]# systemctl restart nginx
systemctl status nginx
● nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)
     Active: active (running) since Fri 2026-11-27 07:27:03 UTC; 6ms ago
    Process: 19020 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 19021 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 19022 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 19023 (nginx)
      Tasks: 3 (limit: 11684)
     Memory: 2.8M
        CPU: 23ms
     CGroup: /system.slice/nginx.service
             ├─19023 "nginx: master process /usr/sbin/nginx"
             ├─19024 "nginx: worker process"
             └─19025 "nginx: worker process"

Nov 27 07:27:03 selinux systemd[1]: Starting The nginx HTTP and reverse proxy server...
Nov 27 07:27:03 selinux nginx[19021]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Nov 27 07:27:03 selinux nginx[19021]: nginx: configuration file /etc/nginx/nginx.conf test is successful
Nov 27 07:27:03 selinux systemd[1]: Started The nginx HTTP and reverse proxy server.
[root@selinux ~]# semanage port -d -t http_port_t -p tcp 4881
systemctl restart nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.


```

Способ 3: Формирование и установка модуля SELinux

```bash

[root@selinux ~]# systemctl start nginx   # Упадёт
grep nginx /var/log/audit/audit.log | audit2allow -M nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.
******************** IMPORTANT ***********************
To make this policy package active, execute:

semodule -i nginx.pp

[root@selinux ~]# semodule -i nginx.pp
[root@selinux ~]# systemctl start nginx
systemctl status nginx
● nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)
     Active: active (running) since Fri 2026-11-27 07:30:48 UTC; 6ms ago
    Process: 20432 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 20433 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 20434 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 20435 (nginx)
      Tasks: 3 (limit: 11684)
     Memory: 2.9M
        CPU: 24ms
     CGroup: /system.slice/nginx.service
             ├─20435 "nginx: master process /usr/sbin/nginx"
             ├─20436 "nginx: worker process"
             └─20437 "nginx: worker process"

Nov 27 07:30:48 selinux systemd[1]: Starting The nginx HTTP and reverse proxy server...
Nov 27 07:30:48 selinux nginx[20433]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Nov 27 07:30:48 selinux nginx[20433]: nginx: configuration file /etc/nginx/nginx.conf test is successful
Nov 27 07:30:48 selinux systemd[1]: Started The nginx HTTP and reverse proxy server.
[root@selinux ~]# semodule -l | grep nginx
nginx


```
Развёрнут второй стенд. В качестве вм с Ansible использовалась ВМ с прошдых ДЗ.

Не с первой попытки плейбук отработал
```bash
root@ansible:~/otus-linux-adm/selinux_dns_problems/provisioning# /root/.local/bin/ansible -i /home/padmin/inventory.ini all -m ping
client | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python"
    },
    "changed": false,
    "ping": "pong"
}
ns01 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python"
    },
    "changed": false,
    "ping": "pong"
}
root@ansible:~/otus-linux-adm/selinux_dns_problems/provisioning# /root/.local/bin/ansible-playbook -i /home/padmin/inventory.ini playbook.yml

PLAY [all] ***********************************************************************************************************************************************************************************************

TASK [Gathering Facts] ***********************************************************************************************************************************************************************************
ok: [ns01]
ok: [client]

TASK [install packages] **********************************************************************************************************************************************************************************
ok: [ns01]
ok: [client]

PLAY [ns01] **********************************************************************************************************************************************************************************************

TASK [Gathering Facts] ***********************************************************************************************************************************************************************************
ok: [ns01]

TASK [copy named.conf] ***********************************************************************************************************************************************************************************
changed: [ns01]

TASK [copy master zone dns.lab] **************************************************************************************************************************************************************************
changed: [ns01] => (item=/root/otus-linux-adm/selinux_dns_problems/provisioning/files/ns01/named.dns.lab)
changed: [ns01] => (item=/root/otus-linux-adm/selinux_dns_problems/provisioning/files/ns01/named.dns.lab.view1)

TASK [copy dynamic zone ddns.lab] ************************************************************************************************************************************************************************
changed: [ns01]

TASK [copy dynamic zone ddns.lab.view1] ******************************************************************************************************************************************************************
changed: [ns01]

TASK [copy master zone newdns.lab] ***********************************************************************************************************************************************************************
changed: [ns01]

TASK [copy rev zones] ************************************************************************************************************************************************************************************
changed: [ns01]

TASK [copy resolv.conf to server] ************************************************************************************************************************************************************************
changed: [ns01]

TASK [copy transferkey to server] ************************************************************************************************************************************************************************
changed: [ns01]

TASK [set /etc/named permissions] ************************************************************************************************************************************************************************
changed: [ns01]

TASK [set /etc/named/dynamic permissions] ****************************************************************************************************************************************************************
changed: [ns01]

TASK [ensure named is running and enabled] ***************************************************************************************************************************************************************
changed: [ns01]

PLAY [client] ********************************************************************************************************************************************************************************************

TASK [Gathering Facts] ***********************************************************************************************************************************************************************************
ok: [client]

TASK [copy resolv.conf to the client] ********************************************************************************************************************************************************************
changed: [client]

TASK [copy rndc conf file] *******************************************************************************************************************************************************************************
changed: [client]

TASK [copy motd to the client] ***************************************************************************************************************************************************************************
changed: [client]

TASK [copy transferkey to client] ************************************************************************************************************************************************************************
changed: [client]

PLAY RECAP ***********************************************************************************************************************************************************************************************
client                     : ok=7    changed=4    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
ns01                       : ok=14   changed=11   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0


```

Подключимся к клиенту: я настроил подключение через moba extern так удобнее.
Попробуем внести изменения в зону

```bash
[vagrant@client01 ~]$ nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> zone ddns.lab
> update add www.ddns.lab. 60 A 192.168.50.15
> send
update failed: SERVFAIL
> quit
[vagrant@client01 ~]$ sudo -i
[root@client01 ~]# cat /var/log/audit/audit.log | audit2why


```
Подключимся к серверу: через moba

```bash
[vagrant@ns001 ~]$ sudo -i
[root@ns001 ~]# cat /var/log/audit/audit.log | audit2why
type=AVC msg=audit(1795780754.698:1778): avc:  denied  { create } for  pid=6714 comm="isc-worker0000" name="named.ddns.lab.view1.jnl" scontext=system_u:system_r:named_t:s0 tcontext=system_u:object_r:etc_t:s0 tclass=file permissive=0

        Was caused by:
                Missing type enforcement (TE) allow rule.

                You can use audit2allow to generate a loadable module to allow this access.

[root@ns001 ~]# ls -alZ /var/named/named.localhost
-rw-r-----. root named system_u:object_r:named_zone_t:s0 /var/named/named.localhost
[root@ns001 ~]# ls -laZ /etc/named
drw-rwx---. root named system_u:object_r:etc_t:s0       .
drwxr-xr-x. root root  system_u:object_r:etc_t:s0       ..
drw-rwx---. root named unconfined_u:object_r:etc_t:s0   dynamic
-rw-rw----. root named system_u:object_r:etc_t:s0       named.50.168.192.rev
-rw-rw----. root named system_u:object_r:etc_t:s0       named.dns.lab
-rw-rw----. root named system_u:object_r:etc_t:s0       named.dns.lab.view1
-rw-rw----. root named system_u:object_r:etc_t:s0       named.newdns.lab
[root@ns001 ~]# sudo semanage fcontext -l | grep named
/etc/rndc.*                                        regular file       system_u:object_r:named_conf_t:s0
/var/named(/.*)?                                   all files          system_u:object_r:named_zone_t:s0
.............................................
/var/named/chroot/usr/lib64 = /usr/lib
[root@ns001 ~]# sudo chcon -R -t named_zone_t /etc/named
[root@ns001 ~]# ls -laZ /etc/named
drw-rwx---. root named system_u:object_r:named_zone_t:s0 .
drwxr-xr-x. root root  system_u:object_r:etc_t:s0       ..
drw-rwx---. root named unconfined_u:object_r:named_zone_t:s0 dynamic
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.50.168.192.rev
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.dns.lab
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.dns.lab.view1
-rw-rw----. root named system_u:object_r:named_zone_t:s0 named.newdns.lab


```
Попробуем снова внести изменения с клиента:

```bash
[root@client01 ~]# nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> zone ddns.lab
> update add www.ddns.lab. 60 A 192.168.50.15
> send
> quit
[root@client01 ~]# dig www.ddns.lab

; <<>> DiG 9.11.4-P2-RedHat-9.11.4-26.P2.el7_9.16 <<>> www.ddns.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 23612
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;www.ddns.lab.                  IN      A

;; ANSWER SECTION:
www.ddns.lab.           60      IN      A       192.168.50.15

;; AUTHORITY SECTION:
ddns.lab.               3600    IN      NS      ns01.dns.lab.

;; ADDITIONAL SECTION:
ns01.dns.lab.           3600    IN      A       192.168.50.10

;; Query time: 0 msec
;; SERVER: 192.168.50.10#53(192.168.50.10)
;; WHEN: Fri Nov 27 12:11:05 UTC 2026
;; MSG SIZE  rcvd: 96


```
Рестартуем хосты  и видим, что  настройки сохранились.

```bash
Last login: Fri Nov 27 11:54:57 2026 from 192.168.50.50
###############################
### Welcome to the DNS lab! ###
###############################

- Use this client to test the enviroment
- with dig or nslookup. Ex:
    dig @192.168.50.10 ns01.dns.lab

- nsupdate is available in the ddns.lab zone. Ex:
    nsupdate -k /etc/named.zonetransfer.key
    server 192.168.50.10
    zone ddns.lab
    update add www.ddns.lab. 60 A 192.168.50.15
    send

- rndc is also available to manage the servers
    rndc -c ~/rndc.conf reload

###############################
### Enjoy! ####################
###############################
[vagrant@client01 ~]$ dig @192.168.50.10 www.ddns.lab

; <<>> DiG 9.11.4-P2-RedHat-9.11.4-26.P2.el7_9.16 <<>> @192.168.50.10 www.ddns.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41684
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;www.ddns.lab.                  IN      A

;; ANSWER SECTION:
www.ddns.lab.           60      IN      A       192.168.50.15

;; AUTHORITY SECTION:
ddns.lab.               3600    IN      NS      ns01.dns.lab.

;; ADDITIONAL SECTION:
ns01.dns.lab.           3600    IN      A       192.168.50.10

;; Query time: 0 msec
;; SERVER: 192.168.50.10#53(192.168.50.10)
;; WHEN: Fri Nov 27 12:16:12 UTC 2026
;; MSG SIZE  rcvd: 96


```
 Вернуть правила обратно

```bash
[vagrant@ns001 ~]$ sudo restorecon -v -R /etc/named
restorecon reset /etc/named context system_u:object_r:named_zone_t:s0->system_u:object_r:etc_t:s0
restorecon reset /etc/named/named.dns.lab context system_u:object_r:named_zone_t:s0->system_u:object_r:etc_t:s0
restorecon reset /etc/named/named.dns.lab.view1 context system_u:object_r:named_zone_t:s0->system_u:object_r:etc_t:s0
restorecon reset /etc/named/dynamic context unconfined_u:object_r:named_zone_t:s0->unconfined_u:object_r:etc_t:s0
restorecon reset /etc/named/dynamic/named.ddns.lab context system_u:object_r:named_zone_t:s0->system_u:object_r:etc_t:s0
restorecon reset /etc/named/dynamic/named.ddns.lab.view1 context system_u:object_r:named_zone_t:s0->system_u:object_r:etc_t:s0
restorecon reset /etc/named/dynamic/named.ddns.lab.view1.jnl context system_u:object_r:named_zone_t:s0->system_u:object_r:etc_t:s0
restorecon reset /etc/named/named.newdns.lab context system_u:object_r:named_zone_t:s0->system_u:object_r:etc_t:s0
restorecon reset /etc/named/named.50.168.192.rev context system_u:object_r:named_zone_t:s0->system_u:object_r:etc_t:s0


```
