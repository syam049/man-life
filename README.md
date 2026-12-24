# man-life

UNIX literature emerges organically from UNIX culture.

This work is fiction. The commands shown herein are not executable.

Clone, Fork, and Pull Requests are welcome.

make love 💛

---

UNIX commands × Human life × Dark humor

*The manual for life is not installed anywhere.*

> This is a work of fiction.
> Running the commands in this book will not improve your life.
> Please be especially careful with `sudo`.

```bash
$ man life
No manual entry for life
```

Clone it. Fork it. Send a Pull Request.
Your life, compiled into UNIX commands.

```bash
git clone https://github.com/syam049/man-life.git
cd man-life
make love
make install
```

## Chapter 01: `whoami` — Finding Yourself

```bash
$ whoami
lonely_hacker

$ pwd
/home/lonely_hacker

$ echo $PATH
/usr/bin:/bin:/nowhere

$ man life
No manual entry for life
```

## Chapter 02: `ping` — First Love

```bash
$ finger alice
Login: alice
Status: online

$ write alice
I love you.
^C

$ ping alice
Request timed out.

$ grep "love" /var/log/life
No matches found.
```

## Chapter 03: `make love` — Marriage

```bash
$ ./configure --partner=alice
$ make love
$ make install

Installation completed.

$ uptime
15 years, 3 children, 2 cats

$ df -h /home
Disk full.
```

## Chapter 04: `chmod` — Trust and Betrayal

```bash
$ chmod 777 /home/heart
$ ls -l /home/heart
-rwxrwxrwx 1 lonely_hacker lonely_hacker 0 heart

$ chmod 600 /home/heart
$ ls -l /home/heart
-rw------- 1 lonely_hacker lonely_hacker 0 heart

# Too late.
# Copies already exist.
```

## Chapter 05: `cron` — The Daily Grind

```bash
$ crontab -l
0 6 * * 1-5  wake_up
0 9 * * 1-5  standup_meeting
0 23 * * 1-5 pretend_to_sleep
0 0 * * 0    remember_it_is_monday_soon

$ date
Monday

$ date
Monday

$ date
Monday
```

## Chapter 06: `kill -9` — The Breakup

```bash
$ ps aux | grep us
lonely_hacker  421  alice_and_me

$ kill -TERM 421
# ignored

$ kill -9 421
Process terminated.

$ ps aux | grep us
lonely_hacker  421  [alice_and_me] <defunct>
```

## Chapter 07: `rm -rf` — Family Breakdown

```bash
$ sudo make uninstall
Password:
Sorry, try again.

$ rm -rf /home/husband
rm: cannot remove 'memories': Permission denied

$ mv memories /dev/null
mv: cannot stat 'memories': No such file or directory

$ ls -la /home
drwxr-xr-x 2 lonely_hacker lonely_hacker memories
```

## Chapter 08: `fsck` — Repairing a Life

```bash
$ fsck /dev/life
/dev/life: recovering journal
Errors found. Fix? yes

$ ls /lost+found
old_photographs  unsent_letters  apologies_never_made

$ reboot
# Recommended, not required.
```

## Chapter 09: `shutdown` — Old Age

```bash
$ uptime
80 years, 4 months, 12 days

$ free -h
               total        used        free
Mem:            80Gi        79Gi       1.0Gi

$ shutdown +60 "Please save your work."
Broadcast message from root:
The system is going down in 60 minutes.

$ sync
$ sync
$ sync
```

## Chapter 10: `reboot` — A Second Life

```bash
$ reboot

login as: lonely_hacker

$ whoami
lonely_hacker

$ ./configure --with-less-regret
$ make love
$ make install

Installation completed.

$ echo "I miss you."
```

---

It does not run. It is a novel.

Fork this repository and write your own life in UNIX commands.
New chapters, rewrites, and life advice answered entirely in commands are welcome.
See [CONTRIBUTING.md](CONTRIBUTING.md).
