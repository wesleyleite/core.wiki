The install process is very simple, in the Core director there is a 'requirements.txt' file it should be used to install all dependencies.

See below how to do.

```
  $ git clone https://github.com/wesleyleite/core.git
  $ cd core
  $ ls -l
  total 44
  -rw-r--r-- 1 wesley users   224 Fev 11 14:05 config.py
  -rw-r--r-- 1 wesley users   336 Fev 11 14:05 config.pyc
  drwxr-xr-x 9 wesley users  4096 Fev 11 13:11 core
  -rw-r--r-- 1 wesley users   431 Fev  2 19:42 core.py
  -rw-r--r-- 1 wesley users 18027 Fev  2 19:41 LICENSE
  -rw-r--r-- 1 wesley users  1219 Fev 11 15:47 README.md
  -rw-r--r-- 1 wesley users    70 Fev 11 14:18 requirements.txt

  $ sudo pip install -r requirements.txt
```

python-dev may be necessary.

