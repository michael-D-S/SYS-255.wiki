Must be root or equivalent permission.

**`Create Users:`**
useradd (User name)

**`Create Groups:`**
groupadd (name of group)

**`Add Group members:`**
usermod -aG (group) (user to be added)

**`Adjust rwx directory permission:`**
chmod u-rwx (director name)

* -r =read
* -w =write
* -x =execute
* g- for groups 
* u- for users
* o- for others

**`Adjust rwx file permission:`**
chmod ugo-rwx (file path)