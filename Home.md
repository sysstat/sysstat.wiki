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
Disable National Language Support (NLS)? (y/n) [--disable-nls]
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

---
### Questions related to sar, sadc and sadf

Q: The sar command complains with the following message:
```
Invalid system activity file: ...
```
A: You are trying to use a file which is not a system activity file, or whose format is no longer compatible with that of files created by current version of sar.
If you were trying to use the standard system activity files located in the
`/var/log/sa` directory then the solution is easy: just log in as root and
remove by hand all the files located in the `/var/log/sa` directory:
```
# rm /var/log/sa/sa??
```
If you are using sysstat 11.1.1 and later, you can also use the sadf command
to convert an old system activity binary datafile (version 9.1.6 and later) to
current up-to-date format. Use the following syntax:
```
$ sadf -c old_datafile > new_datafile
```
Note: Starting with sysstat version 8.1.1 and later, it is possible to
know which version of sar or sadc has been used to create a data file.
Just enter the following command:
```
$ sadf -H /your/datafile | grep sysstat
File created using sar/sadc from sysstat version 8.1.7
```

---
Q: The sar command complains with the following message:
```
Cannot append data to that file (...)
```
A: The internal structure of the data file does not allow sar to append
data to it. The data file may come from another machine, or the components
of the current box, such as the number of processors, may have changed.
Use another data file, or delete the current daily data file, and try again.  
With sysstat version 10.1.3 and later, it is now possible to append data
to a data file even if the number of processors has changed. But first,
you have to make the data file aware of this change by inserting a restart
mark (this is typically done when sadc is called at system restart). You
can then append data to the data file as usual.

---
Q: The sar command complains with the following message:
```
Inconsistent input data
```
A: This error message means that sadc (the system activity data collector that
sar is using) is not consistent with the sar command. In most cases this is
because the sar and sadc commands do not belong to the same release of the
sysstat package. Remember that sar may search for sadc in predefined
directories (`/usr/local/lib/sa`, `/usr/lib/sa`, ...) before looking in the
current directory!  
With sysstat version 11.1.5 and later, enter `sar --sadc`
to determine which data collector is called by sar.

---
Q: I get the following error message when I try to run sar:
```
Cannot open /var/log/sa/sa30: No such file or directory
```
A: Please read the sar(1) manual page! Daily data files are created by default
in the `/var/log/sa` directory using the data collector (sadc) or using
option -o with sar. Once they are created, sar can display statistics
saved in those files.  
But sar can also display statistics collected "on the fly": Just enter
the proper options on the command line to indicate which statistics are
to be displayed, and also specify `interval` and `count` numbers, e.g.:
```
# sar 2 5       --> will report CPU utilization every two seconds, five times.
# sar -n DEV 3  --> will report network device utilization every 3 seconds, in an infinite loop.
```

---
Q: Are sar daily data files fully compatible with Sun Solaris format
sar files?


A: No, the format of the binary data files created by sysstat's sar command
is not compatible with formats from other Unixes, because it contains
data which are closely linked to Linux.  
For the same reason, sysstat cannot work on platforms other than Linux...

---
Q: The `Average:` results from the sar command are just rubbish, e.g.:
```
 11:00:00 AM       CPU     %user     %nice   %system     %idle
 11:10:00 AM       all      0.54      0.00      0.89     98.57
 11:20:01 AM       all      3.02      8.05     22.85     66.08
 11:30:01 AM       all      8.15      0.00      2.31     89.54
 11:40:01 AM       all      8.03      0.00      2.42     89.55
 11:50:01 AM       all     16.04      0.00      2.81     81.16
 12:00:00 PM       all     21.11      0.00      3.23     75.66
 03:40:01 PM       all    100.01    100.01    100.01      0.00
 04:40:00 PM       all    100.00      0.00    100.00      0.00
 04:50:00 PM       all      5.87      0.00      1.26     92.87
 05:00:00 PM       all      4.70      0.00      1.48     93.82
 05:10:00 PM       all      4.93      0.00      1.29     93.78
 Average:          all    100.22    100.20    100.13      0.00
```
A: Your sar command was not installed properly. Whenever your computer
is restarted (as it is the case here between `12:00:00 PM` and `03:40:01 PM`),
the `sysstat` shell script must be called by the system, so that the
LINUX RESTART message can be inserted into the daily data file, indicating
that the relevant kernel counters have been reinitialized...  
You can install the `sysstat` script by hand in the relevant startup
directory, or you can ask sysstat to do it for you during configuration
stage by entering:
```
$ ./configure --enable-install-cron
```
Or you can answer 'y' to the question:
```
Set crontab to start sar automatically? (y/n) [--enable-install-cron]
```
if you use the Interactive Configuration script (iconfig).  
Then compile sysstat as usual and run 'make install' as the last stage.

