#Linux user and Permisson Management Project

##
This project demonstrates Linux user management,file
ownership,directory permissons,and access control using basic
Linux commands

## skills Demonstrated
-user Mangement
-File Permissions
-Ownership management
-Directory Navigation
-Linux command line

## Command Used


```bash
mkdir Secure_workspace
cd secure-workspace
mkdir source_code logs backup confidential test_reports

sudo useradd developer
sudo useradd tester
sudo useradd guest

sudo passwd developer
sudo passwd tester
suod passwd guest

sudo chown developer source_code
sudo chown tester logs
sudo chown developer backup
sudo chown guest confidential
sudo chown tester test_reports

sudo chmod u=rwx,g=rx,o=rx source_code
sudo chmod u=rwx,g=rx,o=rx logs
sudo chmod r=rx,g=r,o-r backup
sudo chmod u=rwx,g=rwx,o=rx confidential
sudo chmod u=rwx,g=rx,o=rx test_reports

su -developer
touch test.txt

su -tester
touch tester.txt

su -guest
touch guest.txt

ls -l
pwd
whoami
```

## Project Structures
-Created mulitiple Linux users
- Assigned passwords to users
-Changed ownership using chown
-Managed permissions using chmod
-Verified acess using different user accounts
_participated Linux file system security concepts
