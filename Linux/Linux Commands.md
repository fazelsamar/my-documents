```bash
# bach to last directory
cd -
```

```bash
sudo apt install open-vm-tools # for vmware
```

```bash
mkdir a b c
# This make three dirs
mkdir 'a example' 'b example' 'c example'
mkdir a\ example b\ example c\ example

mkdir -p a/inside-a
# -p create whole dirs

mkdir first{1..5}
```

```bash
rmdir a

rmdir a/b/c/ a/b/ a/ && rmdir -p a/b/c/ # ==
# -p delete whole dirs
```

```bash
touch a.txt b.txt c.txt
```

```bash
cat sample.txt

cat -n sample.txt
# With line number

cat -b sample.txt
# Ignore line breaks

cat << EOF
# End of file
```

```bash
less a.txt # shows full text page by page

head a.txt # shows 10 first lines
tail a.txt # shows 10 last lines
tail -n 5 -f a.txt # shows 5 last lines and follow
tail -f /var/log/nginx/*.log # follow
```

```bash
cat a.txt | grep salam # findes all salam in the file
cat a.txt | grep -i sAlaM # findes all salam in any format in the file
```

```bash
sed -i 's/salam/salam2/g' a.txt # replace salam with salam2 in the file
```

```bash
rm -rf a
```

![](https://quera.org/qbox/view/jyuNVpDqug/stream.png)

```bash
wefwef 2 >> log.txt
# Only Error(stderr)

echo "hi" &>> log.txt
# Both error and stdout
```

```jsx
>>>which python3
/usr/bin/python3
```

```bash
>>>man cat
# help options
```

```bash
cat testfile | cut -f6 -d" "
# هر خط رو با فاصله جدا می کنه و ششمین ستون هر خط رو بر می گردونه
```

```bash
find / --name "a*.so" 2>/dev/null
# میاد تو روت دنبال فایلایی میگرده که با آ شروع و با اون یکی تموم میشن و بعد 
# ارورهاشو بریزه دور
```

```bash
file a.txt
file -b a.txt # only neccesery information
```

```bash
du # disk usage
du -h # --human-readable
du -sh # --summarize
du -a # --all
du -c # --total
du -h --time

du -sh ./my-folder # real size of that folder
```

```bash
df -h # size of each partition and int location
df -ih # for inodes
```

```bash
lsblk # list of block disk
```

```bash
ncdu / # Gui for file size
```

```bash
fdisk # for disk partitioning /Dangrous command
mkfs # for formatting a disk or maybe partition
```

```bash
mount # mount a dick partition to a directory
```

```bash
ls -alh
```

```bash
blkid # list of disks and its uuids
sudo nano /etc/fstab # shows each partiotion mounted to what disk with uuid
```

---

```bash
ctrl + z ==> suspend
ctrl + c ==> kill
```

# Processes

```bash
# proccess
sleep 10000 & # send the command to background
jobs # see all background jobs
bg
fg # the background jobs comes to foreground
top # all alive proccess
htop # more intractive
```

```bash
ps -aux # all proccess
ps -aux | grep terminator
ps -aux | grep docker
```

```bash
pidof nginx # list of nginx pids of its workers
kill -9 52180 # kill instantly that process, there are more options to killign
pidof nginx | xargs kill -9
```

```bash
sudo iotop # io chart
```

# Package Manager

```bash
sudo apt autoremove
ls /etc/apt
cat /etc/apt/sources.list
ls /etc/apt/sources.list.d
apt-key list
```

# Systemd

```bash
journalctl -xefu nginx # following log
sudo systemctl restart nginx
sudo systemctl edit nginx
sudo systemctl mask nginx
sudo systemctl unmask nginx
```

# SSH

```bash
ssh-keygen -t rsa # create ssh
```

---

```bash
watch ls -alh . # every 2 sec runs that code
which docker
whereis docker # where docker files are
whatis docker
```

```bash
uname -a # info about server
lsb_release -a
```

# get the bash

```bash
readlink /bin/sh
echo $SHELL
```

# get detail about os

```bash
uname
uname -a
```

# get type commands(is builtin?)

```bash
type ls
type type
type unmae
```

# get bash vaerion

```bash
bash --version # get lateast bash that installed
echo $BASH_VERIOSN # get current bash version
```

# history

```bash
echo $HISTFILE
history
echo $HISTSIZE
```

```bash
echo $EDITOR # get default editor
echo $HOME
echo $PS1
echo $PWD
echo $SHLVL # shell level
echo $PATH
```

# Vars

```bash
set
env
export
unset name # delete var
```

```bash
man -k python # witch commands has python in its name or manual
man -S 5 passwd
```

```bash
history
!! # run the last command in history
!144 # run the 144th item in history
```

```bash
^s # save in the same file
^O # asks where to save
^ -> ctrl
M -> modifier(Win->Alt, mac->option)

^f -> saerch; M-W (Alt+W) -> next finded serach
```

# Vim

```bash
esc -> leave the inserting mode
i -> inserting mode
shift + i -> insert mode from begening of line

gg -> begeing of file
G(Shift + g) -> end of file
22 + G -> go to line 22
w -> next word
e -> end of word
b -> back word

^(shift + 6) -> begine of line
$(shift + 4) -> end of line

yy -> copy
p -> paste
P -> paste before
o -> new line
shift + o -> new line before 
ctrl + f -> one page down
ctrl + b -> one page up
ctrl + (d or u) -> move half page
ctrl + (e or y) -> scroll page

/hi -> search for hi ((after enter)n for next ;and shift + n for before)
?hi -> // n for before;and shift + n for next
```

```bash
a -> append from next char
A -> append from last of the line
dd -> delte line
dw -> delte the next word with its all whitespaces after
db -> delete the before word
dw -> delte the next word

d + ^
d + $

yw
ye
u -> undo
ctrl + r -> redo
x - >delete single char

di( or di) -> delte inside ()
```

```bash
:!ls -> run pash
:r!ls -> read and print command into cursor

:r!date # writes the resulat in text erea

:x # save and quit
:set nu # set linenumbers
```

```bash
batcat test.txt
```

```bash
paste 1.txt 2.txt
```

```bash
od 1.txt # convert to octal
```

```bash
split -l 10 text.txt splited_ # split one into 10 file that names are like splited_aa, splited_ab, ...
```

```bash
sort -n a.txt
```

```bash
nl a.txt # like cat but with line number
```

```bash
wc test.tx # word count
```

```bash
cut
```

```bash
sort a.txt | uniq 
```

```bash
md5sum a.txt
sha256sum a.txt # there are more of sha (shaXsum)
```

```bash
cat < 1.txt > 2.txt # write 1.txt into 2.txt
cat a > b 2> &1 # 
```

```bash
> a.txt # empty the file
```