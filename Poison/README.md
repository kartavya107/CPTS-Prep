# Poison - Medium Box

## Nmap Scan Results

```
$ sudo nmap -p- -T4 -sVC -oA nmap/poison -vvv 10.129.1.254
Starting Nmap 7.95 ( https://nmap.org ) at 2026-11-14 14:09 EST
NSE: Loaded 157 scripts for scanning.
NSE: Script Pre-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 14:09
Completed NSE at 14:09, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 14:09
Completed NSE at 14:09, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 14:09
Completed NSE at 14:09, 0.00s elapsed
Initiating Ping Scan at 14:09
Scanning 10.129.1.254 [4 ports]
Completed Ping Scan at 14:09, 0.05s elapsed (1 total hosts)
Initiating Parallel DNS resolution of 1 host. at 14:09
Completed Parallel DNS resolution of 1 host. at 14:09, 0.01s elapsed
DNS resolution of 1 IPs took 0.01s. Mode: Async [#: 1, OK: 0, NX: 1, DR: 0, SF: 0, TR: 1, CN: 0]
Initiating SYN Stealth Scan at 14:09
Scanning 10.129.1.254 [65535 ports]
Discovered open port 22/tcp on 10.129.1.254
Discovered open port 80/tcp on 10.129.1.254
Increasing send delay for 10.129.1.254 from 0 to 5 due to max_successful_tryno increase to 5
SYN Stealth Scan Timing: About 8.30% done; ETC: 14:15 (0:05:42 remaining)
SYN Stealth Scan Timing: About 16.38% done; ETC: 14:15 (0:05:11 remaining)
SYN Stealth Scan Timing: About 24.53% done; ETC: 14:15 (0:04:40 remaining)
SYN Stealth Scan Timing: About 32.50% done; ETC: 14:15 (0:04:11 remaining)
SYN Stealth Scan Timing: About 40.21% done; ETC: 14:15 (0:03:45 remaining)
SYN Stealth Scan Timing: About 47.92% done; ETC: 14:15 (0:03:17 remaining)
SYN Stealth Scan Timing: About 55.92% done; ETC: 14:15 (0:02:46 remaining)
SYN Stealth Scan Timing: About 63.85% done; ETC: 14:15 (0:02:16 remaining)
SYN Stealth Scan Timing: About 71.01% done; ETC: 14:15 (0:01:57 remaining)
Increasing send delay for 10.129.1.254 from 5 to 10 due to max_successful_tryno increase to 6
SYN Stealth Scan Timing: About 78.77% done; ETC: 14:16 (0:01:36 remaining)
SYN Stealth Scan Timing: About 84.65% done; ETC: 14:16 (0:01:13 remaining)
Warning: 10.129.1.254 giving up on port because retransmission cap hit (6).
SYN Stealth Scan Timing: About 90.13% done; ETC: 14:17 (0:00:48 remaining)
Completed SYN Stealth Scan at 14:17, 522.84s elapsed (65535 total ports)
Initiating Service scan at 14:17
Scanning 2 services on 10.129.1.254
Completed Service scan at 14:17, 6.07s elapsed (2 services on 1 host)
NSE: Script scanning 10.129.1.254.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 14:17
Completed NSE at 14:17, 1.55s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 14:17
Completed NSE at 14:17, 0.11s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 14:17
Completed NSE at 14:17, 0.00s elapsed
Nmap scan report for 10.129.1.254
Host is up, received reset ttl 63 (0.027s latency).
Scanned at 2026-11-14 14:09:04 EST for 530s
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 63 OpenSSH 7.2 (FreeBSD 20161230; protocol 2.0)
| ssh-hostkey:
|   2048 e3:3b:7d:3c:8f:4b:8c:f9:cd:7f:d2:3a:ce:2d:ff:bb (RSA)
| ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDFLpOCLU3rRUdNNbb5u5WlP+JKUpoYw4znHe0n4mRlv5sQ5kkkZSDNMqXtfWUFzevPaLaJboNBOAXjPwd1OV1wL2YFcGsTL5MOXgTeW4ixpxNBsnBj67mPSmQSaWcudPUmhqnT5VhKYLbPk43FsWqGkNhDtbuBVo9/BmN+GjN1v7w54PPtn8wDd7Zap3yStvwRxeq8E0nBE4odsfBhPPC01302RZzkiXymV73WqmI8MeF9W94giTBQS5swH6NgUe4/QV1tOjTct/uzidFx+8bbcwcQ1eUgK5DyRLaEhou7PRlZX6Pg5YgcuQUlYbGjgk6ycMJDuwb2D5mJkAzN4dih
|   256 4c:e8:c6:02:bd:fc:83:ff:c9:80:01:54:7d:22:81:72 (ECDSA)
| ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBKXh613KF4mJTcOxbIy/3mN/O/wAYht2Vt4m9PUoQBBSao16RI9B3VYod1HSbx3PYsPpKmqjcT7A/fHggPIzDYU=
|   256 0b:8f:d5:71:85:90:13:85:61:8b:eb:34:13:5f:94:3b (ED25519)
|_ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJrg2EBbG5D2maVLhDME5mZwrvlhTXrK7jiEI+MiZ+Am
80/tcp open  http    syn-ack ttl 63 Apache httpd 2.4.29 ((FreeBSD) PHP/5.6.32)
| http-methods:
|_  Supported Methods: GET HEAD POST OPTIONS
|_http-title: Site doesn't have a title (text/html; charset=UTF-8).
|_http-server-header: Apache/2.4.29 (FreeBSD) PHP/5.6.32
Service Info: OS: FreeBSD; CPE: cpe:/o:freebsd:freebsd

NSE: Script Post-scanning.
NSE: Starting runlevel 1 (of 3) scan.
Initiating NSE at 14:17
Completed NSE at 14:17, 0.00s elapsed
NSE: Starting runlevel 2 (of 3) scan.
Initiating NSE at 14:17
Completed NSE at 14:17, 0.00s elapsed
NSE: Starting runlevel 3 (of 3) scan.
Initiating NSE at 14:17
Completed NSE at 14:17, 0.00s elapsed
Read data files from: /usr/bin/../share/nmap
Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 530.95 seconds
           Raw packets sent: 69611 (3.063MB) | Rcvd: 227343 (42.035MB)
```

