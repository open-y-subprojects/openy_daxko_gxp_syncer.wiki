In Progress

### Preparation phase

- Enable modules - todo

```
drush en openy_daxko_gxp_syncer
drush en openy_mappings_feature
```

- Create location mapping
Go to /admin/openy/settings/mappings/mapping/add
Create a mapping between Branch node and Groupex Location ID
Save it

- Set configuration - todo

Create Program node with title "Health and Fitness" ( could be any title you need )
Create Program subcategory node with Title "Group Excercise Classes" ( could be any title ) with reference to Program "Health and Fitness", created above.
Save node ID for use in below forms
Visit /admin/config/system/openy-daxko-gxp-syncer
Fill in 
- Daxko client id
- Daxko passwd/secret/token
- Reference to Program Subcategory

Visit /admin/openy/integrations/groupex-pro/gxp
Fill in
- Reference to Program Subcategory
( other fields if you need support for previous syncer )

- Add content - todo

### 2) Enable new Syncer and add to cron.d

* `drush en openy_daxko_gxp_syncer` - enable new syncer
* `drush yn-sync:en openy_daxko_gxp_syncer.qsyncer` - eneable new syncer with queue support
* `drush yn-sync:en openy_daxko_gxp_syncer.cleaner_all` - enable cleaner for new syncer
* `drush -vv yn-sync openy_daxko_gxp_syncer.qsyncer` - run every 30 minutes with cron.d
* `drush -vv queue-run openy_daxko_gxp --time-limit 60` - run every 3 minutes with cron.d
* `drush queue:list` - to get current count of batch items
