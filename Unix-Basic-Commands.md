## Man Command (Manual Pages)
    man <command>      find and display reference manual pages
    man -k <keyword>   list of all the commands related to <keyword>

    The man pages are generally divided up into approximately nine sections, for example:
      time (1) – time a command
      time (2)– get time
      time (3)– return system time
    man -a <command>            to see all the sections where a command exists
    man -s <section> <command>  to view specify section of man page
    man -M <path> <command>     set search path for manual pages to <path>

## Gathering System Information
    uname -a            print name of current system
    lsb_release -a      check Ubuntu version
    isainfo -b          Solaris 64 bit or 32 bit (for Linux see 'uname -a')
    ps ax               static list of current system processes
    ps aux              constantly updated list of running processes
    ps aux | less       to prevent ps output from scrolling off the screen
    ps ax | grep emacs  to determine if Emacs process is running
    top                 info about processes including their memory and CPU usage (prstat for Solaries)
    free -m             memory Usage in megabytes (-m)
    df -h               disk space usage and 'Mounted on' (-h -- human-readable format)
    du                  disk usage for each of sub-directories and grand total
    du -hs              only the grand total for directory in human-readable format
    lspci -v            list all PCI devices
    env                 show environment variables

## Run as root/other user
    sudo <command>                                            execute <command> with root privileges
    su - <user> -c bash                                       login as <user> and run 'bash' command
    pbrun -h <host> <command>                                 execute one command as root
    pbrun -h <host> su - <user> -c '<command>; <command>...'  execute several commands as <user>
    pbrun -p -h <host> <command> | grep '<pattern>'           execute one command as root and pipe result to grep

## File System Navigation
    The symbol "|"      is called "pipe." It pipes the output of the one command into the input of another command. 
    pwd                 Display the name of the current directory 
    cd                  Return to your home directory. 
    cd directory        Change directory to make directory your current directory. 
    ls [names]          List directories contents; names can be files and/or directories
    ls -l (ll)          ... in a long format, showing permissions, owner, size, and other info
    ls -a               ... all files, including "hidden" files (files begin with a dot ".")
    ls -R               ... recursively, for all sub-directories
    ls -t               ... in time order (when modified) rather than in name order. 
    file files          Determine file type. 

## Search File and dependencies
    find                search for files in a directory hierarchy
    locate              find filenames quickly, works faster than find command as it uses the updatedb database, instead of search real system
    ldd                 print shared object dependencies
    which               locate a program file in the user's path
    whereis             locate the binary, source, and manual-page files for a command
    make search name=mc
http://en.wikipedia.org/wiki/Find

## File/Directory/Link Manipulation
    ln -s                           create link
    ln -snf                         modify link
    mv file1/dir1 file2/dir2        Rename/move file/dir, if file2 exist will overwrites, if dir2 exist will copy into it
    cp  [-r] file1/dir1 file2/dir2  Copy file/dir, if file2 exist will overwrites
    rmdir dir1                      Removes empty dir1 
    rm [-r] file/dir                Removes file1/dir1. Use -r with caution. 

## Data Manipulation
    cat files               Create (cat >file text), view (cat file) and concatenate files (cat file1 file2 >file3)
    grep "pattern" files    Display all lines in the files that match a pattern. 
    egrep                   Search a file  for  a  pattern  using  full  regular expressions
    more files              Display contents of files one screen at a time. 
    less                    Opposite of more
    head -n 20 file         Display first part of file (first 20 lines)
    tail                    Display the last part of a file
    wc                      Count the number of characters, words, and lines in a file. 
 
    sort files              Order the lines in a file(s) alphabetically (not alter the files)
    sort -r files           ... in reverse order. 
    sort -n files           ... numerically (puts 2 before 10 instead of after).

## Miscellaneous
    clear           Clears terminal screen. 
    date            Display the current local date and time. 
    who             Display a list of users currently logged in. 
    w               display who is logged in and what they are doing
    cal             Display a calendar of the current month. 
    cal month year  Display a calendar of the given month and year. Note: year must be fully qualified ("2003" and not "03")

    awk -F':' '{ print $1 }' /etc/passwd - get all user

## Fetch files from the net
    wget [URL]      the non-interactive network down-loader
    curl            download files by FTP\HTTP, send requests, support a lot of protocols
    lwp-download    fetch large files from the net
 
## Network Communication
https://zaiste.net/a_few_ways_to_execute_commands_remotely_using_ssh - A few ways to execute commands remotely using SSH

#### Set Proxy environment variables:
    export http_proxy=http://DOMAIN\USERNAME:PASSWORD@SERVER:PORT
    export https_proxy=http://DOMAIN\USERNAME:PASSWORD@SERVER:PORT
    export ftp_proxy=http://DOMAIN\USERNAME:PASSWORD@SERVER:PORT

#### How to use password protected proxy server using various command line options:
    # You can simply use wget command as follows:
    wget --proxy-user=USERNAME --proxy-password=PASSWORD http://path.to.domain.com/some.html
    # Lynx command has the following syntax:
    lynx -pauth=USER:PASSWORD http://domain.com/path/html.file
    # Curl command has following syntax:
    curl --proxy-user user:password http://url.com/


## Advanced Administration and Configuration
http://www.tutorialspoint.com/unix/unix-user-administration.htm - Managing Users and Groups
https://github.com/trapd00r/LS_COLORS - This is a collection of extension:color mappings
 
