Old ubuntu install log. This was constructed over a period of 4 years, so there might be small inconsistencies, but it will be a good guide if we need to reinstall sentinel.tarski.nl.

Open Terminal
add new user and (in second step) give that user admin rights

    sudo adduser sentinel
    sudo adduser sentinel admin


    sudo apt-get update
           (gets stuck on 0%, and suddenly finishes after a couple of minutes)
 
     sudo apt-get install openssh-server
 

ssh-keygen -t rsa
           (3x enter: default location, empty passphrase, empty passphrase)
           (Only necessary to create .ssh directory with correct permissions)

in Firefox: http://download.oblomov.com/authorized_keys
 Save file in home directory

chmod 600 authorized_keys
mv authorized_keys .ssh

Add public key (~/.ssh/id_rsa.pub) to sentinel repository on GitHub
 
Apache PHP and MySQL (http://connectwww.com/how-to-install-and-configure-apachephpmysql-and-phpmyadmin-on-ubuntu/727/)
sudo apt-get install apache2
sudo apt-get install php5 libapache2-mod-php5
sudo /etc/init.d/apache2 restart
sudo apt-get install mysql-server
    (password empty, paar keer)
sudo apt-get install phpmyadmin
    (kies apache2, no)
sudo cp /etc/phpmyadmin/apache.conf /etc/apache2/conf.d

Allow empty password for mysql:  (probably no longer necessary now we have passwords on all databases)
sudo nano /etc/phpmyadmin/config.inc.php 
$cfg['Servers'][$i]['AllowNoPassword'] = TRUE;
sudo /etc/init.d/apache2 restart
check http://linux machine/phpmyadmin/


Add these two lines to .profile:
  # add cabal bin for ghc
  PATH="$HOME/.cabal/bin/:$PATH"



--------- Haskell:
#apt-get haskell is not recent enough, instead, follow http://www.haskell.org/platform/linux.html
(Don't like unpacking at root, so we do it in a separate directory and move the haskell directories after that)

wget http://www.haskell.org/platform/download/2014.2.0.0/haskell-platform-2014.2.0.0-unknown-linux-x86_64.tar.gz
sudo tar xvf haskell-platform-2014.2.0.0-unknown-linux-x86_64.tar.gz
sudo mv usr/local/haskell/ghc-7.8.3-x86_64 /usr/local/haskell
sudo /usr/local/haskell/ghc-7.8.3-x86_64/bin/activate-hs
sudo rm -rf /home/sentinel/usr
rm haskell-platform-2014.2.0.0-unknown-linux-x86_64.tar.gz

--------- Ampersand:
git config --global user.name "Ampersand Sentinel"
git config --global user.email stef.joosten@ou.nl

mkdir ~/git
cd ~/git
git clone git@github.com:AmpersandTarski/ampersand.git
git clone git@github.com:AmpersandTarski/prototype.git
git clone git@github.com:AmpersandTarski/ampersand-models.git
git clone git@github.com:AmpersandTarski/sentinel.git

Prototype depends on HDBC-odbc package, which needs an odbc c library
sudo apt-get install unixodbc-dev
sudo /etc/init.d/apache2 restart


sudo apt-get install graphviz
sudo apt-get install texlive-full

--------- SSH access:
Put public keys (~/.ssh/id_rsa.pub) from computers that need access to sentinel in ~/.ssh/authorized_keys of the respective home directories (most likely /home/sentinel and /home/USERNAME), and disable password access:

sudo nano /etc/sshd_config
add these three lines to disable logging in with username & password (which is too unsafe)

ChallengeResponseAuthentication no
PasswordAuthentication no
UsePAM no


--------- Sentinel:

Calling and compiling the sentinel through apache requires php to first execute a script as root, which the executes a script as sentinel. This is rather awkward and not very secure. A better way most likely exists but has not been found in the available time.


Make a symbolic link for the Sentinel/www directory in /var/www on the test server

sudo ln -s /home/sentinel/git/sentinel/www /var/www/sentinel

and also for the output directory for generated prototypes

sudo ln -s /home/sentinel/git/sentinel/www/ampersand/ /var/www/ampersand

Make sure that the generated runSentinel.log.txt can be written by both crontab-spawned runSentinel and php-spawned runSentinel (run as different users)

sudo touch /home/sentinel/git/sentinel/www/logs/runSentinel.log.txt
sudo chmod ugo+rwx /home/sentinel/git/sentinel/www/logs/runSentinel.log.txt
  
make crontab entries for runSentinel: 
---------------------------------------------------------------------
# for real, every night at 5 (once a week, delete the sandbox)
0 5 * * sun $HOME/git/sentinel/scripts/crontabRunSentinel --deleteSandbox
0 5 * * mon-sat $HOME/git/sentinel/scripts/crontabRunSentinel

# for testing, every two minutes
#*/2 * * * * $HOME/git/sentinel/scripts/crontabRunSentinel
---------------------------------------------------------------------


sudo visudo      and add these lines:
---------------------------------------------------------------------
# allow apache to run php as root
www-data ALL=NOPASSWD: ALL
---------------------------------------------------------------------


sudo nano /var/www/.htaccess
---------------------------------------------------------------------
Options +FollowSymLinks
RewriteEngine on
RewriteRule ^()$ /www/sentinel.php [R=300,L]
---------------------------------------------------------------------

sudo nano /etc/apache2/sites-available/default
and change "AllowOverride None" to "AllowOverride All" in <Directory /var/www/>


_Not entirely sure if this one is necessary:_
sudo a2enmod rewrite

sudo /etc/init.d/apache2 restart


The sentinel can now be compiled and run through the web interface

http://sentinel.oblomov.com/www/sentinel.php

We don't use index.html, so sentinel.tarski.com allows us to see the directory in the web browser.
