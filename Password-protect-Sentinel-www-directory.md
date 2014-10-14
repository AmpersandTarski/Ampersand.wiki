The following should be done from the ```sentinel``` account on sentinel.tarski.nl. We assume the passwords are kept in ```/home/sentinel/nvwa.htpasswords```, but this can be any file, as long as it's not reachable by the www server.

First, create a ```.htaccess``` file in the directory that needs protection (e.g. ```git/sentinel/www/ampersand/NVWA/```):

    nano git/sentinel/www/ampersand/NVWA/.htaccess

Paste the contents below, followed by **CTRL-x** and **y**.

    AuthName "Secure Area"
    AuthType Basic
    AuthUserFile /home/sentinel/nvwa.htpasswords
    require valid-user

Create an empty password file:

    touch /home/sentinel/nvwa.htpasswords

And add each user with:

    htpasswd /home/sentinel/nvwa.htpasswords USERNAME

(Instead of using ```touch```, it is also possible to add ```-c``` to the first call of ```htpasswd```)