## Bash shell commands
    Ctrl-Z, jobs, fg -- switch between tasks
    !! -- Repeat last shell command
    !string[:p] -- Repeat last command starting with 'string' (ex. "!m").
    !?string -- Repeat last command contain 'string'
    history | grep -i ""
    !
     
    Ctrl + a - Jump to the start of the line
    Ctrl + c - Terminate the command
    Ctrl + d - Delete from under the cursor
    Ctrl + e - Jump to the end of the line
    Ctrl + k - Delete to EOL
    Ctrl + l - Clear the screen
    Ctrl + r - Search the history backwards
    Ctrl + R - Search the history backwards with multi occurrence
    Ctrl + t - Transpose the current char with the previous
    Ctrl + u - Delete backward from cursor
    Ctrl + w - Delete backward a word
    Ctrl + xx - Move between EOL and current cursor position
    Ctrl + x @ - Show possible hostname completions
    Ctrl + z - Suspend/ Stop the command
    Ctrl + x; Ctrl + e - Edit line into your favorite editor

    Alt + < - Move to the first line in the history
    Alt + > - Move to the last line in the history
    Alt + ? - Show current completion list
    Alt + * - Insert all possible completions
    Alt + / - Attempt to complete filename
    Alt + . - Yank last argument to previous command
    Alt + b - Move backward
    Alt + c - Capitalize the word
    Alt + d - Delete word
    Alt + f - Move forward
    Alt + l - Make word lowercase
    Alt + n - Search the history forwards non-incremental
    Alt + p - Search the history backwards non-incremental
    Alt + r - Recall command
    Alt + t - Transpose the current word with the previous
    Alt + u - Make word uppercase
    Alt + back-space - Delete backward from cursor
 
## Ports Bounce (Пробрасывание портов)
    1) w -n porta-one
    /home/gonzo/prtunnel-0.2.1/prtunnel -D -t direct -T /32 3389   3389
    killall -9 prtunnel
    2) bounce [-a localaddr] [-p 3389] machine 3389

* [**prtunnel** on github](https://github.com/joshb/prtunnel)

## Apache
    sudo vi /usr/local/etc/apache/httpd.conf
    ps ax | grep httpd
    sudo /usr/local/etc/rc.d/apache.sh stop|start
    apachectl (start|stop|restart|fullstatus|status|graceful|configtest|help)
    tail -f /var/log/httpd-error.log

## Examples of complex shell commands
#### Using *find* command 
    # Find all folders with name contain '_c' and execute chmod 777
    find . -type d | grep -i _c | xargs chmod 777

    # Find 'use' in all *.pm files
    find . -type f -name '*.pm' | xargs grep 'use'

    # Use '-exec' instead of xargs. It can be terminated with '\;' or '+'
    pbrun find . -exec chown user:group {} \;
    pbrun find . -exec chmod 775 {} +

    # Exclude dir1, dir2 and dir3
    find . -type d \( -name dir1 -o -name dir2 -o -name dir3 \) -prune -o -print
    find . -type d \( -name perl5 -o -name .svn -o -name .ssh -o -name log \) -prune -o -print | xargs grep -in 'word'

    # Find all files where one of bits is not set
    find /sbclocal/dyn/SASSE/LWC/ \( ! -perm -664 \) -ls

#### Change permissions and owner recursively 
    pbrun chmod -R a+r,ug+w /sbclocal/dyn/SASSE/LWC
    pbrun chown -Rh user:group /sbclocal/dyn/SASSE/LWC

#### Highlight 'aaa' and 'bbb' by color
    tail -f /var/log/messages | perl -pe 's/(aaa|bbb)/\e[0;36;10m$&\e[0m/g'

#### Icrement ID and save in new file
    perl -pln -E '$_ =~ s/([0-9])/$1+1/e if $_ =~ /Argument ID="[0-9]"/' Commands.xml  > Commands.xml.new

#### Using *for* operator
    # Execute command on several hosts
    for z in host1 host2 host3 ; do echo $z && pbrun -h $z grep -c 'pattern' /full/path/to/file.pm ; done

    # Copy all modified files
    for file in $(svn status | awk '/^M/ {print $2}') ; do cp $file /var/tmp/ ; done

#### Get link target directory
    ls -l /path/to/link | sed 's/.*-> \(.*\)/\1/'

#### Getting rid of Zombies 
on Solaris: http://www.c0t0d0s0.org/archives/4778-Less-known-Solaris-features-Getting-rid-of-Zombies.html

    ps -ecl | grep -w 'Z' | awk '{print $4}' | xargs preap

on Linux: http://www.cyberciti.biz/tips/killing-zombie-process.html

    ps aux | awk '{ print $8 " " $2 }' | grep -w Z

#### Killing old (> 1 hour running) Unix processes (pbrun|ssh):
http://itknowledgeexchange.techtarget.com/itanswers/killing-old-unix-processes/

    ps -o etime,user,pid,args -u root | egrep ^"[ ]*[0-9]+-" | egrep -v ^"[ ]*[1-5]-" | egrep "pbrun|ssh" |  awk '{print $3}' | xargs kill -9

#### Transfer file /tmp/FILE from host2 to host3, commands run from host1:
    pbrun -a  # sets your kerberos credentials to be cached for use by pbrun
    pbrun -h host2 su <username> -c uuencode /tmp/FILE /tmp/FILE | pbrun -h host3 su <username> -c uudecode
