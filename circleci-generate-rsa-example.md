```
ssh-keygen -t rsa -b 4096 -C "deploy@mbmtest"
Generating public/private rsa key pair.
Enter file in which to save the key (/home/deploy/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/deploy/.ssh/id_rsa.
Your public key has been saved in /home/deploy/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:Pf2VpI0+KsAF/pOt1vZOfZ3nV/8hN0XlrzX3NJwoWpM deploy@mbmtest
The key's randomart image is:
+---[RSA 4096]----+
|                .|
|       .       ..|
|      . .      .o|
|       . o .. B.+|
|      . S =E.+ BB|
|       o +oo+..=X|
|        ..+  =o*B|
|         + oo +.B|
|        . o.oo  =|
+----[SHA256]-----+
deploy@mbmtest:~$ cat ~/.ssh/id_rsa.pub > ~/.ssh/authorized_keys
deploy@mbmtest:~$ ssh-keygen -E md5 -lf ~/.ssh/id_rsa
```