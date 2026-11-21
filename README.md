[ps_ax.sh](https://github.com/user-attachments/files/35218415/ps_ax.sh)

# Домашнее задание. 10
Управление процессами

## Цель задания
- Научиться анализировать состояние процессов и управлять их выполнением.

## Задание
Реализация аналога ps ax
1. Создать скрипт, который получает информацию о процессах через файловую систему /proc;
2. Реализовать вывод не менее следующих полей:
- PID;
- PPID;
- Состояние процесса;
- Команда запуска.
3. Проверить работу скрипта на запущенной системе.
4. Зафиксировать пример результата работы.

## Выполнение
- PID берётся из имени директории /proc/<PID>/
- PPID, STATE(состояние процесса) и COMMAND (команда запуска) вытащим из /proc/<PID>/stat 3, 4 и 2 поля

Скрипт
```bash
#!/bin/bash
printf "%8s %8s %6s  %s\n" "PID" "PPID" "STAT" "COMMAND"
printf -- "------------------------------------------------------------\n"

for pid_dir in /proc/[0-9]*; do
    pid=${pid_dir#/proc/}

    if [ -r "$pid_dir/stat" ]; then
        read -r state ppid comm < <(awk '{print $3, $4, $2}' "$pid_dir/stat" 2>/dev/null)
        cmd=${comm//[()]/}
    else
        continue
    fi

    printf "%8s %8s %6s  %s\n" "$pid" "$ppid" "$state" "$cmd"
done | sort -k1,1n

```

Запуск скрипта
```bash
root@ubuntu-server:/home/padmin# ./ps_ax.sh
     PID     PPID   STAT  COMMAND
------------------------------------------------------------
       1        0      S  systemd
       2        0      S  kthreadd
       3        2      S  pool_workqueue_release
       4        2      I  kworker/R-rcu_g
       5        2      I  kworker/R-rcu_p
       6        2      I  kworker/R-slub_
       7        2      I  kworker/R-netns
       9        2      I  kworker/0:0H-events_highpri
      12        2      I  kworker/R-mm_pe
      13        2      I  rcu_tasks_kthread
      14        2      I  rcu_tasks_rude_kthread
      15        2      I  rcu_tasks_trace_kthread
      16        2      S  ksoftirqd/0
      17        2      I  rcu_preempt
      18        2      S  migration/0
      19        2      S  idle_inject/0
      20        2      S  cpuhp/0
      21        2      S  cpuhp/2
      22        2      S  idle_inject/2
      23        2      S  migration/2
      24        2      S  ksoftirqd/2
      26        2      I  kworker/2:0H-events_highpri
	  
...

  131222     4613      S  sudo
  131265   131222      S  sudo
  131266   131265      S  su
  131267   131266      S  bash
  144307        2      I  kworker/4:2
  146945        2      I  kworker/3:0
  146982        2      I  kworker/7:0-mm_percpu_wq
  148136        2      I  kworker/2:0
  148137        2      I  kworker/2:2-cgroup_free
  148324        2      I  kworker/u16:3
  148976    27605      S  sleep
  148977   131267      S  ps_ax.sh
  148978   148977      S  ps_ax.sh
  148979   148977      S  sort

```


Запуск ps ax
```bash
root@ubuntu-server:/home/padmin# ps ax
    PID TTY      STAT   TIME COMMAND
      1 ?        Ss     0:02 /sbin/init
      2 ?        S      0:00 [kthreadd]
      3 ?        S      0:00 [pool_workqueue_release]
      4 ?        I<     0:00 [kworker/R-rcu_g]
      5 ?        I<     0:00 [kworker/R-rcu_p]
      6 ?        I<     0:00 [kworker/R-slub_]
      7 ?        I<     0:00 [kworker/R-netns]
      9 ?        I<     0:00 [kworker/0:0H-events_highpri]
     12 ?        I<     0:00 [kworker/R-mm_pe]
     13 ?        I      0:00 [rcu_tasks_kthread]
     14 ?        I      0:00 [rcu_tasks_rude_kthread]
     15 ?        I      0:00 [rcu_tasks_trace_kthread]
     16 ?        S      0:00 [ksoftirqd/0]
     17 ?        I      0:01 [rcu_preempt]
     18 ?        S      0:00 [migration/0]
     19 ?        S      0:00 [idle_inject/0]
     20 ?        S      0:00 [cpuhp/0]
     21 ?        S      0:00 [cpuhp/2]
     22 ?        S      0:00 [idle_inject/2]
     23 ?        S      0:00 [migration/2]
     24 ?        S      0:00 [ksoftirqd/2]
     26 ?        I<     0:00 [kworker/2:0H-events_highpri]
	 
...

 131222 pts/0    S+     0:00 sudo su
 131265 pts/2    Ss     0:00 sudo su
 131266 pts/2    S      0:00 su
 131267 pts/2    S      0:00 bash
 144307 ?        I      0:00 [kworker/4:2]
 146945 ?        I      0:00 [kworker/3:0]
 146982 ?        I      0:00 [kworker/7:0-mm_percpu_wq]
 148136 ?        I      0:00 [kworker/2:0]
 148137 ?        I      0:00 [kworker/2:2-cgroup_free]
 148324 ?        I      0:00 [kworker/u16:3]
 149528 ?        S      0:00 sleep 1
 149529 pts/2    R+     0:00 ps ax

```


Подсчет строк вывода скрипта и команды ps ax 
```bash
root@ubuntu-server:/home/padmin# ps ax | wc -l
187
root@ubuntu-server:/home/padmin# ./ps_ax.sh | wc -l
190
root@ubuntu-server:/home/padmin#

```

