## 1. Fix the Git Error
- git config --global --add safe.directory "$PWD"

## 2. Check the Folder Owner
- ls -ld .

## 3. reset ownership back to www-data after pulling as root
- chown -R www-data:www-data .
