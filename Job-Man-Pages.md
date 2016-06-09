job-mark
---
title: Manpage of JWAIT
...

Content-type: text/html

JWAIT
=====

Section: Linux User's Manual (1)\
Updated: 4 October 2005\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

jwait - await completion of a job  

SYNOPSIS
--------

**jwait** jid  

DESCRIPTION
-----------

**jwait** waits for the job whose job ID is jid and reports its
termination status. The termination status is determined based upon the
last process to exit the job.

The root user can wait on any process on the system. All other users can
only wait on jobs that they own.

 

OPTIONS
-------

**jid**

The identifier for the job that **jwait** should await until completion.

 

SEE ALSO
--------

**[job][]**(7), **[jkill][]**(1), **[jstat][]**(1)

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[OPTIONS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job]: ../man7/job.7.html
  [jkill]: ../man1/jkill.1.html
  [jstat]: ../man1/jstat.1.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [OPTIONS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: Manpage of JSTAT
...

Content-type: text/html

JSTAT
=====

Section: Linux User's Manual (1)\
Updated: 4 October 2005\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

jstat - displays job status information  

SYNOPSIS
--------

**jstat** [-a | -j jid]**-l** -p  

DESCRIPTION
-----------

The `jstat` command displays information for active jobs.

The `jstat` command accepts the following options:

`-a`

Displays information about all jobs.

`-j` *job\_id*

Displays information only for the specified job ID (*jid*).

`-l`

This option is not yet implemented.

`-p`

Print process information about the job or jobs including JID, Owner,
PID, PPID, and command.

If neither the `-a` or `-j` option are specified it is assumed that the
job in question is for the current process.

If no options are specified, the `jstat` command will return the current
jid, user name of the job owner, and primary (oldest) command for that
job. The job ID is printed out in hexadecimal.

`% jstat`

JID OWNER COMMAND

--------------- -------------- --------------

0x17 dan -ksh

If the `-j` option with a *jid* argument is specified, the `jstat`
command will return summary information for the entered job: jid, owner,
and command. The *jid* argument is expected in hexadecimal. The "0x"
prefix is optional.

`% jstat -j 0xab001f00000000ba14`

JID OWNER COMMAND

------------------ -------------- --------------

0xab001f000000ba14 janet -csh

If the `-p` option is specified, the `jstat` command will print out
information for each process that belongs to that job. Process
information includes the job JIDs, PIDs, PPIDs, and COMMAND information
for the job. Summary information is always printed.

`% jstat -p`

JID PID PPID COMMAND

------------------ -------- -------- --------------

0xab001f000000ba14 2225 2308 -csh

0xab001f000000ba14 2350 2225 jstat -p

If the `-a` option is specified, the `jstat` command prints out
information for all jobs on the system.

`% jstat -a`

JID OWNER COMMAND

------------------ -------------- --------------

0xab001f0000000e9a root -ksh

0xab001f000000ba14 janet -csh

0xab001f000000ba18 dan -ksh

 

SEE ALSO
--------

jwait (1), jkill (1), job (7)

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [SEE ALSO]: #lbAE
  [man2html]: /man/man2html

---
title: Manpage of JXCSA
...

Content-type: text/html

JXCSA
=====

Section: Linux User's Manual (1)\
Updated: 31 October 2007\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

jxcsa - start or stop CSA daemon  

SYNOPSIS
--------

**jxcsa** {start|stop}  

DESCRIPTION
-----------

**jxcsa** starts or stops the CSA daemon (Comprehensive System
Accounting), which runs as a thread in the job daemon (jobd) process.

This command should only be run from the `/etc/init.d/csa` script; see
the `csa`(8) man page for more information.

 

SEE ALSO
--------

**[job][]**(7), **[csa][]**(8)

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job]: ../man7/job.7.html
  [csa]: ../man8/csa.8.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [SEE ALSO]: #lbAE
  [man2html]: /man/man2html

---
title: Manpage of JKILL
...

Content-type: text/html

JKILL
=====

Section: Linux User's Manual (1)\
Updated: 4 October 2005\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

jkill - send signal to a job  

SYNOPSIS
--------