## Enumerating TCP Port 80

![](images/image.png)

Taking a first look at the web application, it said that the TCP Port 80 was hosting a temporary website to test local `.php` scripts. A couple of `.php` scripts were `ini.php`, `info.php`, `listfiles.php` & `phpinfo.php`. I decided to run a directory bruteforce scan using `FFUF` to try to discover some more local PHP scripts in the background while I take a look at those provided on the home page itself.

```
$ ffuf -u http://10.129.1.254/FUZZ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -ic -c -e .php,.txt

        /'___\  /'___\           /'___\
       /\ \__/ /\ \__/  __  __  /\ \__/
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/
         \ \_\   \ \_\  \ \____/  \ \_\
          \/_/    \/_/   \/___/    \/_/

       2.1.0-dev
________________________________________________

 :: Method           : GET
 :: URL              : http://10.129.1.254/FUZZ
 :: Wordlist         : FUZZ: /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
 :: Extensions       : .php .txt
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 40
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
________________________________________________

index.php               [Status: 200, Size: 289, Words: 21, Lines: 13, Duration: 399ms]
                        [Status: 200, Size: 289, Words: 21, Lines: 13, Duration: 14ms]
info.php                [Status: 200, Size: 157, Words: 19, Lines: 1, Duration: 19ms]
browse.php              [Status: 200, Size: 321, Words: 29, Lines: 5, Duration: 29ms]
                        [Status: 200, Size: 289, Words: 21, Lines: 13, Duration: 45ms]
phpinfo.php             [Status: 200, Size: 68203, Words: 3466, Lines: 715, Duration: 15ms]
ini.php                 [Status: 200, Size: 20456, Words: 8967, Lines: 984, Duration: 14ms]
:: Progress: [661641/661641] :: Job [1/1] :: 775 req/sec :: Duration: [0:05:54] :: Errors: 0 ::
```

### Executing `info.php`

![](images/image-1.png)

