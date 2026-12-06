# Linux Administration Challenge



## 1. Project Overview



This project demonstrates practical Linux system administration skills using a CentOS Stream 9 virtual machine running on Oracle VirtualBox through Vagrant.



The challenge covers file and directory management, user and group administration, Linux permissions, service management, process management, and basic network troubleshooting.



## 2. Project Objectives



The objectives of this project were to:



- Practise Linux file and directory management.

- Create and manage Linux users and groups.

- Configure directory permissions and access control.

- Install and manage Linux services using systemd.

- Identify, monitor, and terminate running processes.

- Understand basic Linux networking commands.

- Verify network connectivity.



## 3. Lab Environment



| Component | Configuration |

|---|---|

| Operating System | CentOS Stream 9 |

| Virtualisation | Oracle VirtualBox |

| VM Management | Vagrant |

| Shell | Bash |

| Web Server | Apache HTTP Server (httpd) |

| Working Directory | `/cloud` |



## 4. Implementation



### Phase 1: File and Directory Management



**Objective:** Create directories, generate files, rename, move, delete, and archive files.



Created the following directory structure:



```text

/cloud/

├── backups/

├── configs/

├── logs/

├── scripts/

└── users/

```



**Tasks performed:**



1. Created five subdirectories under `/cloud`.

2. Generated 50 log files inside `/cloud/logs`.

3. Renamed 10 files from `log1.txt`–`log10.txt` to `application1.log`–`application10.log`.

4. Moved 15 files (`log11.txt`–`log25.txt`) into `/cloud/backups`.

5. Deleted five files: log27.txt and log30.txt using the interactive deletion method, followed by log26.txt, log28.txt and log29.txt using the rm -f command.

6. Compressed the remaining 30 log files into an archive.



**Important commands:**



```bash

mkdir -p /cloud/{logs,scripts,configs,backups,users}



for i in {1..50}; do

touch "/cloud/logs/log$i.txt"

done



for i in {1..10}; do

mv "/cloud/logs/log$i.txt" "/cloud/logs/application$i.log"

done



for i in {11..25}; do

mv "/cloud/logs/log$i.txt" "/cloud/backups/"

done



rm -f /cloud/logs/log26.txt \\

  /cloud/logs/log28.txt \\

  /cloud/logs/log29.txt

```



The remaining files were archived using:



```bash

tar -czvf /cloud/backups/logs-archive.tar.gz -C /cloud logs

```



**Verification:**



- 10 files renamed.

- 15 files moved.

- 5 files deleted.

- 30 remaining files archived.

- Archive created successfully.



### Phase 2: User and Group Administration



**Objective:** Create developer accounts, establish group membership, configure administrative access, and enforce password changes at first login.



Created the `developers` group:



```bash

groupadd developers

```



Created four users:



```bash

useradd developer1

useradd developer2

useradd developer3

useradd developer4

```



Added all four users to the developers group:



```bash

usermod -aG developers developer1

usermod -aG developers developer2

usermod -aG developers developer3

usermod -aG developers developer4

```



Granted administrative group membership to developer1:



```bash

usermod -aG wheel developer1

```



Configured all four accounts to change their passwords at first login:



```bash

chage -d 0 developer1

chage -d 0 developer2

chage -d 0 developer3

chage -d 0 developer4

```



**Verification:**



```bash

getent group developers

id developer1

```



Developer1's sudo access was tested using:



```bash

su - developer1

sudo whoami

```



Expected output:



```text

root

```



The test was successful.



### Phase 3: Linux Permissions and Access Control



**Objective:** Configure access permissions for the project directories.



**1. Configurations directory**



Configured as read-only for normal users:



```bash

chmod 555 /cloud/configs

```



**2. Scripts directory**


Configured with 755 permissions. This allows the owner to read, write and execute within the directory, while group members and other users have read and execute access. Individual script files require their own executable permissions.



```bash

chmod 755 /cloud/scripts

```



**3. Backups directory**



Assigned ownership to root and the developers group:



```bash

chown root:developers /cloud/backups

chmod 770 /cloud/backups

```



