### Volatile Memory 

* Non-persistent

* Requires power to maintain the stored information; it retains its contents while powered on but when     the power is interrupted, the stored data is immediately lost
  * RAM

### Non-Volatile Memory

* Persistent
* Does not require a continuous power supply to retain the data stored in a computing device
  * HDD
  * USB

* Data that has not been stored on disk yet is present in memory
* Files that have been deleted or modified can be scraped from RAM and used as evidence or for timelining an attack
* Examples: 
  * Bash history is written to .bash_history once the terminal session is terminated, however each command that has been ran during the current terminal session resides in RAM and can be viewed using the bash plugin
  * If the ~/.bash_history has been deleted, using the same method as above we can still retrieve all commands executed
  * Logs that have been deleted or modified can be read and scraped from memory using the mfind mcat & mls plugins

Memory Analysis
* Analyzing a system’s RAM to determine information about running programs, the operating system, and the overall state of a computer

Order of Volatility 

1. CPU registers, cache 
2. Routing table, ARP cache, process table, kernel stats, memory
3. Temporary file systems (Temp folder)
4. Disk 
5. Remote logging and monitoring data
6. Physical configuration, network topology
7. Archival media - backups

#### Volatility
* Memory Analysis framework
* Volatility provides cross-platform solutions on Windows, Mac OSX, and Linux
* Each operating system has its own memory acquisition tool called Persistent Memory (pmem)
  * Linpmem
  * Winpmem
  * OSXpmem

