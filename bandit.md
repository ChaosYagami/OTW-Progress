# Bandit Challenges

## Level 0
### Solution
1. sshpass -p bandit0 ssh -p 2220 bandit0@bandit.labs.overthewire.org
2. ls
3. cat readme
4. exit


## Level 1
### Solution
1. ssh -p 2220 bandit1@bandit.labs.overthewire.org
2. ls
3. cat < -
4. exit


## Level 2
### Solution
1. ssh -p 2220 bandit2@bandit.labs.overthewire.org
2. ls
3. cat < "--spaces in this filename--"
4. exit


## Level 3
### Solution
1. ssh -p 2220 bandit3@bandit.labs.overthewire.org
2. cd inhere
3. ls -lah
4. cat "...Hiding-From-You"
5. exit

## Level 4
### Solution
1. ssh -p 2220 bandit4@bandit.labs.overthewire.org
2. cd inhere
3. file ./* 
4. cat < -file07
5. exit

## Level 5
### Solution
1. ssh -p 2220 bandit5@bandit.labs.overthewire.org
2. cd inhere
3. find -type f -size 1033c -exec cat {} +
4. exit


## Level 6
### Solution
1. ssh -p 2220 bandit6@bandit.labs.overthewire.org
2. find / -type f -group bandit6 -user bandit7 -size 33c -exec cat {} +
3. exit

## Level 7
### Solution
1. ssh -p 2220 bandit7@bandit.labs.overthewire.org
2. cat data.txt | grep -i "millionth"
3. exit


## Level 8
### Solution
1. ssh -p 2220 bandit8@bandit.labs.overthewire.org
2. sort data.txt | uniq -u
3. exit


## Level 9
### Solution
1. ssh -p 2220 bandit9@bandit.labs.overthewire.org
2. strings data.txt | grep -i "====="
3. exit


## Level 10
### Solution
1. ssh -p 2220 bandit10@bandit.labs.overthewire.org
2. base64 -d data.txt


## Level 11
### Solution
1. ssh -p 2220 bandit11@bandit.labs.overthewire.org
2. cat data.txt | tr "A-Za-z" "N-ZA-Mn-za-m"
3. exit


## Level 12
### Solution
1. ssh -p 2220 bandit12@bandit.labs.overthewire.org
2. mkdir /tmp/chaos_yagami/
3. mv data.txt /tmp/chaos_yagami/data.txt
4. cd /tmp/chaos_yagami/
5. xxd -r data.txt > new.txt
6. file new.txt
7. mv new.txt new.gz
8. gzip -d new.gz && file new
9. mv new new.bz2
10. bunzip2 -d new.bz2 && file new
11. mv new new.gz
12. gzip -d new.gz
13. file new
14. mv new new.tar
15. tar -xf new.tar
16. file data5.bin
17. mv data5.bin data5.tar
18. tar -xf data5.tar
19. file data6.bin
20. mv data6.bin data6.bz2
21. bzip2 -d data6.bz2
22. file data6
23. mv data6 data6.tar
24. tar -xf data6.tar
25. file data8.bin
26. mv data8.bin data8.gz
27. gzip -d data8.gz
28. cat data8
29. cd /tmp/
30. rm -rf /tmp/chaos_yagami/
31. exit


## Level 13
### Solution
1. ssh -p 2220 bandit13@bandit.labs.overthewire.org
2. Copy the SSH Key into your local machine
3. exit
4. chmod 600 sshkey.private (SSH Key can now be read only by you)
5. ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
6. cat /etc/bandit_pass/bandit14
7. exit


## Level 14
### Solution
1. ssh -p 2220 bandit14@bandit.labs.overthewire.org
2. nc localhost 30000
3. Enter the password
4. exit


## Level 15
### Solution
1. ssh -p 2220 bandit15@bandit.labs.overthewire.org
2. openssl s_client -connect localhost:30001
3. Enter the current level password
4. exit


## Level 16
### Solution
1. ssh -p 2220 bandit16@bandit.labs.overthewire.org
2. nmap -sV -p 31000-32000 localhost
3. ncat --ssl localhost 31790
4. Enter the password
5. exit


## Level 17
### Solution
1. ssh -i sshkey.private -p 2220 bandit17@bandit.labs.overthewire.org
2. diff passwords.new passwords.old
3. exit


## Level 18
### Solution
1. ssh -p 2220 bandit18@bandit.labs.overthewire.org "cat readme"


## Level 19
### Solution
1. ssh -p 2220 bandit19@bandit.labs.overthewire.org
2. ./bandit20-do cat /etc/bandit_pass/bandit20
3. exit


## Level 20
### Solution
1. ssh -p 2220 bandit20@bandit.labs.overthewire.org
2. cat /etc/bandit_pass/bandit20 | nc -lvp 1234
3. ./suconnect 1234
4. exit


## Level 21
### Solution
1. ssh -p 2220 bandit21@bandit.labs.overthewire.org
2. cat /etc/cron.d/cronjob_bandit22
3. cat /usr/bin/cronjob_bandit22.sh
4. sleep 60 && echo "Read Temp"
5. cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
6. exit


## Level 22
### Solution
1. ssh -p 2220 bandit22@bandit.labs.overthewire.org
2. cat /etc/cron.d/cronjob_bandit23
3. cat /usr/bin/cronjob_bandit23.sh
4. echo I am user bandit23 | md5sum | cut -d ' ' -f 1
5. sleep 60 && cat /tmp/8ca319486bfbbc3663ea0fbe81326349
6. exit


## Level 23
### Solution
1. ssh -p 2220 bandit23@bandit.labs.overthewire.org
2. mkdir -p /tmp/yagami
3. cd /tmp/yagami/
4. nano script.sh
   #!/bin/bash
   cat /etc/bandit_pass/bandit24 > /tmp/yagami/pass.txt
5. chmod +x script.sh && chmod 777 /tmp/yagami
6. cp script.sh /var/spool/bandit24/foo/
7. sleep 60
8. cat /tmp/yagami/pass.txt
9. exit


## Level 24
### Solution
1. ssh -p 2220 bandit24@bandit.labs.overthewire.org
2. for i in {0000..9999}; do echo "<bandit24-pass> $i"; done | nc localhost 30002
3. exit


## Level 25
### Solution
1. ssh -p 2220 bandit25@bandit.labs.overthewire.org
2. ssh -i sshkey.private bandit26@bandit.labs.overthewire.org 
3. Shrink your terminal window
4. Press v
5. :e /etc/bandit_pass/bandit26


## Level 26
### Solution
1. ssh -i sshkey.private bandit26@bandit.labs.overthewire.org 
2. Shrink your terminal window
3. Press v
4. :set shell=/bin/bash/
5. :shell
6. ./bandit27-do cat /etc/bandit_pass/bandit27
7. exit


## Level 27
### Solution
1. git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
2. cd repo
3. cat README
4. cd ..
5. rm -rf repo


## Level 28
### Solution
1. git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
2. cd repo
3. git log
4. git show df10da19c2625f7c59e071e16030bd587d8c409d
5. cd ..
6. rm -rf repo


## Level 29
### Solution
1. git clone ssh://bandit29-git@bandit.labs.overthewire.org:2220/home/bandit29-git/repo
2. cd repo
3. git branch -a
4. git checkout dev
5. cat README.md
6. cd ..
7. rm -rf repo


## Level 30
### Solution
1. git clone ssh://bandit30-git@bandit.labs.overthewire.org:2220/home/bandit30-git/repo
2. cd repo
3. git tag
4. git show secret
5. cd ..
6. rm -rf repo


## Level 31
### Solution
1. git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo
2. cd repo
3. cat README.md
4. nvim key.txt
5. git add -f .
6. git commit -m "May I come in?"
7. git push
8. cd ..
9. rm -rf repo


## Level 32
### Solution
1. ssh -p 2220 bandit32@bandit.labs.overthewire.org
2. $0
3. cat /etc/bandit_pass/bandit33


## Level 33
### Solution
1. ssh -p 2220 bandit33@bandit.labs.overthewire.org
2. Final level — no next password.