This ensures that root and members of the developers group have access, while other users are denied access.



**Access verification:**



- Access tested successfully as developer2.

- Access denied successfully when tested as the `nobody` user.



### Phase 4: Service Management



**Objective:** Install and manage the Apache HTTP Server using systemd.



Installed or updated the Apache HTTP Server package using DNF:



```bash

dnf install httpd -y

```



Performed the following service operations:



| Operation | Command |

|---|---|

| Start | `systemctl start httpd` |

| Stop | `systemctl stop httpd` |

| Restart | `systemctl restart httpd` |

| Enable at boot | `systemctl enable httpd` |

| Disable at boot | `systemctl disable httpd` |



Enabling Apache configures it to start automatically during system boot, while disabling it removes that automatic startup configuration. Disabling the service does not necessarily stop an already running Apache process.




Verified service status:



```bash

systemctl status httpd

```



Verified automatic startup configuration:



```bash

systemctl is-enabled httpd

```



All five service-management operations were successfully demonstrated.



### Phase 5: Process Management



**Objective:** Start, identify, terminate, and manage Linux processes.



Started a background process:



```bash

sleep 500 &

```



Identified the process:



```bash

ps -ef | grep '[s]leep 500'

```



Terminated the process using its PID:



```bash

kill 35450

```



Verified termination:



```bash

ps -p 35450

```



Started another background process:



```bash

sleep 300 &

```



Listed background jobs:



```bash

jobs -l

```



Brought the process into the foreground:



```bash

fg %1

```



Used `Ctrl + C` to terminate the foreground process.



### Phase 6: Linux Networking



**Objective:** Identify network configuration details and test connectivity.



**1. IP address**



```bash

ip -br addr

```



Result:



```text

Interface: enp0s3

IPv4: 10.0.2.15/24

```



**2. Default gateway**



```bash

ip route

```



Result:



```text

10.0.2.2

```



**3. DNS server**



```bash

cat /etc/resolv.conf

```



Result:



```text

nameserver 192.168.100.1

```



**4. Hostname**



```bash

hostname

```



Result:



```text

centos.devops.in

```



**5. Internet connectivity**



```bash

ping -c 4 google.com

```



Result:



```text

4 packets transmitted, 4 received, 0% packet loss

```



This confirmed successful DNS resolution and network connectivity to Google.



## 5. Key Linux Commands Learned



| Command | Purpose |

|---|---|

| `mkdir` | Create directories |

| `touch` | Create empty files |

| `mv` | Move or rename files |

| `rm` | Remove files |

| `tar` | Archive and compress files |

| `useradd` | Create users |

| `groupadd` | Create groups |

| `usermod` | Modify user accounts |

| `passwd` | Change passwords |

| `chage` | Manage password ageing |

| `chmod` | Modify permissions |

| `chown` | Change ownership |

| `systemctl` | Manage system services |

| `ps` | Display running processes |

| `kill` | Send signals to processes |

| `jobs` | List shell background jobs |

| `fg` | Bring a background job to the foreground |

| `ip addr` | Display IP addresses |

| `ip route` | Display routing information |

| `ping` | Test network connectivity |



## 6. Key Lessons Learned



Through this practical exercise, I gained experience in:



- Managing Linux files and directories using command-line operations.

- Creating users and groups and assigning administrative privileges.

- Understanding Linux file permissions and group-based access control.

- Managing services using systemd.

- Understanding foreground and background processes.

- Identifying process IDs and terminating running processes.

- Identifying IP addresses, gateways, DNS servers, and hostnames.

- Troubleshooting basic network connectivity.



I also learned the importance of verifying each administrative operation rather than assuming that a command executed successfully.



## 7. Project Outcome



All six phases of the Linux Administration Challenge were completed successfully in the CentOS Stream 9 virtual machine.



The project provided practical exposure to essential Linux system administration tasks and strengthened my foundation for further learning in Cloud Engineering and DevOps.



---



**Project:** Linux Administration Challenge

**Platform:** CentOS Stream 9

**Repository:** linux-administration-challenge

**Author:** Afis Onabajo

