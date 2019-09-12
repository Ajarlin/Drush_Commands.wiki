This wiki contains what I believe are important commands to use in terms of developing Drupal sites.

# Clear-cache
  If you're developing a **Drupal module(s)**, you will often have to clear the cache
  * **ex: adding a new menu item in a hook_menu**

    ``` command: drush cc all
    ```
     * For a specific one

     ```  drush cc 'name' 
     ```

# pm-list(pml)
  Displays a list of modules and themes that are available for the Drupal Site
  * **Useful to check if a particular module is enabled**

   ```drush
   command: drush pm-list 
   ```
     
     * To check if the module exists in the site

      ```drush
     commmand: drush pm-list | grep modulename 
      ```
     
     * If you don't remember the full name, grep will try to find something close to it
      
        ```drush
        ex: drush pm-list | grep media
        ```
        It will located Media, Media desk, multlimedia, ......

#Feature-update
  If you have a feature and you have to change something that is stored in the feature**(e.g you update a View)**, you will need to udpate it. 

      ```drush
      command: drush feature-update feature_name
      ```