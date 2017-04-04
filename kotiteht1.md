Kotitehtävä h1.

a) Kaksi resurssia. Tee ja testaa moduli, joka käyttää ainakin kahta eri resurssia (esim. file ja package).

Ensteks avataan Terminaali

cd /etc/

toni@xubuntu64:~$ cd /etc/puppet/modules/
toni@xubuntu64:/etc/puppet/modules$ ls
hellotoni  uusimoduli
toni@xubuntu64:/etc/puppet/modules$ mkdir h1
mkdir: cannot create directory ‘h1’: Permission denied
toni@xubuntu64:/etc/puppet/modules$ sudo mkdir
[sudo] password for toni: 
mkdir: missing operand
Try 'mkdir --help' for more information.
toni@xubuntu64:/etc/puppet/modules$ mkdir --help
Usage: mkdir [OPTION]... DIRECTORY...
Create the DIRECTORY(ies), if they do not already exist.

Mandatory arguments to long options are mandatory for short options too.
  -m, --mode=MODE   set file mode (as in chmod), not a=rwx - umask
  -p, --parents     no error if existing, make parent directories as needed
  -v, --verbose     print a message for each created directory
  -Z                   set SELinux security context of each created directory
                         to the default type
      --context[=CTX]  like -Z, or if CTX is specified then set the SELinux
                         or SMACK security context to CTX
      --help     display this help and exit
      --version  output version information and exit

GNU coreutils online help: <http://www.gnu.org/software/coreutils/>
Full documentation at: <http://www.gnu.org/software/coreutils/mkdir>
or available locally via: info '(coreutils) mkdir invocation'
toni@xubuntu64:/etc/puppet/modules$ sudo mkdir homework
toni@xubuntu64:/etc/puppet/modules$ ls
hellotoni  homework  uusimoduli
toni@xubuntu64:/etc/puppet/modules$ 
