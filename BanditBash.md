NOTES ON HOW TO COMPLETE BANDIT BASH FROM OTW

SPOILERS IF YOU DONT WANT THE ANSWERS CLOSE THIS PAGE



Lv0

`cat readme`

Lv1

`cat ./-`

Lv2

`cat "spaces in this filename`

Lv3

`cd inhere`

`find`

`cat <whatever you find>`

Lv4

`cd inhere`

`find -readable`

`cat <whatever you find>`

Lv5

`cd inhere`

`find -readable -size 1033c \! -executable`

`cat <whatever you find>`

Lv6

`cd ..` twice

`find -group 'bandit6' -user 'bandit7' -size 33c | grep -v 'permission denied`

should find a file system that doesn't have 'permission denied'

`cat <that directory>`

Lv7

`cat data.txt | grep 'millionth'`

Lv8

`