The `info.php` script revealed the OS information & the OS turned out to be `FreeBSD`. The version might be old & potentially vulnerable to a couple open source exploits. However, OS exploits (or Kernel exploits) should usually be tested in the end, when we can't find any other vulnerabilities.

### Executing `listfiles.php`

![](images/image-2.png)

The `listfiles.php` listed a couple of files in the web root directory, if I have to guess, out of which there was an interesting file named `pwdbackup.txt` which, judging by the name itself, should contain the backup of the passwords. It seemed like the file which I should pick as a starting point to gain initial foothold on the host. However, I kept going through all the remaining PHP scripts before I start trying to look into the file.

### Executing `phpinfo.php`

![](images/image-3.png)

The `phpinfo.php` revealed the PHP Version, which turned out to be `5.6.32`. Now that I have enumerated every PHP script present on the host, I decided to see if I can access the `pwdbackup.txt` file through the web service itself.

### Viewing the contents of `pwdbackup.txt`

![](images/image-4.png)

Surprisingly, I was able to view the contents of the `pwdbackup.txt` file. It said that the password is secure cause it's encoded at least 13 times. They are pretty convinced that nothing could go wrong here. Little do they know, its only encoded, & not encrypted. So, it's still easy to decode the content. Moving further, I decided to use [CyberChef.io](https://cyberchef.io/) to try to decode the password.

![](images/image-5.png)

After dragging & dropping the `From Base64` Recipe exactly 13 times, I was able to decode the password & it turned out to be `Charix!2#4%6&8(0`. However, I only got the password, not the username. So, I tried to guess that the password would be for the user `www-data`, since `www-data` is the user who generally handles all the web application stuff. I tried to SSH into the box using the set of credentials, i.e., `www-data:Charix!2#4%6&8(0`.

```
$ ssh www-data@10.129.1.254
(www-data@10.129.1.254) Password for www-data@Poison:
(www-data@10.129.1.254) Password for www-data@Poison:
```

Unfortunately, I wasn't able to SSH into the box by using the username as `www-data`. Which means, I would need to enumerate the box a little further in order to obtain the username which uses the password `Charix!2#4%6&8(0`. So, I decided to see if the host is vulnerable to `Local File Inclusion (LFI)`. I tried to see if I can view the contents of the file `/etc/passwd`, as it is readable by almost every user on the host & reveals information about what users are there on the host.

### Finding the Username by leveraging LFI

![](images/image-6.png)

Fortunately, I was able to view the contents of the `/etc/passwd` file by just changing the value of the parameter `file` to `/etc/passwd` & the file revealed that the host has a user named `charix`. I tried to see if I can login to the host using SSH with the user `charix` & the password `Charix!2#4%6&8(0`, which I think I wouldn't have any problem doing so.

```
$ ssh charix@10.129.1.254
(charix@10.129.1.254) Password for charix@Poison:
Last login: Mon Mar 19 16:38:00 2018 from 10.10.14.4
FreeBSD 11.1-RELEASE (GENERIC) #0 r321309: Fri Jul 21 02:08:28 UTC 2017

Welcome to FreeBSD!

Release Notes, Errata: https://www.FreeBSD.org/releases/
Security Advisories:   https://www.FreeBSD.org/security/
FreeBSD Handbook:      https://www.FreeBSD.org/handbook/
FreeBSD FAQ:           https://www.FreeBSD.org/faq/
Questions List: https://lists.FreeBSD.org/mailman/listinfo/freebsd-questions/
FreeBSD Forums:        https://forums.FreeBSD.org/

Documents installed with the system are in the /usr/local/share/doc/freebsd/
directory, or can be installed later with:  pkg install en-freebsd-doc
For other languages, replace "en" with a language code like de or fr.

Show the version of FreeBSD installed:  freebsd-version ; uname -a
Please include that output and any error messages when posting questions.
Introduction to manual pages:  man man
FreeBSD directory layout:      man hier

Edit /etc/motd to change this login announcement.
You can open up a new split-screen window in (n)vi with :N or :E and then
use ^w to switch between the two.
csh: The terminal database could not be opened.
csh: using dumb terminal settings.
charix@Poison:~ %
```

And I was able to get into the host as the user `charix` using the password I obtained by decoding the 13 times encoded password. So, I added the set of credentials to `creds.txt` file, for note taking purposes.

```
$ echo 'charix:Charix!2#4%6&8(0' > creds.txt
```

And I was able to obtain the user flag as well, which was located at `/home/charix/user.txt`.

```
charix@Poison:~ % ls
secret.zip      user.txt
charix@Poison:~ % wc -c user.txt
      33 user.txt
charix@Poison:~ % 
```

## Privilege Escalation

There was an interesting file available on the `/home/charix/` directory itself. I decided to transfer the file onto my virutal machine, by using the `base64`'s encoding functionality.

```
charix@Poison:~ % base64 secret.zip
base64: Command not found.
```

Unfortunately, the `base64` command was not available on the box. So, I decided to use the `scp` command to transfer the file onto my virtual machine, since I already have the credentials which I can use to login to the SSH service on the host.

```
$ scp charix@10.129.1.254:/home/charix/secret.zip ./secret.zip
(charix@10.129.1.254) Password for charix@Poison:
secret.zip                                                                                            100%  166     4.3KB/s   00:00
```

After successfully transferring the `secret.zip` file, I, for obvious reasons, tried to extract the contents of the zip file.

```
$ 7z x secret.zip 

7-Zip 25.01 (x64) : Copyright (c) 1999-2025 Igor Pavlov : 2025-08-03
 64-bit locale=en_US.UTF-8 Threads:128 OPEN_MAX:1024, ASM

Scanning the drive for archives:
1 file, 166 bytes (1 KiB)

Extracting archive: secret.zip
--
Path = secret.zip
Type = zip
Physical Size = 166

    
Enter password (will not be echoed):
```

Unfortunately, the zip file was password protected. So, I tried to use `JohnTheRipper` to extract the password hash & bruteforce attack to try to crack the password hash retrieved by the tool.

```
$ zip2john ./secret.zip > zip.hash
ver 2.0 secret.zip/secret PKZIP Encr: cmplen=20, decmplen=8, crc=77537827 ts=9827 cs=7753 type=0
$ john --wordlist=/usr/share/wordlists/rockyou.txt zip.hash 
Using default input encoding: UTF-8
Loaded 1 password hash (PKZIP [32/64])
Will run 16 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
0g 0:00:00:00 DONE (2026-11-14 15:04) 0g/s 17281Kp/s 17281Kc/s 17281KC/s (7MNegN77)..*7¡Vamos!
Session completed.
```

And I was able to successfully crack the zip's hash file & the password turned out to be `*7¡Vamos!`. Now, I proceeded with extracting the contents of the zip file.

```
$ unzip secret.zip 
Archive:  secret.zip
[secret.zip] secret password: 
password incorrect--reenter:
```

Turns out that isn't the password either. So, I tried the previous password to see if the user `charix` re-uses his password or not.

```
$ unzip secret.zip 
Archive:  secret.zip
[secret.zip] secret password: 
 extracting: secret
```

Turns out, he does. Now to figure out what type of a file is this `secret` file, cause it does not include any kind of extension at all.

```
$ file secret
secret: Non-ISO extended-ASCII text, with no line terminators
$ cat secret
[|Ֆz!
```

Turns out, the file includes some kind of gibberish which I can't figure out. So, I decided to go back to the SSH session & try to see what other services are running on the host. Since the host was a `FreeBSD` machine, I decided to use `sockstat` command to list out the listening ports on the host.

```
charix@Poison:~ % sockstat -l
USER     COMMAND    PID   FD PROTO  LOCAL ADDRESS         FOREIGN ADDRESS
www      httpd      1106  3  tcp6   *:80                  *:*
www      httpd      1106  4  tcp4   *:80                  *:*
www      httpd      1102  3  tcp6   *:80                  *:*
www      httpd      1102  4  tcp4   *:80                  *:*
www      httpd      1100  3  tcp6   *:80                  *:*
www      httpd      1100  4  tcp4   *:80                  *:*
www      httpd      1084  3  tcp6   *:80                  *:*
www      httpd      1084  4  tcp4   *:80                  *:*
www      httpd      1082  3  tcp6   *:80                  *:*
www      httpd      1082  4  tcp4   *:80                  *:*
www      httpd      1070  3  tcp6   *:80                  *:*
www      httpd      1070  4  tcp4   *:80                  *:*
www      httpd      1064  3  tcp6   *:80                  *:*
www      httpd      1064  4  tcp4   *:80                  *:*
www      httpd      1062  3  tcp6   *:80                  *:*
www      httpd      1062  4  tcp4   *:80                  *:*
www      httpd      1060  3  tcp6   *:80                  *:*
www      httpd      1060  4  tcp4   *:80                  *:*
www      httpd      853   3  tcp6   *:80                  *:*
www      httpd      853   4  tcp4   *:80                  *:*
root     sendmail   721   3  tcp4   127.0.0.1:25          *:*
root     httpd      704   3  tcp6   *:80                  *:*
root     httpd      704   4  tcp4   *:80                  *:*
root     sshd       699   3  tcp6   *:22                  *:*
root     sshd       699   4  tcp4   *:22                  *:*
root     Xvnc       608   0  stream /tmp/.X11-unix/X1
root     Xvnc       608   1  tcp4   127.0.0.1:5901        *:*
root     Xvnc       608   3  tcp4   127.0.0.1:5801        *:*
root     syslogd    469   4  dgram  /var/run/log
root     syslogd    469   5  dgram  /var/run/logpriv
root     syslogd    469   6  udp6   *:514                 *:*
root     syslogd    469   7  udp4   *:514                 *:*
root     devd       396   4  stream /var/run/devd.pipe
root     devd       396   5  seqpac /var/run/devd.seqpacket.pipe
```

There was 2 interesting ports on which the host was listening to, `TCP port 5901` & `TCP port 5801`. The service listed on these open ports was `Xvnc`. I quickly searched on google to see what this service is.

![](images/image-7.png)

Turns out, the `Xvnc` service is an `X server` providing `Virtual Network Computing (VNC)` service, which is a `Remote Desktop Protocol (RDP)` service. I searched which tool can be used to access the service.

![](images/image-8.png)

Turns out, I can use the tool `Remmina` in order to access the `Xvnc` service. However, I first needed to get access to these ports, since the host is listening on these ports only on localhost, i.e., `12.0.0.1`. I decided to use `Local Port Forwarding` within the SSH session.

```
$ ssh -L 5801:127.0.0.1:5801 -L 5901:127.0.0.1:5901 charix@10.129.1.254
(charix@10.129.1.254) Password for charix@Poison:
Last login: Sat Nov 14 20:53:10 2026 from 10.10.17.235
FreeBSD 11.1-RELEASE (GENERIC) #0 r321309: Fri Jul 21 02:08:28 UTC 2017

Welcome to FreeBSD!

Release Notes, Errata: https://www.FreeBSD.org/releases/
Security Advisories:   https://www.FreeBSD.org/security/
FreeBSD Handbook:      https://www.FreeBSD.org/handbook/
FreeBSD FAQ:           https://www.FreeBSD.org/faq/
Questions List: https://lists.FreeBSD.org/mailman/listinfo/freebsd-questions/
FreeBSD Forums:        https://forums.FreeBSD.org/

Documents installed with the system are in the /usr/local/share/doc/freebsd/
directory, or can be installed later with:  pkg install en-freebsd-doc
For other languages, replace "en" with a language code like de or fr.

Show the version of FreeBSD installed:  freebsd-version ; uname -a
Please include that output and any error messages when posting questions.
Introduction to manual pages:  man man
FreeBSD directory layout:      man hier

Edit /etc/motd to change this login announcement.
If you do not want to get beeps in X11 (X Windows), you can turn them off with

        xset b off
csh: The terminal database could not be opened.
csh: using dumb terminal settings.
charix@Poison:~ % 
```

```
$ ss -tlnp | grep '5801\|5901'
LISTEN 0      128        127.0.0.1:5901      0.0.0.0:*    users:(("ssh",pid=12129,fd=7))
LISTEN 0      128        127.0.0.1:5801      0.0.0.0:*    users:(("ssh",pid=12129,fd=5))
LISTEN 0      128            [::1]:5801         [::]:*    users:(("ssh",pid=12129,fd=4))
LISTEN 0      128            [::1]:5901         [::]:*    users:(("ssh",pid=12129,fd=6))
```

Now that I have access to these ports, I can finally use `remmina` to get into the `VNC` session on the host. However, I would still need to get a password in order to connect to the `Xvnc` service, which could be the password contained in the `secret` file. But it seemed like an encrypted password. So, I decided to google to find any github links that provides a way to decrypt the VNC password.

![](images/image-9.png)

I decided to go with the very first search output I found, which turned out to be [jeroennijhof's Github](https://github.com/jeroennijhof/vncpwd).

![](images/image-10.png)

```
$ cd vncpwd/
$ $ make
gcc -Wall -g -o vncpwd vncpwd.c d3des.c
$ ls
d3des.c  d3des.h  LICENSE  Makefile  README  vncpwd  vncpwd.c
$ $ ./vncpwd ../www/secret
Password: VNCP@$$!
```

And I was able to get the decrypted password for the VNC service, which turned out to be `VNCP@$$!`. Now, I went back to get into the VNC session using `remmina`.

```
$ remmina -c vnc://localhost:5901
remmina-Message: 16:22:22.899: Remmina does not log all output statements. Turn on more verbose output by using "G_MESSAGES_DEBUG=remmina" as an environment variable.
More info available on the Remmina wiki at:
https://gitlab.com/Remmina/Remmina/-/wikis/Usage/Remmina-debugging
Gtk-Message: 16:22:22.967: Failed to load module "colorreload-gtk-module"

(org.remmina.Remmina:15851): libayatana-appindicator-WARNING **: 16:22:22.970: libayatana-appindicator is deprecated. Please use libayatana-appindicator-glib in newly written code.

(org.remmina.Remmina:15851): Gdk-CRITICAL **: 16:22:23.243: gdk_window_thaw_toplevel_updates: assertion 'window->update_and_descendants_freeze_count > 0' failed
```

![](images/image-11.png)

And after entering the password `VNCP@$$!` in the VNC session, I was able to escalate my privileges to the `root` user.

![](images/image-12.png)

And I was able to obtain the root flag as well, which was located at `/root/root.txt`.

## Beyond Privesc

After I completed this box, I went to `IppSec`'s walkthrough of the box in which he used `Log Poisoning` attack in order to obtain a reverse shell on the box as the user running the web service, which turned out to be `www`. He mentioned in his walkthrough video that just `cat`ing out the contents of the `pwdbackup.txt` file wasn't the inteded solution of the box & the same can be confirmed by switching the view from `Adventure Mode` to `Guided Mode` on the box's page.

![](images/image-13.png)

So, I decided to perform the same `Log Poisoning Attack` that ippsec used in his walkthrough.

### Log Poisoning Attack

I found a github repo at [Github Repo](https://github.com/VVVI5HNU/LFI-RCE-log-poisoning) which explained the entire attack so that anyone can understand & replicate the attack. The steps that the user displayed were:

1) Capute a Request using a tool such as `BurpSuite`.
2) Apache access logs store the `User-Agent` value. Modify the `User-Agent` value.

![](images/image-15.png)

3) Open the LFI payload in the browser, e.g., `/var/log/apache2/access.log`.
4) Execute the Commands

![](images/image-14.png)

5) Observe Command Execution

After understanding the attack, I moved on to replicating the attack on my own. However, ippsec himself used the help of `PayloadAllTheThings` in order to execute the attack, which means that the attack is a bit complicated for an individual to carry out himself. So, I decided to use the help of `PayloadAllTheThings` as well after not being able to execute the attack on my own.

However, I tried doing the exact same thing that ippsec did in his walkthrough video, but I was unable to replicate what he did even though I was using the exact same approach for some reason. I think one of the potential reasons could be that he & I both used the `phpinfolfi.py` from the `PayloadAllTheThings` GitHub repository, but the timing of execution was a lot different from when he tried to execute it & when I tried to execute it. So, there must have been some altercations that need to be applied before executing the `phpinfolfi.py` in order to obtain the expected results, & at my current knowledge level, I do not qualify to alter the `phpinfolfi.py` in order to obtain the expected results.

However, I will definitely try to see how can I improve the `phpinfolfi.py` code to obtain what I want in the future.