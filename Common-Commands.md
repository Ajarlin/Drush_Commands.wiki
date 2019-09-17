**Download the latest recommended module release from the drupal site**
```
drush dl --select module-name 
```

**See if a module is enabled**
```
drush pm-list --status=enabled | grep module_name
```

**See all contrib and custom modules that are enabled**
```
drush pm-list --type=Module --no-core --status=enabled
```

**Update the Core**
```
drush @mysite up drupal
```
**See All details about the site**
```
drush status
```
**Export a backup of the database.**
```
 drush sql-dump | gzip --stdout > filename.sql.gz
```

**Create a user account**
```
drush user-create <user-name> --mail="user@domain.com" 
```

**Set a user password**
```
 drush upwd --password="asdf" admin 
```