---
Q: My database (e.g. MySQL) doesn't appear to understand the time zone
displayed by 'sadf -d'...


A: The format includes the timezone detail in the output. This is to make
sure it is communicated clearly that UTC is how the data is always
converted and printed. Moreover we don't depend on the TZ environment
variable and we don't have some data converted to a different timezone
for any reason, known or unknown.  
When you deal with raw accounting data you always want it in UTC.
Of course, you want it to all be the same when loading into a database.
If your database can't deal with timezones, you should write a short script
to strip the "UTC" characters from the data being loaded into the database.

---
Q: I tried to use options -s and -e with sadf. Unfortunately, I have
nothing displayed at all.


A: This is because no data belong to the specified time interval!
The time specified with options -s and -e is now always considered as
being given in local time to be consistent with sar default output.
Remember that timestamps are displayed by sadf in UTC (Coordinated
Universal Time) by default. Use option -T to tell sadf to display them
in local time.

---
Q: I cannot see all my disks when I use the sar -d command...


A: See question "I can't see all my disks when I use the iostat command" below.

---
Q: Do you know a tool which can graphically plot the data collected by sar?


A: You can now draw graphs with sysstat's standard tools!
SVG (Scalable Vector Graphics) is a new output format that has been added to
sadf in sysstat version 11.3.1. Read sadf(1) manual page to learn some more
about this new format.  
There are other tools lying around on the internet that you can use with older
sysstat versions. I haven't tested all of them and there must still be some
way for improvement...  First, some of them are included in the sysstat
package: isag (a Perl script) or sargraph (a shell script).
You can also find: kSar, sarvant, sar2gp, loadgraph, SysStat Charts, sarplot...  
[rrd.cgi](http://haroon.sis.utoronto.ca/rrd/scripts/) is a perl front-end for
rrdtool and can be used to make some graphs (see a demo [here](http://haroon.sis.utoronto.ca/perl/rrd.cgi/sar_stats/)).  
[sysstat_mail_report](https://github.com/desbma/sysstat_mail_report) is a script
that automatically generates and sends an email report every day/week/month
with graphs generated from sysstat data.  
I've also heard of commercial tools which use sysstat: PerfMan comes to mind,
among others.  
If you find others which you think are of real interest, please let me know
so that I can update this list.

---
Q: When I launch sadc, I get the error message:
```
flock: Resource temporarily unavailable
```
A: You are launching sadc using -L option. With this option, sadc tries to
get an exclusive lock on the output file. The above error message indicates
that another sadc process was running and had already locked the same output
file. Stop all sadc instances and try again.

---
Q: I have sysstat setup to run via cron:
```
0 * * * * /usr/local/lib/sa/sa1 600 6 &
```
so that I get an activity report every 10 minutes.  
When I use sar to get my output, there is no reading for `00:00:00`. This
means that at midnight every night there is a spike, or dip, in the graphs.
How should I run sysstat / sar so that I get a reading for `00:00:00`?


A: Sysstat does get its data at midnight, but two data samples are needed to
display the values.  
When there is a "file rotation" (beginning of a new day), sadc writes its data
at the end of the previous daily data file (`/var/log/sa/sa<DD>`) **and** at the
beginning of the new one (`/var/log/sa/sa<DD+1>`). Please note that '-' must be
used to specify the output file for sadc to be able to detect such a file
rotation. So a crontab like the following one should enable you to get the
data for midnight at the end of each daily data file:
```
# Activity reports every 10 minutes from 01:00:00 to 22:50:00
0 1-22 * * * /usr/local/lib/sa/sa1 600 6 &
# Activity reports every 10 minutes from 23:00:00 to 00:00:00
# Reporting until 00:00:00 ensures that a file rotation will be detected
# by sadc
0 23 * * * /usr/local/lib/sa/sa1 600 7 &
# Activity reports every 10 minutes from 00:10:00 to 00:50:00
10 0 * * * /usr/local/lib/sa/sa1 600 5 &
```
Another possible crontab would be:
```
*/10 1-22 * * * /usr/lib/sa/sa1 1 1
0,10,20,30,40 23 * * * /usr/lib/sa/sa1 1 1
50 23 * * * /usr/lib/sa/sa1 600 2
10,20,30,40,50 0 * * * /usr/lib/sa/sa1 1 1
```
---

