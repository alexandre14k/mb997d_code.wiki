The app sources depend on ext/stm32 resources.<br>
Updating is done this way:<br>
```bash
b -- manage build
d -- manage board
s -- manage ext
m -- show the menu
x -- exit
run> s
# arch f4xx
u -- update stm32 folder
c -- clean stm32 folder
a -- archive stm32 folder
m -- show the menu
x -- exit
ext> u 
path is "ext/stm32/hal"
Clonage dans 'stm32/hal'...
remote: Enumerating objects: 1555, done.
remote: Counting objects: 100% (577/577), done.
remote: Compressing objects: 100% (188/188), done.
remote: Total 1555 (delta 483), reused 403 (delta 389), pack-reused 978 (from 2)
Réception d'objets: 100% (1555/1555), 3.44 Mio | 1.91 Mio/s, fait.
Résolution des deltas: 100% (1138/1138), fait.
path is "ext/stm32/cmsis_device"
Clonage dans 'stm32/cmsis_device'...
remote: Enumerating objects: 619, done.
remote: Counting objects: 100% (253/253), done.
remote: Compressing objects: 100% (52/52), done.
remote: Total 619 (delta 235), reused 209 (delta 199), pack-reused 366 (from 1)
Réception d'objets: 100% (619/619), 2.14 Mio | 2.65 Mio/s, fait.
Résolution des deltas: 100% (508/508), fait.
path is "ext/stm32/cmsis_core"
Clonage dans 'stm32/cmsis_core'...
remote: Enumerating objects: 438, done.
remote: Counting objects: 100% (438/438), done.
remote: Compressing objects: 100% (310/310), done.
remote: Total 438 (delta 10), reused 365 (delta 7), pack-reused 0 (from 0)
Réception d'objets: 100% (438/438), 109.22 Kio | 2.02 Mio/s, fait.
Résolution des deltas: 100% (10/10), fait.
remote: Enumerating objects: 9, done.
remote: Counting objects: 100% (9/9), done.
remote: Compressing objects: 100% (9/9), done.
remote: Total 9 (delta 0), reused 4 (delta 0), pack-reused 0 (from 0)
Réception d'objets: 100% (9/9), 1.38 Mio | 3.88 Mio/s, fait.
remote: Enumerating objects: 31, done.
remote: Counting objects: 100% (31/31), done.
remote: Compressing objects: 100% (14/14), done.
remote: Total 31 (delta 22), reused 20 (delta 17), pack-reused 0 (from 0)
Réception d'objets: 100% (31/31), 105.65 Kio | 2.40 Mio/s, fait.
Résolution des deltas: 100% (22/22), fait.

```
Thus the sub-folders of stm32 get populated:<br>

![Screenshot](https://github.com/alexandre14k/mb997d_code/blob/main/doc/screenshot-ext-tree.png)