NOTES ON HOW TO COMPLETE BANDIT BASH FROM OTW

SPOILERS IF YOU DONT WANT THE ANSWERS CLOSE THIS PAGE


Sorted by <this level> --> <next level> page on OTW

Lv0

`cat readme`

opens the required file

Lv1

`cat ./-`

must cat for the specific file name

Lv2

`cat "spaces in this filename`

cat for the filename in quotes

Lv3

`cd inhere`

`find`

`cat <whatever you find>`

find gets hidden files while ls doesn't

Lv4

`cd inhere`

`file ./-file0*`

only returns readable files 

`cat <whatever you find>`

Lv5

`cd inhere`

`find . -type f -size 1033c ! -executable -exec file {} + | grep ASCII'

finds specified attributes of the file

`cat <whatever you find>`

Lv6

`cd ..` twice

goes to root of system

`find -group 'bandit6' -user 'bandit7' -size 33c | grep -v 'permission denied`

should find a file system that doesn't have 'permission denied'

`cat <that directory>`

Lv7

`cat data.txt | grep 'millionth'`

greps the data for the word "millionth"

Lv8

`cat data.txt | sort | uniq -c | grep '1 '`

sorts the data, removes all unique entries, and adds a number to the end of the line for the count of instances, then filters for only unique values (hence the value "1")

Lv9

`strings data.txt | grep "======"`

strings pulls only the human-readable characters, and grep for the specified characters

Lv10

`base64 --decode data.txt`

decodes data.txt from base64

Lv11

`cat data.txt | tr '[a-z]' '[n-za-m]' | tr '[A-Z]' '[N-ZA-M]'`

shifts lowercase and uppercase by 13 characters

LV12

`mkdir /tmp/random_dir`

`cd /tmp/random_dir`

`cp ~/data.txt .`

`mv data.txt data`

`xxd -r data > binary`

`mv binary binary.gz`

`gunzip binary.gz`

`bunzip2 binary`

`mv binary.out binary.gz`

`gunzip binary.gz`

`tar -xf binary`

`tar -xf data5.bin`

`bunzip2 data6.bin`

`tar -xf data6.bin.out`

`mv data8.bin data8.gz`

`gunzip data8.gz`

`cat data8`

Lv13

`ssh -i sshkey.private bandit14@localhost -p 2220`

`cat /etc/bandit_pass/bandit14`

Lv14

`netcat localhost 30000`

enter the previous passwd

Lv15

`openssl s_client -ign_eof -connect localhost:30001`

enter prev passwd

Lvl16

`nmap -p 31000-32000 -sV  localhost`

`openssl s_client -connect localhost:<host returned>`

enter prev passwd

`mkdir /tmp/thor`

`cd /tmp/thor`

`echo <insert all of private key here> > sshkey.private`

`chmod 600 sshkey.private`

`ssh -i ./sshkey.private bandit17@localhost -p 2220`


