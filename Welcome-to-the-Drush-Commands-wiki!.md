This wiki contains what I believe are important commands to use in terms of developing Drupal sites.

# Clear-cache
  If you're developing a **Drupal module(s)**, you will often have to clear the cache
  * **ex: adding a new menu item in a hook_menu**
  ```drush
     drush cc all
     * For a specific one
       drush cc 'name' 
  ```

# pm-list(pml)
  Displays a list of modules and themes that are available for the Drupal Site
