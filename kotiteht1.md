# Kotitehtävä h1.

## Tehtävänanto:
a) Kaksi resurssia. Tee ja testaa moduli, joka käyttää ainakin kahta eri resurssia (esim. file ja package).

## Tulokset / Raportti
Heti alkuun pahoittelut karmeasta ulkonäöstä. Raportin kirjoittaminen GitHubiin ei ollutkaan niin helppoa kuin sitä aluksi luuli. Tänä iltana mennyt enemmän aikaa GitHubin opettelussa kuin itse kotitehtävän teossa.

## Stepit
Avataan terminaali.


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



toni@xubuntu64:/etc/puppet/modules$ cd homework/
toni@xubuntu64:/etc/puppet/modules/homework$ pwd
/etc/puppet/modules/homework
toni@xubuntu64:/etc/puppet/modules/homework$ mkdir manifests
mkdir: cannot create directory ‘manifests’: Permission denied
toni@xubuntu64:/etc/puppet/modules/homework$ sudo mkdir manifests
[sudo] password for toni: 
toni@xubuntu64:/etc/puppet/modules/homework$ ls
manifests
toni@xubuntu64:/etc/puppet/modules/homework$ cd manifests/
toni@xubuntu64:/etc/puppet/modules/homework/manifests$ ls
toni@xubuntu64:/etc/puppet/modules/homework/manifests$ sudo nano init.pp
toni@xubuntu64:/etc/puppet/modules/homework/manifests$ ls
init.pp
toni@xubuntu64:/etc/puppet/modules/homework/manifests$ ls -la
total 12
drwxr-xr-x 2 root root 4096 huhti  4 23:00 .
drwxr-xr-x 3 root root 4096 huhti  4 23:00 ..
-rw-r--r-- 1 root root   21 huhti  4 23:00 init.pp
toni@xubuntu64:/etc/puppet/modules/homework/manifests$ 




toni@xubuntu64:/etc/puppet/modules/homework/manifests$ sudo nano init.pp 
toni@xubuntu64:/etc/puppet/modules/homework/manifests$ puppet apply -e homework
Error: Could not parse for environment production: Syntax error at end of file at line 1 on node xubuntu64.bb.dnainternet.fi
Error: Could not parse for environment production: Syntax error at end of file at line 1 on node xubuntu64.bb.dnainternet.fi
toni@xubuntu64:/etc/puppet/modules/homework/manifests$ 


## Lopputulos
Eihän tämä vielä toimi. Syntaksiterroria tulee.


