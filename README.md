# Соответствие команд Linux Shell и PowerShell Windows

| Linux (Bash/Zsh) | PowerShell (Windows) | Описание |
|---|---|---|
| `ls` | `Get-ChildItem` (`gci`) | Список файлов и каталогов |
| `ls -la` | `Get-ChildItem -Force` | Список файлов, включая скрытые |
| `cd /path` | `Set-Location /path` (`cd`) | Смена текущего каталога |
| `pwd` | `Get-Location` (`pwd`) | Показать текущий каталог |
| `mkdir dir` | `New-Item -ItemType Directory dir` (`mkdir`) | Создание каталога |
| `rm file` | `Remove-Item file` (`rm`) | Удаление файла |
| `rm -rf dir` | `Remove-Item -Recurse -Force dir` | Удаление каталога рекурсивно |
| `cp src dst` | `Copy-Item src dst` (`cpi`) | Копирование файла/каталога |
| `mv src dst` | `Move-Item src dst` (`mi`) | Перемещение/переименование |
| `cat file` | `Get-Content file` (`gc`) | Показать содержимое файла |
| `touch file` | `New-Item file` | Создание пустого файла |
| `echo text` | `Write-Output text` | Вывод текста в консоль |
| `grep pattern file` | `Select-String -Pattern pattern file` | Поиск текста в файле |
| `find / -name file` | `Get-ChildItem -Recurse -Filter file` | Поиск файлов |
| `chmod 755 file` | *(нет прямого аналога)* | Изменение прав доступа |
| `chown user file` | *(нет прямого аналога)* | Смена владельца файла |
| `sudo cmd` | `Start-Process cmd -Verb RunAs` | Выполнение с правами администратора |
| `ps aux` | `Get-Process` (`gps`) | Список запущенных процессов |
| `kill PID` | `Stop-Process -Id PID` (`kill`) | Завершение процесса по PID |
| `top` | `Get-Process \| Sort-Object CPU -Descending` | Просмотр использования ресурсов системы |
| `df -h` | `Get-PSDrive` | Информация о дисках/разделах |
| `du -sh dir` | *(утилита через .NET)* | Размер каталога |
| `history` | `Get-History` | История выполненных команд |
| `man cmd` | `Get-Help cmd` | Справка по команде |
| `clear` | `Clear-Host` (`cls`) | Очистка экрана терминала |
| `which cmd` | `Get-Command cmd` | Показать путь к исполняемому файлу |
| `env` | `Get-ChildItem Env:` | Вывод переменных окружения |
| `export VAR=val` | `$env:VAR = "val"` | Установка переменной окружения |
| `alias ll='ls -l'` | `Set-Alias ll Get-ChildItem` | Создание алиаса |
| `tar -xzf f.tar.gz` | `Expand-Archive f.zip` | Распаковка архива |
| `curl url` | `Invoke-WebRequest url` (`iwr`) | Загрузка/запрос по URL |
| `wget url` | `Invoke-WebRequest url` | Загрузка файла по URL |
| `ping host` | `Test-Connection host` | Проверка сетевой доступности |
| `ip a` | `Get-NetIPAddress` | Просмотр IP-адресов |
| `ss -tlnp` | `Get-NetTCPConnection` | Просмотр открытых портов |
| `date` | `Get-Date` | Показать текущую дату/время |
| `sleep 5` | `Start-Sleep -Seconds 5` | Пауза в выполнении скрипта |
| `wc -l file` | `(Get-Content file).Count` | Подсчёт строк в файле |
| `head file` | `Get-Content file -TotalCount 10` | Первые строки файла |
| `tail file` | `Get-Content file -Tail 10` | Последние строки файла |
| `sort file` | `Sort-Object` | Сортировка строк |
| `uniq file` | `Get-Unique` | Удаление повторяющихся строк |
| `tee file` | `Tee-Object file` | Вывод и запись в файл |
| `chmod +x file` | *(нет прямого аналога)* | Сделать файл исполняемым |
| `lsblk` | `Get-Disk` | Список блочных устройств/дисков |
| `uname -a` | `Get-ComputerInfo` | Информация о системе |
| `>& /dev/null` | `> $null` | Подавление вывода |
| `\[[ $a -eq 1 \]\]` | `if ($a -eq 1)` | Условный оператор |
| `systemctl status svc` | `Get-Service svc` | Статус службы |
| `systemctl start svc` | `Start-Service svc` | Запуск службы |
| `systemctl stop svc` | `Stop-Service svc` | Остановка службы |
| `systemctl restart svc` | `Restart-Service svc` | Перезапуск службы |
| `systemctl enable svc` | `Set-Service svc -StartupType Automatic` | Автозапуск службы при загрузке |
| `systemctl disable svc` | `Set-Service svc -StartupType Disabled` | Отключить автозапуск службы |
| `systemctl list-units` | `Get-Service` | Список всех служб |
| `service svc status` | `Get-Service svc` | Статус службы (SysV) |
| `journalctl -u svc` | *(нет прямого аналога)* | Логи конкретной службы |
| `journalctl -f` | `Get-WinEvent -LogName System \| Select-Object -First 20` | Живой просмотр системного журнала |
| `journalctl -x` | `Get-WinEvent -LogName System -MaxEvents 50` | Последние записи системного журнала |
| `tail -f /var/log/syslog` | `Get-Content file -Wait` | Живой просмотр лог-файла |
| `less /var/log/nginx/error.log` | `Get-Content file` | Просмотр лог-файла |
| `dmesg` | `Get-WinEvent -LogName System` | Просмотр сообщений ядра/системы |
| `auth.log` | `Get-WinEvent -LogName Security` | Логи безопасности/аутентификации |
| `systemd-analyze blame` | `Get-EventLog -LogName System \| Sort-Object TimeGenerated` | Анализ времени загрузки/событий |
| `ssh user@host` | `ssh user@host` | Удалённое подключение по SSH |
| `scp file user@host:/path` | `scp file user@host:/path` | Копирование файла по SSH |
| `rsync -av src user@host:/path` | *(нет прямого аналога)* | Синхронизация файлов по SSH |
| `ssh-keygen` | *(нет прямого аналога)* | Генерация SSH-ключей |
| `ssh-copy-id user@host` | *(нет прямого аналога)* | Установка публичного SSH-ключа |
| `telnet host port` | `Test-NetConnection host -Port port` | Проверка доступности порта/подключение |
| `nslookup host` | `Resolve-DnsName host` | DNS-запрос |
| `traceroute host` | `Test-NetConnection host -TraceRoute` | Трассировка маршрута до хоста |
| `netstat -ano` | `Get-NetTCPConnection` / `netstat -ano` | Список активных соединений и портов |
| `wget -r host` | *(нет прямого аналога)* | Рекурсивное скачивание сайта (сохранение на диск) |
| *(нет прямого аналога)* | `mstsc` / `Start-Process mstsc` | Подключение к Windows по RDP |
| `xfreerdp /v:host /u:user` | `mstsc /v:host` | Подключение по RDP с указанием хоста/пользователя |
| *(нет прямого аналога)* | `Enter-PSSession -ComputerName host` | Интерактивная сессия PowerShell на удалённом хосте |
| *(нет прямого аналога)* | `Invoke-Command -ComputerName host -ScriptBlock { ... }` | Выполнение команд на удалённом хосте |
| `ssh user@host "cmd"` | `Invoke-Command -ComputerName host -ScriptBlock { cmd }` | Выполнение удалённой команды |
