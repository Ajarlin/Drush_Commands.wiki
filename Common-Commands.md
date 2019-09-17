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