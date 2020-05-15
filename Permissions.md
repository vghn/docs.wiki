# Permissions

```sh
# Reset all permissions
FOLDER=/data
sudo chown -R vlad:vlad $FOLDER
sudo find $FOLDER -type f -exec chmod 644 {} \;
sudo find $FOLDER -type d -exec chmod 755 {} \;

# Group permissions
FOLDER=/data
mkdir -p $FOLDER
chown -R :admins $FOLDER
chmod 775 $FOLDER
setfacl -R -m 'group:share:rwx' -m 'd:group:share:rwx' $FOLDER
getfacl $FOLDER
```
