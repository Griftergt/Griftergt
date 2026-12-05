
Vagrant.configure("2") do |config|
  # Используем любой доступный образ, например Ubuntu 22.04
  config.vm.box = "ubuntu/jammy64"

  # Настройка памяти ВМ: 1024 МБ
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
  end

  # Проброс порта 80 (гость) -> 8080 (хост)
  config.vm.network "forwarded_port", guest: 80, host: 8080

  # Добавление двух дисков по 1 ГБ каждый
  config.vm.disk :disk, size: "1GB", name: "disk1"
  config.vm.disk :disk, size: "1GB", name: "disk2"

  # Провижининг: форматирование, монтирование, fstab
  config.vm.provision "shell", inline: <<-SHELL
    # Определяем имена добавленных дисков (обычно /dev/sdb и /dev/sdc)
    DISK1="/dev/sdb"
    DISK2="/dev/sdc"

    # Форматируем в ext4 (если ещё не отформатированы)
    mkfs.ext4 -F $DISK1
    mkfs.ext4 -F $DISK2

    # Создаём точки монтирования
    mkdir -p /mnt/disk1 /mnt/disk2

    # Монтируем
    mount $DISK1 /mnt/disk1
    mount $DISK2 /mnt/disk2

    # Добавляем записи в /etc/fstab для автомонтирования
    echo "$DISK1 /mnt/disk1 ext4 defaults 0 2" >> /etc/fstab
    echo "$DISK2 /mnt/disk2 ext4 defaults 0 2" >> /etc/fstab
  SHELL
end


# Домашнее задание. 13
Расширенная настройка дисков и сетей

## Цель задания
- научиться добавлять диски и настраивать сетевые соединения.
## Задание
1. Подготовка окружения:
- Убедиться, что установлены VirtualBox и Vagrant.
- Создайть директорию для проекта.
2. Создать базовую виртуальную машину:
- Использовать образ ubuntu/jammy64.
- Настроить память ВМ: 1024 МБ.
3. Добавление дисков:
  - Добавить пару виртуальных диска размером 1 ГБ каждый.
4. Настройка сети:
Настроить проброс 80 порта с гостевой системы на порт 8080 хостовой системы.
5. Провижининг:
Написать провижининг, который:
- Форматирует добавленные диски в файловую систему ext4.
- Создает точки монтирования /mnt/disk1 и /mnt/disk2.
- Монтирует диски в указанные директории.
- Добавляет записи в /etc/fstab для автоматического монтирования при загрузке.



## Выполнение
1 Развёрнуто окружение
<img width="870" height="46" alt="cd" src="https://github.com/user-attachments/assets/9be4ec04-5da1-42b7-a4d1-8294b2432f3b" />
<img width="1676" height="117" alt="vb" src="https://github.com/user-attachments/assets/cd0c2389-b4b1-484d-a047-62c66929c2fe" />
Создна базовая виртуальная машина
```bash
padmin@Besm-M:/raid0/dz13$ vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
==> default: Box 'ubuntu/jammy64' could not be found. Attempting to find and install...
    default: Box Provider: virtualbox
    default: Box Version: >= 0
==> default: Loading metadata for box 'ubuntu/jammy64'
    default: URL: https://vagrantcloud.com/api/v2/vagrant/ubuntu/jammy64
==> default: Adding box 'ubuntu/jammy64' (v20241002.0.0) for provider: virtualbox
    default: Downloading: https://vagrantcloud.com/ubuntu/boxes/jammy64/versions/20241002.0.0/providers/virtualbox/unknown/vagrant.box
==> default: Successfully added box 'ubuntu/jammy64' (v20241002.0.0) for 'virtualbox'!
==> default: Importing base box 'ubuntu/jammy64'...
==> default: Matching MAC address for NAT networking...
==> default: Checking if box 'ubuntu/jammy64' version '20241002.0.0' is up to date...
==> default: Setting the name of the VM: dz13_default_1796475411437_58563
Vagrant is currently configured to create VirtualBox synced folders with
the `SharedFoldersEnableSymlinksCreate` option enabled. If the Vagrant
guest is not trusted, you may want to disable this option. For more
information on this option, please refer to the VirtualBox manual:

  https://www.virtualbox.org/manual/ch04.html#sharedfolders

This option can be disabled globally with an environment variable:

  VAGRANT_DISABLE_VBOXSYMLINKCREATE=1

or on a per folder basis within the Vagrantfile:

  config.vm.synced_folder '/host/path', '/guest/path', SharedFoldersEnableSymlinksCreate: false
==> default: Clearing any previously set network interfaces...
==> default: Preparing network interfaces based on configuration...
    default: Adapter 1: nat
==> default: Forwarding ports...
    default: 80 (guest) => 8080 (host) (adapter 1)
    default: 22 (guest) => 2222 (host) (adapter 1)
==> default: Configuring storage mediums...
    default: Disk 'disk1' not found in guest. Creating and attaching disk to guest...
    default: Disk 'disk2' not found in guest. Creating and attaching disk to guest...
==> default: Running 'pre-boot' VM customizations...
==> default: Booting VM...
==> default: Waiting for machine to boot. This may take a few minutes...
    default: SSH address: 127.0.0.1:2222
    default: SSH username: vagrant
    default: SSH auth method: private key
    default: 
    default: Vagrant insecure key detected. Vagrant will automatically replace
    default: this with a newly generated keypair for better security.
    default: 
    default: Inserting generated public key within guest...
    default: Removing insecure key from the guest if it's present...
    default: Key inserted! Disconnecting and reconnecting using new SSH key...
==> default: Machine booted and ready!
==> default: Checking for guest additions in VM...
    default: The guest additions on this VM do not match the installed version of
    default: VirtualBox! In most cases this is fine, but in rare cases it can
    default: prevent things such as shared folders from working properly. If you see
    default: shared folder errors, please make sure the guest additions within the
    default: virtual machine match the version of VirtualBox you have installed on
    default: your host and reload your VM.
    default: 
    default: Guest Additions Version: 6.0.0 r127566
    default: VirtualBox Version: 7.2
==> default: Mounting shared folders...
    default: /raid0/dz13 => /vagrant
==> default: Running provisioner: shell...
    default: Running: inline script
    default: mke2fs 1.46.5 (30-Dec-2021)
    default: Creating filesystem with 2560 4k blocks and 2560 inodes
    default: 
    default: Allocating group tables: done
    default: Writing inode tables: done
    default: Creating journal (1024 blocks): done
    default: Writing superblocks and filesystem accounting information: done
    default: 
    default: mke2fs 1.46.5 (30-Dec-2021)
    default: Creating filesystem with 262144 4k blocks and 65536 inodes
    default: Filesystem UUID: d0d1265b-5a89-48b7-a0bf-cb2d013de777
    default: Superblock backups stored on blocks:
    default: 	32768, 98304, 163840, 229376
    default: 
    default: Allocating group tables: done
    default: Writing inode tables: done
    default: Creating journal (8192 blocks): done
    default: Writing superblocks and filesystem accounting information: done
    default: 
```
<img width="776" height="95" alt="vbs" src="https://github.com/user-attachments/assets/1f9f9d5f-574f-4775-aaf7-ae541a7d06f5" />

