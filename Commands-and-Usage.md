## CSA Commands



####`csarun`

What it does

Usage: `./here_is -a example.of -the "command in action"`

--

####`csabuild`

What it does

Usage: `./anothe -r example.of -a "command in action"`

--

####`csacrep`

What it does

Usage: `./anothe -r example.of -a "command in action"`

--

####`csadrep`

What it does

Usage: `./anothe -r example.of -a "command in action"`

--

####`csarecy`

What it does

Usage: `./anothe -r example.of -a "command in action"`

--

####`csaperiod`

What it does

Usage: `./anothe -r example.of -a "command in action"`

--


## How to Use CSA Features

###How to write a daily or periodic report user exit 
The csarun and csaperiod scripts have some comments about this. The shell variables used in these two scripts are available for use within a user exit script. For example, the sorted pacct file is deleted after a successful daily accounting run. If I want to save that file, I could use any of the user exits that are executed after the sorted pacct file is created (see `csarun`). Here is a simple user exit script to do that:

```
#! /bin/sh
echo "Copying spacct file to /tmp/spacct"
cp ${SPACCT} /tmp/spacct
```

###How do change the daily or periodic report content
The `/etc/csa.conf` file has configuration variables for the commands used to create the report sections within the daily and periodic reports. The options for the `csabuild`, `csacrep`, `csadrep` and `csarecy` commands can be changed in `/etc/csa.conf`. These changes are picked up by `csarun` and `csaperiod`. Changing the `csacrep` command options affects the information that is reported in the "CONSOLIDATED INFORMATION REPORT" of the daily report and the first section in the periodic report. Changing the `csadrep` command options affects the information that is reported in the "DAEMON USAGE REPORT" of the daily report.

If you want to keep the default report formats but want additional reports, user exits can be used to generate the additional reports.

###How to try out the different report formats
The input data needed varies by command. The man pages describe the input and output data files. Typically, a sorted pacct file is needed, followed by binary data generated from that sorted pacct file. For example, if I want another report format for the consolidated information, here's what I could do:

1. Write a user exit as described earlier to save a sorted pacct file

2. Manually run the daily accounting reports as root to create a sorted pacct file:
`/usr/local/sbin/csarun 2> /var/csa/nite/fd2log`

3. `csarun` executes user exit scripts, so there is now a sorted pacct (spacct) file saved

4. Use the `csacon` command to consolidate information by job id and user id:
`/usr/local/sbin/csacon -ju -s /tmp/spacct > /tmp/cacct`

5. Use the `csacrep` command to create a consolidated report sorted by job id and user id with just i/o resource usage information:
`/usr/local/sbin/csacrep -huxJ < /tmp/cacct`

NOTE: It is important to match up the consolidation options when creating the consolidated binary data with the options to be used when writing a report. The csacrep consolidated binary data created with the default daily report run can't be used to generate a report sorted by job id and user id. That is not how the data was combined together into the consolidated records.

Once a saved sorted pacct file is available, other CSA commands with varying options, such as the csajrep command, can be used to find the mix of report information that meets your needs.