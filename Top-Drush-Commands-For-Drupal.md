This wiki contains what I believe are important commands to use in terms of developing Drupal sites.

# Clear-cache
  If you're developing a **Drupal module(s)**, you will often have to clear the cache
  * **ex: adding a new menu item in a hook_menu**

    ``` command: drush cc all```
     * For a specific one

     ```drush cc 'name'```

# pm-list(pml)
  Displays a list of modules and themes that are available for the Drupal Site
  * **Useful to check if a particular module is enabled**
 
```command: drush pm-list```
     
     * To check if the module exists in the site

      ```commmand: drush pm-list | grep modulename```
     
     * If you don't remember the full name, grep will try to find something close to it
      
        ```ex: drush pm-list | grep media```
       * It will located Media, Media desk, multlimedia, and so on

# Feature-update
  If you have a feature and you have to change something that is stored in the feature **(e.g you update a View)**, you will need to update it. 

```command: drush feature-update feature_name```

# Feature-revert
  If you make a change like in Feature-update, you can revert it
     
 ```drush feature-revert feature_name```

# Updatedb
  If you need to update the Database, **normally required if you update module code and that module needs to update the database**. 
         
```drush udpatebd```

# variable_get
  Allows you to see the value of a variable
          
```drush variable_get variable_name```

# pm-download
   If you need to download a new module.
   
```drush pm-download project_name```

# pm-enable & pm-disable
  To enable a recently download module/theme and to disable a particular module

```drush pm-enable project_name```
```drush pm-disable project_name```

# 
# pm-update pipe
   To update the Drupal core, **it also checks all projects for updates, and then displays a list of all those that are due an update**

```drush pm-update --pipe```

# Other Commands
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
