## Deployment plan for new Syncer with queue support

### Pre-deploy:
Add config on production:
* $config['openy_daxko_gxp_syncer.settings']['client_id'] = '';
* $config['openy_daxko_gxp_syncer.settings']['client_secret'] = '';

## 1) Disable and clean old Syncer

* `drush yn-sync:disable openy_pef_gxp_sync.syncer` - disable old syncer
* `drush pmu ynorth_gxp_spots_proxy` - disable spot proxy
* `drush yn-sync -vv openy_pef_gxp_sync.cleaner_run` - clean all the schedules

### 2) Enable new Syncer and add to cron.d

* `drush en openy_daxko_gxp_syncer` - enable new syncer
* `drush yn-sync:en openy_daxko_gxp_syncer.qsyncer` - eneable new syncer with queue support
* `drush yn-sync:en openy_daxko_gxp_syncer.cleaner_all` - enable cleaner for new syncer
* `drush -vv yn-sync openy_daxko_gxp_syncer.qsyncer` - run every 30 minutes with cron.d
* `drush -vv queue-run openy_daxko_gxp --time-limit 60` - run every 3 minutes with cron.d
* `drush queue:list` - to get current count of batch items

### Backup Plan to switch to old GXP Sync
## 1) Disable new Syncer and clean the schedules

* `drush yn-sync:disable openy_daxko_gxp_syncer.qsyncer` - disable new syncer
* `drush -vv yn-sync openy_daxko_gxp_syncer.cleaner_all` - clean all schedules
* `drush pmu openy_daxko_gxp_syncer` - uninstall new syncer module

## 2) Enable old Syncer

* `drush en ynorth_gxp_spots_proxy` - enable spot proxy module
* `drush yn-sync:en ynorth_gxp_spots_proxy.syncer` - enable sprot proxy syncer
* `drush yn-sync:en openy_pef_gxp_sync.syncer` - enable old syncer
* `drush yn-sync openy_pef_gxp_sync.syncer` - make sure it runs every 30 minutes with