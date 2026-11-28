# Linux

Common Linux administration and troubleshooting commands.

## Quick reference
- Use least privilege; avoid `chmod -R 777`.
- Use `sudo` only when needed and inspect ownership before changing it.
- Keep credentials out of shell history and scripts.

## Notes

```sh
pwd; ls -la
find . -type f -name '*.log'
grep -Rni --include='*.conf' 'listen' /etc
systemctl status nginx
journalctl -u nginx --since today
df -h; du -sh /var/log
```

Use `chmod` for narrowly scoped permissions and `chown` for ownership. `/etc/passwd` contains account metadata; `/etc/shadow` contains protected password hashes and must not be exposed.

## Documentation
- [https://man7.org/linux/man-pages/](https://man7.org/linux/man-pages/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

Mysql server username/password
root/dummy-password
to change pass ->
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'dummy-password';


sudo mysqldump -u root -p --all-databases > /home/nagamaiah/Desktop/alldbs.sql
sudo mysql -u root -p < /home/pradnyankur/Desktop/alldb.sql

# Unsafe legacy example: do not make a web directory world-writable.
sudo chmod -R 777 /var/www/html

### Give the web server user ownership of the Laravel files
RUN chown -R www-data:www-data /var/www/html/


change the ownership to my user instead of root user.
sudo chown -R $USER:$USER /var/www
sudo chown -R nagamaiah:nagamaiah /var/www/html    (changes ownership from root user to nagamaiah user)
sudo chown -R owner:group
______________________________________________________________________________________________________________
/*** To find a file & directory in linux ***/

find /path/ -type f -name file-to-search
The path can also be / or . which represent `root` and `current` directory, respectively.
find . -type f -name '*.html'
sudo find  /var/www/html -type f -name *.html (file name ends with)
sudo find  /var/www/html -type f -name *e.blade.php (file name ends with e.blade.php)
sudo find  /var/www/html -type f -name *.json (with .json extension files)
sudo find /var/www/html -type f -name *.conf
sudo find /etc  -type f -name *p.ini  (file ends with p.ini)
sudo find  /var/www/html -type f -name docker*   (file name starts docker)
sudo find /etc -type f -name php.ini
sudo find /etc -type d -name apache* (directory name starts with apache)
sudo find /etc -type d -name apache2
sudo find /etc -type d -name php*  (directory name starts with php)

To search for hidden files
sudo find /etc -type f -name ".*"  (starts with period char)
sudo find /etc -type f -name ".p*" (hidden file starts with p char)

To search with file sizes
sudo find /var/www/html -size +10M  (more than 10mb)
sudo find /var/www/html -size -10M  (less than 10mb)
sudo find /var/www/html  -type f -size +10M

Gigabytes (GB)	 Megabytes (MB) decimal	 Megabytes (MB) binary
1 GB	           1,000 MB	             1,024 MB

The smallest unit of binary information, equal to a single 0 or 1
1 byte = 8 bits

G: GigaBytes.
M: MegaBytes.
K: KiloBytes
B: bytes.
b: bits

Search files by modification time
find /path -name "*.txt" -mtime -10
-mtime +10 means you are looking for a file modified 10 days ago.
-mtime -10 means less than 10 days.
-mtime 10 If you skip + or – it means exactly
______________________________________________________________________________________________________________


cd /etc/php/8.1/apache2
php.ini change settings here...
sudo vim php.ini
insert
esc  and write and quite   :wq
to change php.ini settings


// ini_set('display_errors', 1);
// ini_set('display_startup_errors', 1);
// error_reporting(E_ALL);
GitHub token: use `gh auth login`; never store it in notes.


---------------------------------------------------------------------
		Linux users and groups

### To show current user
whoami

### adduser new user
sudo adduser <username>
demo-user/dummy-password

### to list all users
cat /etc/passwd

### to list users hashed password
sudo cat /etc/shadow

### useradd  lazy command
sudo useradd testuser

### change permissions if required
sudo chmod -R 755 priyanshi/

### to switch user to root
sudo su -
root@nagamaiah

### to switch uset back
sudo su - nagamaiah
nagamaiah@nagamaiah

-------------------------------------------------------------------------
		Symbolic Links in linux
1. Symbolic links (also known as soft links) are a type of file in a file system that acts as a pointer to another file or directory.
2. symbolic link contains a reference to a file or directory.
3. target and link path are absolute paths.

ln -s /path/to/file /path/to/symlink
ln -s EXISTING_FILE_OR_DIRECTORY SYMLINK_NAME
ln -s <target> <link_name>


ln -s /home/nagamaiah/MyFiles/ /home/nagamaiah/Desktop/files


-----------------------------------------------------------------------------
		zip and unzip

sudo apt-get install zip
sudo apt-get install unzip

zip -r test.zip /var/www/test
unzip test.zip /var/www/test

zip -r /home/nagamaiah/Desktop/nag.zip  /var/www/html/php-projects/php-redis/


cat names | awk '{printf "'\''%s'\'', ", $0}' | paste -sd ","

-------------------------------------------------------------------------
cp -- Copy

cp

scp -- Secure Copy

scp files_to_copy username@server_ip:path_on_server
scp -r ./build/* username@server_ip:/var/www/your_domain/html

mv -- move

sudo -- SuperUser DO
	"root" is the actual name of the administrator account. "sudo" is a command which allows ordinary users to perform administrative tasks
	Sudo stands for SuperUser DO and is used to access restricted files and operations. By default, Linux restricts access to certain parts of
	the system preventing sensitive files from being compromised


Rename Files with the mv Command
mv [options] [current file name] [new file name]
mv example1.txt example2.txt

On many Linux distributions, the rename command is not available by default.
For Ubuntu and Debian, use sudo apt install rename


_______________________________________________________________________________________________________________________

/*** service vs systemctl commands ***/

1. SysVInit is the classic initialization process in Linux. The initialization process relies on the individual service to install
   relevant scripts on the /etc/init.d directory. The service command is used for running init scripts from the terminal.
	service SCRIPT COMMAND
	service mysql status
	/etc/init.d/mysql status
	service mysql stop
	service mysql restart
	/etc/init.d/mysql restart
	service apache2 status
	service nginx stop
	service nginx restart
	service docker status

2. SystemD, on the other hand, is a recent initialization system that aims to replace SysVInit. The systemctl command is the entry
   point for users to interact and configures the SystemD.
	systemctl start nginx
	systemctl stop nginx
	systemctl restart nginx
	systemctl restart apache2
	systemctl status  apache2
	systemctl status docker
	systemctl restart docker
	systemctl status mysql


-----------------------------------------------------------------------------------------------------

php -m | grep pdo
php -m | grep PDO
php -m | grep -i pdo
php -m | head -5
php -m | tail -6
php -m | grep xml
php -m | grep -i  xml

ls -la | head -5
ls -la -t | head -6

head -10 .bashrc
tail -10 .bashrc

We can create alias or shortcut in .bashrc file
alias ll='ls -alF'
alias connect-sez='openvpn --config sez-vpn-linux.ovpn'

Apply .bashrc Changes:
source ~/.bashrc


to copy and replace text to a file (Overwrite Mode)
echo "something" > user.sh

to copy and append text to file (Append Mode)
echo "something elseee" >> user.sh

-------------------------------------------------------------------------------------------------------
	Vim editor shortcuts
yy - copy current line
p - paste
yyp - duplicate line
dd - remove current line
o - enter new empty line
gg - go to top of the file
G - go to end of the file
u - undo
Ctrl+r  - redo undo
/pattern - to search for a pattern
n - next line after search
N - previous line after search
:%s/old/new/g - Replace all occurrences of old with new in the entire file.
:s/old/new/g - Replace all occurrences of old with new in the current line.
:%s/old/new/gc - Replace all occurrences of old with new in the entire file with

:wq (or) :x  - write and quite
q - only quit
q! - Quit Vim without saving changes

:set number - Absolute Line Numbers
:set nonumber - disable numbers
:set number! - toggle numbers

:set relativenumber - Relative Line Numbers
:set norelativenumber - disable the relative line numbering

:line_number - go to line
:1006 - go to 1006 line

Vim editor settings file
vim ~/.vimrc