Память ВМ: 1024 МБ.
```bash
agrant@ubuntu-jammy:~$ free
               total        used        free      shared  buff/cache   available
Mem:          980116      179528      239088         968      561500      647812
Swap:              0           0           0
```
3 Диски ВМ
```bash
vagrant@ubuntu-jammy:~$ df -h | grep /mnt/disk
/dev/sdb        5.4M   24K  4.7M   1% /mnt/disk1
/dev/sdc        974M   24K  907M   1% /mnt/disk2

```
3 Проброс портов
```bash
padmin@Besm-M:/raid0/dz13$ vagrant port
The forwarded ports for the machine are listed below. Please note that
these values may differ from values configured in the Vagrantfile if the
provider supports automatic port collision detection and resolution.

    22 (guest) => 2222 (host)
    80 (guest) => 8080 (host)
```

5 Провижининг

Точки монтирования и файловая система
```bash
vagrant@ubuntu-jammy:~$ mount | grep /mnt/disk
/dev/sdb on /mnt/disk1 type ext4 (rw,relatime)
/dev/sdc on /mnt/disk2 type ext4 (rw,relatime)

```
Записи в fstab

```bash
vagrant@ubuntu-jammy:~$ cat /etc/fstab | grep /mnt/disk
/dev/sdb /mnt/disk1 ext4 defaults 0 2
/dev/sdc /mnt/disk2 ext4 defaults 0 2
```

Вагрант файл
```bash
padmin@Besm-M:/raid0/dz13$ cat Vagrantfile 
Vagrant.configure("2") do |config|
  # Используем любой доступный образ, например Ubuntu 22.04
  config.vm.box = "ubuntu/jammy64"

  # Настройка памяти ВМ: 1024 МБ
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
  end

  # Проброс порта 80 (гость) -> 8080 (хост)
  config.vm.network "forwarded_port", guest: 80, host: 8080

  # Добавление двух дисков по 1 ГБ каждый
  config.vm.disk :disk, size: "1GB", name: "disk1"
  config.vm.disk :disk, size: "1GB", name: "disk2"

  # Провижининг: форматирование, монтирование, fstab
  config.vm.provision "shell", inline: <<-SHELL
    # Определяем имена добавленных дисков (обычно /dev/sdb и /dev/sdc)
    DISK1="/dev/sdb"
    DISK2="/dev/sdc"

    # Форматируем в ext4 (если ещё не отформатированы)
    mkfs.ext4 -F $DISK1
    mkfs.ext4 -F $DISK2

    # Создаём точки монтирования
    mkdir -p /mnt/disk1 /mnt/disk2

    # Монтируем
    mount $DISK1 /mnt/disk1
    mount $DISK2 /mnt/disk2

    # Добавляем записи в /etc/fstab для автомонтирования
    echo "$DISK1 /mnt/disk1 ext4 defaults 0 2" >> /etc/fstab
    echo "$DISK2 /mnt/disk2 ext4 defaults 0 2" >> /etc/fstab
  SHELL
end

```

Скриншот вывода команды df -h с запущенной ВМ
<img width="1358" height="267" alt="df" src="https://github.com/user-attachments/assets/a48c27b0-8188-4cbc-ba03-c95d059ee2a3" />


Скриншот с хостовой машины вывода команды netstat -tulpn | grep 8080 с запущенной ВМ
<img width="1635" height="95" alt="netstat" src="https://github.com/user-attachments/assets/9be6125e-83d7-44a2-be73-1b685042795b" />

```bash
padmin@Besm-M:/raid0/dz13$ sudo netstat -tulpn | grep 8080
tcp        0      0 0.0.0.0:8080            0.0.0.0:*               LISTEN      12361/VBoxHeadless  
```

