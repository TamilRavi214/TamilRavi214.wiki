Welcome to the TamilRavi214 wiki!

Linux User addition steps

1. To add new user
   sudo useradd <username>
   -m - with default home directory
   -d <path> - customized path for home directory
   -s </bin/bash or /bin/csh> - defualt shell
2. To set passwd 
   sudo passwd <username>
   -e - will force the user to set the password at first time login

3. To change the user group
   sudo usermod -aG <groupname> <username>
   -g <primarygroup name> - to change the primary group name
   -a -G <secondary group anme> - to change the secondary group name

 