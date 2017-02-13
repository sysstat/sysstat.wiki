## Welcome to the sysstat's Frequently Asked Questions!

### Table of contents

**General questions**

Q: When I compile sysstat, it fails with the following message: `make: msgfmt: Command not found`  
Q: When I try to compile sysstat, it fails and says it cannot find some include files.  
Q: I don't understand why sysstat displays the time sometimes as `HH:MM:SS` and sometimes as `HH:MM:SS AM/PM`...

**Questions related to sar, sadc and sadf**

Q: The sar command complains with the following message: `Invalid system activity file: ...`  
Q: The sar command complains with the following message: `Cannot append data to that file (...)`  
Q: The sar command complains with the following message: `Inconsistent input data`  
Q: I get the following error message when I try to run sar: `Cannot open /var/log/sa/sa30: No such file or directory`  
Q: Are sar daily data files fully compatible with Sun Solaris format sar files?  
Q. I have some trouble running sar on my SMP box. My server crashes with a kernel oops.  
Q: The `Average:` results from the sar command are just rubbish...  
Q: My database (e.g. MySQL) doesn't appear to understand the time zone displayed by 'sadf -d'...  
Q: I tried to use options -s and -e with sadf. Unfortunately, I have nothing displayed at all.  
Q: I cannot see all my disks when I use the sar -d command...  
Q: Do you know a tool which can graphically plot the data collected by sar?  
Q: When I launch sadc, I get the error message: `flock: Resource temporarily unavailable`  
Q: How should I run sysstat / sar so that I get a reading for `00:00:00`?  
Q: The sar command complains with the following message: `Requested activities not available in file ...`  
Q: Does sar need a lot of resources to run?  
Q: Are the measurements gathered by sadc cumulative or instantaneous?  
Q: Some fields are always displayed as `0.00` when I use the `sar -d` command.  
Q: The sar command complains with the following message: `Requested activities not available`  
Q: How can I keep sar data for more than one month?  
Q: How can I load sar data into an Oracle database for performance analysis and capacity planning?  
Q: The sar command displays some weird output values...  
Q: What happened to sar's options -h, -H, -x and -X?  
Q: What is the exact meaning of the `count` parameter for sar and sadc?  
Q: Why doesn't sar deal with sub-second sampling/monitoring?  
Q: Is it possible to save only some specific activities in my daily data files? It would help to make `saXX` files take less space on disk...  

**Questions related to iostat**

Q: I can't see all my disks when I use the iostat command...  
Q: iostat -x doesn't report disk I/O statistics...  
Q: Why can't iostat display extended statistics for partitions with 2.6.x kernels?  
Q: I don't understand the output of iostat. It doesn't match what I expect it to be...  
Q: Why values displayed by iostat are so different in the first report from those displayed in subsequent ones?  
Q: iostat -x displays huge numbers for some fields...  

**Questions related to pidstat**

Q: pidstat -d doesn't report task I/O statistics...  
Q: The pidstat command complains with the following message: `Requested activities not available`
Q: pidstat doesn't display statistics for process (task) _xyz_...  
Q: I noticed that the total CPU utilization for threads running on an individual CPU can exceed 100%...  

---

### General questions

Q: When I compile sysstat, it fails with the following message:  
```
make: msgfmt: Command not found
make: ***[locales] Error 127
```
A: The **msgfmt** command belongs to the GNU gettext package.
If you don't have it on your system, just configure sysstat with NLS disabled like this:  
```
$ ./configure --disable-nls
```
or answer 'y' (for "yes") to the question  
```
"Disable National Language Support (NLS)? (y/n) [--disable-nls]"
```
if you use the Interactive Configuration script (_iconfig_),
then compile sysstat as usual (make ; make install).

Please read the _README-nls_ file included in sysstat source package to learn
some more about National Language Support.

---
Q: When I try to compile sysstat, it fails and says it cannot find some include files:
```
In file included from /usr/include/bits/errno.h:25,
                 from /usr/include/errno.h:36,
                 from common.c:26:
/usr/include/linux/errno.h:4: asm/errno.h: No such file or directory
<SNIP>
common.c: In function `get_kb_shift':
common.c:180: `PAGE_SIZE' undeclared (first use in this function)
common.c:178: warning: `size' might be used uninitialized in this function
make: *** [common.o] Error 1
```
A: Make sure that you have the Linux kernel sources installed in
`/usr/src/linux`. Also make sure that the symbolic link exists in the
`/usr/src/linux/include` directory and points to the right architecture, e.g.:
```
# ll /usr/src/linux/include/asm
lrwxrwxrwx   1 root     root            8 May  5 18:31 /usr/src/linux/include/asm -> asm-i386
```
In fact, only the Linux kernel headers should be necessary to be able to compile sysstat.

---
Q: I don't understand why sysstat displays the time sometimes as `HH:MM:SS` and sometimes as `HH:MM:SS AM/PM`...  
  
A: The time format used by sysstat tools depends on the locale of your system.
The locale is defined by several environment variables, among which the **LANG**
variable is perhaps the most widely used. See the following example:
```
$ export LANG=en_US
$ sar
Linux 2.4.9 (brooks.seringas.fr)        07/20/04

04:32:11 PM       LINUX RESTART

05:00:00 PM       CPU     %user     %nice   %system   %iowait     %idle
05:10:00 PM       all      0.24      0.00     89.64      0.00     10.12
Average:          all      0.24      0.00     89.64      0.00     10.12

$ export LANG=fr_FR
$ sar
Linux 2.4.9 (brooks.seringas.fr)        20.07.2004

16:32:11          LINUX RESTART

17:00:00          CPU     %user     %nice   %system   %iowait     %idle
17:10:00          all      0,24      0,00     89,64      0,00     10,12
Moyenne:          all      0,24      0,00     89,64      0,00     10,12
```
As you can notice, the time format but also the date, the decimal point, and
even some words (like "Average") have changed according to the specified locale.
