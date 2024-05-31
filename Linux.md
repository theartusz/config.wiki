# Linux admin
- check status for process
```
systemctl status puppet
```
- display log messages from processes
```
journalctl -u restic-backup --since 0:00
```
- clean terminal - equivalent to clean comand
```
ctrl + l
```
- delete entire line in terminal
```
ctrl + u
```
- delete world in terminal
```
ctrl + w
```
- count lines
```
wc -l
```
- add new user with "bad name"
```
sudo adduser --force-badname <username>
```
- after command above add the user to sudo group
```
sudo adduser <username> sudo
```
- change user
```
sudo -u <user> -s
```
- display disk usage in human format
```
df -h
```
- observe a process continously
```
watch -n 2 df -h
```
- check mountponts permissions
```
cat /proc/mounts
```
# GUI
- move window to different monitor
```
shift + superKey + arrow
```
- open apps grid
```
superKey + a
```
- take partial screenshot
```
shift + prntScr
```
- record Ubuntu desktop
```
shift + strl + alt + r
```

# kill process using specific port
- locate the PID which is using specific port
```
sudo lsof -t -i:<port number>
```
  t - show only PID, i - show only internet connections related process
- kill specific process
```
sudo kill -9 <PID>
```
  9 - kill forcefully
# terminator
- vertical split
```
ctrl + shift + e
```
- horizontal split
```
ctrl + shift + o
```
- close terminal
```
ctrl + shift + w
```
- move focus to tabs
```
alt + <arrow>
```