**jkill** [ -signal ] **jid ...** \
 **jkill -l**  

DESCRIPTION
-----------

**jkill** sends the specified signal to the processes contained in the
job(s) identified by the jid(s). If no signal is specified, the TERM
signal is sent. The TERM signal will kill processes which do not catch
this signal. For other processes, if may be necessary to use the KILL
(9) signal, since this signal cannot be caught.

 

OPTIONS
-------

**jid ...**

Specify the list of jobs that **kill** should signal.

**-signal**

Specify the signal to send. The signal may be given as a signal name or
number.

**-l**

Print a list of signal names. These are found in
*/usr/include/linux/signal.h*

 

SEE ALSO
--------

**[job][]**(7), **[jwait][]**(1), **[jstat][]**(1), **[kill][]**(1),
**[sigvec][]**(2)

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[OPTIONS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job]: ../man7/job.7.html
  [jwait]: ../man1/jwait.1.html
  [jstat]: ../man1/jstat.1.html
  [kill]: ../man1/kill.1.html
  [sigvec]: ../man2/sigvec.2.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [OPTIONS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_sethid'
...

Content-type: text/html

job\_sethid
===========

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_sethid - set hid for new job IDs  

SYNOPSIS
--------

    #include <job.h>

    int job_sethid( unsigned int hid );

 

DESCRIPTION
-----------

The `job_sethid` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_sethid` is used to set the hid value that is used has the upper 32
bits of new job IDs. If this does not get set, then the jids upper 32
bits will be set to 0. The hid is typically used in a cluster
environment.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_sethid* returns a value of 0.
Otherwise, a value of -1 is returned and **errno** is set to indicate
the error.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjid][](3), [job\_getjidcnt][](3),
[job\_getjidlist][](3), [job\_getpidcnt][](3), [job\_getpidlist][](3),
[job\_getprimepid][](3), [job\_getuid][](3), [job\_killjid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_detachjid'
...

Content-type: text/html

job\_detachjid
==============

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_detachjid - detach all the processes from a job  

SYNOPSIS
--------

    #include <job.h>

    int job_detachjid( jid_t jid );

 

DESCRIPTION
-----------

The `job_detachjid` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_detachjid` will detach all the processes from a job, but allows the
processes to continue running. You need CAP\_SYS\_RESOURCE capability
for this to succeed. Since all processes will be detached, the job will
exit.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_detachjid* returns a count of the
number of processes detached from the job. Otherwise, a value of -1 is
returned and **errno** is set to indicate the error.  

SEE ALSO
--------

[job\_create][](3), [job\_detachpid][](3), [job\_attachpid][](3),
[job\_getjid][](3), [job\_getjidcnt][](3), [job\_getjidlist][](3),
[job\_getpidcnt][](3), [job\_getpidlist][](3), [job\_getprimepid][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_getuid'
...

Content-type: text/html

job\_getuid
===========

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_getuid - get the user ID of a job  

SYNOPSIS
--------

    #include <job.h>

    uid_t job_getuid( jid_t jid );

 

DESCRIPTION
-----------

The `job_getuid` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_getuid` returns the owner (User ID) of a job.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_getuid* returns the uid of the job
specified. Otherwise, a value of -1 is returned and **errno** is set to
indicate the error.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjid][](3), [job\_getjidcnt][](3),
[job\_getjidlist][](3), [job\_getpidcnt][](3), [job\_getpidlist][](3),
[job\_getprimepid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_getjid'
...

Content-type: text/html

job\_getjid
===========

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_getjid - return the job ID for the given process  

SYNOPSIS
--------

    #include <job.h>

    jid_t job_getjid( pid_t pid );

 

DESCRIPTION
-----------

The `job_getjid` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_getjid` will return the job ID for the given process if it is part
of a job.  

DIAGNOSTICS
-----------

Upon successful completion, `job_getjid` returns the job ID for the
specified process. Otherwise, a value of (jid\_t)-1 is returned for the
following conditions:

Communication with the job daemon fails; **errno** is unchanged.

The given PID is invalid; **errno** is set to **ESRCH**.

The process is not part of a job; **errno** is set to **ENODATA**.

Note that you need to test for -1 using a cast. See the
[job\_create][](3) man page for an example.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjidcnt][](3), [job\_getjidlist][](3),
[job\_getpidcnt][](3), [job\_getpidlist][](3), [job\_getprimepid][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_attachpid'
...

Content-type: text/html

job\_attachpid
==============

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_attachpid - attach a process to a requested job  

SYNOPSIS
--------

    #include <job.h>

    jid_t job_attachpid( pid_t pid, jid_t jid_requested );

 

DESCRIPTION
-----------

The `job_attachpid` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_attachpid` will attach a process to a requested job if that
attaching process currently does not belong to any job and the requested
job with jid\_request exists. You need CAP\_SYS\_RESOURCE capability for
this to succeed.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_attachpid* returns the jid\_requested.
Otherwise, a value of (jid\_t)-1 is returned and **errno** is set to
indicate the error. Note that you need to test for -1 using a cast. See
the [job\_create][](3) man page for an example.  

SEE ALSO
--------

[job\_create][](3), [job\_detachpid][](3), [job\_detachjid][](3),
[job\_getjid][](3), [job\_getjidcnt][](3), [job\_getjidlist][](3),
[job\_getpidcnt][](3), [job\_getpidlist][](3), [job\_getprimepid][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_killjid'
...

Content-type: text/html

job\_killjid
============

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_killjid - send a signal to all processes in a job  

SYNOPSIS
--------

    #include <job.h>

    int job_killjid( jid_t jid, int sig );

 

DESCRIPTION
-----------

The `job_killjid` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_killjid` will send a signal to all processes in the specified job.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_killjid* returns a value of 0.
Otherwise, a value of -1 is returned and **errno** is set to indicate
the error.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjid][](3), [job\_getjidcnt][](3),
[job\_getjidlist][](3), [job\_getpidcnt][](3), [job\_getpidlist][](3),
[job\_getprimepid][](3), [job\_getuid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_getpidlist'
...

Content-type: text/html

job\_getpidlist
===============

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_getpidlist - get the list of process pids attached to a job  

SYNOPSIS
--------

    #include <job.h>

    int job_getpidlist( jid_t jid, pid_t *pid, int bufsize );

 

DESCRIPTION
-----------

The `job_getpidlist` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_getpidlist` returns a list of process pids attached to a specified
job. The list of process pid values is returned in the array pointed to
by the *pid* argument. The caller is responsible for allocating and
freeing the memory for the array pointed to by *pid*. The return value
is the number of pid values that were inserted into the array.

Note that *bufsize* is in bytes.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_getpidlist* returns a count of the
number of pids returned in the *pid* array. Otherwise, a value of -1 is
returned and **errno** is set to indicate the error.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjid][](3), [job\_getjidcnt][](3),
[job\_getjidlist][](3), [job\_getpidcnt][](3), [job\_getprimepid][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_getprimepid'
...

Content-type: text/html

job\_getprimepid
================

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_getprimepid - get the prime process pid for a job  

SYNOPSIS
--------

    #include <job.h>

    pid_t job_getprimepid( jid_t jid );

 

DESCRIPTION
-----------

The `job_getprimepid` library call is part of the job library that
allows processes to manipulate and obtain status about linux jobs. When
the job library is to be used, the **job.h** header file should be
included to obtain the proper definitions.

`job_getprimepid` returns the prime (oldest) process pid for a job.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_getprimepid* returns the prime process
pid for the specified job. Otherwise, a value of -1 is returned and
**errno** is set to indicate the error.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjid][](3), [job\_getjidcnt][](3),
[job\_getjidlist][](3), [job\_getpidcnt][](3), [job\_getpidlist][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_getjidlist'
...

Content-type: text/html

job\_getjidlist
===============

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_getjidlist - get the currently active job jids  

SYNOPSIS
--------

    #include <job.h>

    int job_getjidlist( jid_t *jid, int bufsize );

 

DESCRIPTION
-----------

The `job_getjidlist` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_getjidlist` returns a list of job jid values in the array pointed
to by the *jid* argument. The caller is responsible for allocating and
freeing the memory for the array pointed to by *jid*. The return value
is the number of job jid values that were inserted into the array.

Note that *bufsize* is in bytes.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_getjidlist* returns a count of the
number of job IDs returned in the *jid* array. Otherwise, a value of -1
is returned and **errno** is set to indicate the error.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjid][](3), [job\_getjidcnt][](3),
[job\_getpidcnt][](3), [job\_getpidlist][](3), [job\_getprimepid][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_create'
...

Content-type: text/html

job\_create
===========

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_create - Create a new job.  

SYNOPSIS
--------

    #include <job.h>

    jid_t job_create( jid_t jid_requested, uid_t uid, int options );

 

DESCRIPTION
-----------

The `job_create` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_create` will create a new job and attach the calling process to the
new job.

If the process is already part of a job, it is detached from the current
job and attached to the new one.

The *jid\_requested* parameter allows the caller to specify a jid value
to use when creating the job. If the caller wants the system to generate
the job ID, then set *jid\_requested* to 0. The *uid* parameter is used
to supply the user ID value for the user that will own the job. The
*options* parameter is for future use.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_create* returns the job ID of the new
job. Otherwise, a value of (jid\_t)-1 is returned and **errno** is set
to indicate the error.

Note: The returned value is an unsigned integer. To test for -1, you
will need to use a cast. Here is an example: \


      jid = job_create(0, getuid(), 0);
      if (jid == (jid_t)-1) {
              perror("job error");
      }

 

SEE ALSO
--------

[job\_detachjid][](3), [job\_detachpid][](3), [job\_attachpid][](3),
[job\_getjid][](3), [job\_getjidcnt][](3), [job\_getjidlist][](3),
[job\_getpidcnt][](3), [job\_getpidlist][](3), [job\_getprimepid][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_waitjid'
...

Content-type: text/html

job\_waitjid
============

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_waitjid - wait for a job to complete  

SYNOPSIS
--------

    #include <job.h>

    jid_t job_waitjid( jid_t jid, int *status, int options );

 

DESCRIPTION
-----------

The `job_waitjid` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_waitjid` will wait until the specified job completes, or until a
signal is delivered whose action is to terminate the current process or
to call a signal handling function. It returns the status information
for the last process to exit the job.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_waitjid* returns the job ID of the job
waited for. Otherwise, a value of (jid\_t)-1 is returned and **errno**
is set to indicate the error. Note that you need to test for -1 using a
cast. See the [job\_create][](3) man page for an example.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjid][](3), [job\_getjidcnt][](3),
[job\_getjidlist][](3), [job\_getpidcnt][](3), [job\_getpidlist][](3),
[job\_getprimepid][](3), [job\_getuid][](3), [job\_killjid][](3),
[job\_sethid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_detachpid'
...

Content-type: text/html

job\_detachpid
==============

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_detachpid - detach a process from it's current job  

SYNOPSIS
--------

    #include <job.h>

    jid_t job_detachpid( pid_t pid );

 

DESCRIPTION
-----------

The `job_detachpid` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_detachpid` will detach a process from the job it is attached too,
but allows the processes to continue running. You need
CAP\_SYS\_RESOURCE capability for this to succeed.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_detachpid* returns the job ID of the
job that the pid was detached from. Otherwise, a value of (jid\_t)-1 is
returned and **errno** is set to indicate the error. Note that you need
to test for -1 using a cast. See the [job\_create][](3) man page for an
example.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_attachpid][](3),
[job\_getjid][](3), [job\_getjidcnt][](3), [job\_getjidlist][](3),
[job\_getpidcnt][](3), [job\_getpidlist][](3), [job\_getprimepid][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_getpidcnt'
...

Content-type: text/html

job\_getpidcnt
==============

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_getpidcnt - get the number of processes attached to a job  

SYNOPSIS
--------

    #include <job.h>

    int job_getpidcnt( jid_t jid );

 

DESCRIPTION
-----------

The `job_getpidcnt` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_getpidcnt` returns the number of processes (pids) attached to the
specified job.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_getpidcnt* returns a count of the
number of processes attached to the specified job. Otherwise, a value of
-1 is returned and **errno** is set to indicate the error.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjid][](3), [job\_getjidcnt][](3),
[job\_getjidlist][](3), [job\_getpidlist][](3), [job\_getprimepid][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidcnt]: ../man3/job_getjidcnt.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: 'Manpage of job\_getjidcnt'
...

Content-type: text/html

job\_getjidcnt
==============

Section: C Library Functions (3)\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job\_getjidcnt - return the number of jobs currently on the system  

SYNOPSIS
--------

    #include <job.h>

    int job_getjidcnt( void );

 

DESCRIPTION
-----------

The `job_getjidcnt` library call is part of the job library that allows
processes to manipulate and obtain status about linux jobs. When the job
library is to be used, the **job.h** header file should be included to
obtain the proper definitions.

`job_getjidcnt` returns the number of jobs currently running on the
system. The value will be greater than or equal to 0.

 

DIAGNOSTICS
-----------

Upon successful completion, *job\_getjidcnt* returns a count of the
number of jobs currently running on the system. Otherwise, a value of -1
is returned and **errno** is set to indicate the error.  

SEE ALSO
--------

[job\_create][](3), [job\_detachjid][](3), [job\_detachpid][](3),
[job\_attachpid][](3), [job\_getjid][](3), [job\_getjidlist][](3),
[job\_getpidcnt][](3), [job\_getpidlist][](3), [job\_getprimepid][](3),
[job\_getuid][](3), [job\_killjid][](3), [job\_sethid][](3),
[job\_waitjid][](3), [job][](7).

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[DIAGNOSTICS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job\_create]: ../man3/job_create.3.html
  [job\_detachjid]: ../man3/job_detachjid.3.html
  [job\_detachpid]: ../man3/job_detachpid.3.html
  [job\_attachpid]: ../man3/job_attachpid.3.html
  [job\_getjid]: ../man3/job_getjid.3.html
  [job\_getjidlist]: ../man3/job_getjidlist.3.html
  [job\_getpidcnt]: ../man3/job_getpidcnt.3.html
  [job\_getpidlist]: ../man3/job_getpidlist.3.html
  [job\_getprimepid]: ../man3/job_getprimepid.3.html
  [job\_getuid]: ../man3/job_getuid.3.html
  [job\_killjid]: ../man3/job_killjid.3.html
  [job\_sethid]: ../man3/job_sethid.3.html
  [job\_waitjid]: ../man3/job_waitjid.3.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [DIAGNOSTICS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: Manpage of JOB
...

Content-type: text/html

JOB
===

Section: Linux User's Manual (7)\
Updated: 4 October 2005\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

job - Linux jobs overview  

DESCRIPTION
-----------

A job is a group of related processes all descended from a point of
entry process and identified by a unique job identifier (`jid`). A job
can contain multiple process groups or sessions, and all processes in
one of these subgroups can only be contained within a single job.

Not every process on the system is part of a job. That is, only
processes which are started by a login initiator like login, rlogin, rsh
and so on, get assigned a job ID. In the Linux environment, jobs are
created via a PAM module.

In addition, it is possible for batch schedulers or similar programs to
place certain processes in job containers for tracking or signaling
purposes.

Jobs are managed by a userspace daemon process and have the following
characteristics:

•

A job is an inescapable container. A process cannot leave the job nor
can a new process be created outside the job without explicit action,
that is, a system call with root privilege.

•

Each new process inherits the `jid` from its parent process.

•

All point of entry processes (job initiators) create a new job as
configured.

•

Job initiation on Linux is performed via a PAM session module.

•

The job initiator performs authentication and security checks.

•

Not all processes on a system need be members of a job.

•

The process control initialization process ([init][](1M)) and startup
scripts called by init are not part of a job.

Job initiators can be categorized as either interactive or batch
processes.

`Note:` The existing command [jobs][](1) applies to shell "jobs" and it
is not related to the feature described above. The [at][](1),
[atd][](8), [atq][](1), [batch][](1), [atrun][](8), [atrm][](1)) man
pages refer to shell scripts as a job. a shell script.  

SEE ALSO
--------

**[jwait][]**(1), **[jstat][]**(1), **[jkill][]**(1)

* * * * *

 

Index
-----

[NAME][]

[DESCRIPTION][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [init]: ../man1M/init.1M.html
  [jobs]: ../man1/jobs.1.html
  [at]: ../man1/at.1.html
  [atd]: ../man8/atd.8.html
  [atq]: ../man1/atq.1.html
  [batch]: ../man1/batch.1.html
  [atrun]: ../man8/atrun.8.html
  [atrm]: ../man1/atrm.1.html
  [jwait]: ../man1/jwait.1.html
  [jstat]: ../man1/jstat.1.html
  [jkill]: ../man1/jkill.1.html
  [NAME]: #lbAB
  [DESCRIPTION]: #lbAC
  [SEE ALSO]: #lbAD
  [man2html]: /man/man2html

---
title: Manpage of JATTACH
...

Content-type: text/html

JATTACH
=======

Section: Linux User's Manual (8)\
Updated: 4 October 2005\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

jattach - Attach a processes to a job  

SYNOPSIS
--------

**jdetach** pid**jid** \
  

DESCRIPTION
-----------

**jattach** allows a process which currently is not attached to any job
to be attached to the specified job. This command is useful with the
jdetach command for those occasions where you want to move processes
from one job to another job.

To successfully attach a process to a job, the user must be root or have
the CAP\_SYS\_RESOURCE capability.  

OPTIONS
-------

**pid**

The identifier for the attaching process.

**jid**

The identifier for the job to be attached.

 

SEE ALSO
--------

**[job][]**(7) **[jdetach][]**(8)

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[OPTIONS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job]: ../man7/job.7.html
  [jdetach]: ../man8/jdetach.8.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [OPTIONS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: Manpage of JSETHID
...

Content-type: text/html

JSETHID
=======

Section: Linux User's Manual (1)\
Updated: 12 December 2000\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

jsethid - enable unique job ID (jid) values  

SYNOPSIS
--------

**jsethid** hex-value  

DESCRIPTION
-----------

**jsethid** is used by startup scripts to enable generation of unique
job ID (jid) values on systems within a cluster.  

OPTIONS
-------

**hex-value**

The value used by the current host for generation of unique (jid)
values. Normally, the host ID value is used for this purpose.

 

SEE ALSO
--------

**[job][]**(7)

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[OPTIONS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job]: ../man7/job.7.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [OPTIONS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html

---
title: Manpage of JDETACH
...

Content-type: text/html

JDETACH
=======

Section: Linux User's Manual (8)\
Updated: 4 October 2005\
[Index][] [Return to Main Contents][]

* * * * *

 

NAME
----

jdetach - Detach a group of processes from a job  

SYNOPSIS
--------

**jdetach** -p pid | -j jid \
  

DESCRIPTION
-----------

**jdetach** allows a process, or all processes attached to a job, to be
detached from a job. The processes are allowed to continue running after
they are detached. This command is useful for those occasions where you
accidently start a daemon process within a job and need to move that
daemon process out of the job.

To successfully detach a process from a job, the user must be root or
have the CAP\_SYS\_RESOURCE capability.  

OPTIONS
-------

The `jdetach` command accepts that following options:

`-p` *pid*

Detach the process identified by the specified *pid* (process ID).

`-j` *jid*

Detach all processes attached to the job specified by *jid* (job ID).

 

SEE ALSO
--------

**[job][]**(7) **[jattach][]**(8)

* * * * *

 

Index
-----

[NAME][]

[SYNOPSIS][]

[DESCRIPTION][]

[OPTIONS][]

[SEE ALSO][]

* * * * *

This document was created by [man2html][], using the manual pages.\
 Time: 17:59:25 GMT, June 09, 2016

  [Index]: #index
  [Return to Main Contents]: ../index.html
  [job]: ../man7/job.7.html
  [jattach]: ../man8/jattach.8.html
  [NAME]: #lbAB
  [SYNOPSIS]: #lbAC
  [DESCRIPTION]: #lbAD
  [OPTIONS]: #lbAE
  [SEE ALSO]: #lbAF
  [man2html]: /man/man2html
