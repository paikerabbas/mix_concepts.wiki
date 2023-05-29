Let's play with some commands on terminal.


### Root directory (/)

cd / --> move to root directory (/)


```terminal 
paikerabbas@Paikers-MBP / $ pwd
/
paikerabbas@Paikers-MBP / $ ls -l
total 9
drwxrwxr-x  25 root  admin   800 May 23 14:59 Applications
drwxr-xr-x  66 root  wheel  2112 Jan 17 10:50 Library
drwxr-xr-x@  9 root  wheel   288 Jan  1  2020 System
drwxr-xr-x   5 root  admin   160 Dec  1 09:50 Users
drwxr-xr-x   3 root  wheel    96 May  7 21:51 Volumes
drwxr-xr-x@ 38 root  wheel  1216 Jan  1  2020 bin
drwxrwxr-t   2 root  admin    64 Jan  1  2020 cores
dr-xr-xr-x   3 root  wheel  4553 May  7 21:51 dev
lrwxr-xr-x@  1 root  wheel    11 Jan  1  2020 etc -> private/etc
lrwxr-xr-x   1 root  wheel    25 May  7 21:51 home -> /System/Volumes/Data/home
drwxr-xr-x   2 root  wheel    64 Jan  1  2020 opt
drwxr-xr-x   6 root  wheel   192 Jan  1  2020 private
drwxr-xr-x@ 65 root  wheel  2080 Jan  1  2020 sbin
lrwxr-xr-x@  1 root  wheel    11 Jan  1  2020 tmp -> private/tmp
drwxr-xr-x@ 11 root  wheel   352 Jan  1  2020 usr
lrwxr-xr-x@  1 root  wheel    11 Jan  1  2020 var -> private/var
```

### User's Directory (/Users)

users decretory --> (/Users)

```
paikerabbas@Paikers-MBP Users $ pwd
/Users
paikerabbas@Paikers-MBP Users $ ls -l
total 0
drwxrwxrwt   4 root         wheel   128 May  7 21:49 Shared
drwxr-xr-x+ 56 paikerabbas  staff  1792 May 26 12:16 paikerabbas
```

### Home Directory (~)

cd --> move to Home directory.

```
paikerabbas@Paikers-MBP ~ $ pwd
/Users/paikerabbas
paikerabbas@Paikers-MBP ~ $ ls -l
total 160
drwx------@  3 paikerabbas  staff     96 Dec 21 17:26 Applications
drwx------+  8 paikerabbas  staff    256 May 27 15:57 Desktop
drwx------+ 54 paikerabbas  staff   1728 May 27 15:58 Documents
drwx------@ 98 paikerabbas  staff   3136 May 27 23:42 Downloads
drwx------@ 70 paikerabbas  staff   2240 May  7 20:34 Library
drwx------   6 paikerabbas  staff    192 May 23 08:22 Movies
drwx------+  5 paikerabbas  staff    160 May  5 13:27 Music
drwx------+  4 paikerabbas  staff    128 Dec  1 10:59 Pictures
drwxr-xr-x+  4 paikerabbas  staff    128 Dec  1 09:50 Public
```

> $ means bash shell
> % means z shell

### Shell
Shell is a tool/software which lets you execute commands to perform operations in the Kernel.

![image](https://github.com/paikerabbas/mix_concepts/assets/58086987/640e1259-0eda-40ab-8296-f05e68980c5c)

bash (Bash-Shell)\
zsh (Z-Shell)

Finder window
Option + Command + Spacebar

Spotlight Search 
Command + Spacebar

Type "terminal" in searchbox box and open it.

**When you start terminal you are in home directory. (~)**
```
paikerabbas@Paikers-MBP ~ $ pwd
/Users/paikerabbas
```

### Clear terminal (clear)

To clear the screen use the clear command as below
```
paikerabbas@Paikers-MBP ~ % clear
paikerabbas@Paikers-MBP ~ %
```

but nothing is lost. You can scroll and see all the typed commands above.

Another alternate shortcut to clear the screen.
```
Command + k
```

### Move between directories/ Change Directory (cd)

Navigate to root directory (/) from anywhere type below command
```
cd /
```

Navigate to Users directory (/Users) from anywhere type below command
```
cd /Us (press tab, and autocompletion feature will complete as below)
cd /Users/
```

Absolute path (It starts with /Users)
```
/Users/paikerabbas/personal/testdir
/Users/paikerabbas/personal/testdi2
```

if you are anywhere in the path you need to write this absolute path and you will move to this directory.
```
/Users/paikerabbas/personal/testdi2
```

Relative path

from the home dir type below (relative path)
```
cd personal/testdir
```

Now change directory to testdir2, use the relative path as below.
```
cd ../../testdir2
```

> touch command
touch is used to change file access and modification times. If file is not exists, then it creates one.

```
touch index.html
```

You can create many files in the single command.
```
touch index.html style.csss scriipt.js
```

modify file inside a directory
```
touch path/insedx.ihtml
```

(how to change the existing file name and extension)(with mv command)

To create a directory
```
mkdir web-dev (creates a directory in the current directory)
```

To create directory inside another directory
```
mkdir path/test-dir
```

Create file with space in name like below.
```
mkdir dirof paiker
```

But this will create two files named "dirof" and "paiker".
So use the back slash like below.
```
mkdir dirof\ paiker
```

Remove a file 
```
rm index.html
```

Remove multiple files
```
rm index.html style.css
```

Remove directory 
```
rmdir dir_name
```

Remove multiple directories 
```
rmdir space with\ space
```

rm -r path (-r is dangerous flag)

rmdir works if that is empty or doesn't contain any dire or file

Note :- if the file is deleted by rm command it can not be reverted.

Note:- what is ru in zip 

Copy 
```
cp web-dev/index.html /tmp
cp web-dev/index.html ./
```

Copy all the contents of directory.
```
cp -r web-dev ~
(r is used for the recursive )
```
This will move all files and folders inside home directory.

```
mv ../web-dev ./testdir (no need of -r flag)
```

cd testdir
rm -r web-dev

Move and Rename
```
mv index.html index2.html (rename)
mv index2.html web-dev (move)
```

Rename a folder (even it has files)
```
mv test_dir testdirnewname
```

TODO
understand the rebase vs merge

## JavaScript

```javascript
function greet() {
    console.log("Hello, World!");
}

greet();

