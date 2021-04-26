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

Allow Schedules APP to work with unpublished Sessions
Run 2 commands

```sh
drush cset -y openy_session_instance.settings allow_unpublished_references 1
drush cset -y openy_repeat.settings allow_unpublished_references 1
```

**If you need to have published nodes in your system, comment out  [line of code](https://github.com/open-y-subprojects/openy_daxko_gxp_syncer/blob/main/src/syncer/SessionManager.php#L248).**

- Add content - todo

### 2) Enable new Syncer and add to cron.d

* `drush en openy_daxko_gxp_syncer` - enable new syncer
* `drush -vv yn-sync:en openy_daxko_gxp_syncer.qsyncer` - eneable new syncer with queue support
you should see ``` [info] Syncer openy_daxko_gxp_syncer.qsyncer activated. ``` message
* `drush -vv yn-sync:en openy_daxko_gxp_syncer.cleaner_all` - enable cleaner for new syncer
you should see ```[info] Syncer openy_daxko_gxp_syncer.cleaner_all activated.``` message
* `drush -vv yn-sync openy_daxko_gxp_syncer.qsyncer` - run every 30 minutes with cron.d
You should see messages like below

```
 [notice] [FETCHER] Fetch data from daxko groupex api. Begin date: 2021-04-26, End date: 2021-05-10 [0.59 sec, 41.14 MB]
 [debug] [FETCHER] Trying to get data for location West YMCA with groupex id 26 [0.62 sec, 44.94 MB]
 [debug] [FETCHER] Location West YMCA with groupex id 26 has 297 schedules. [2.69 sec, 46.54 MB]
 [debug] [FETCHER] There are 297 schedules from api for processing [2.69 sec, 46.56 MB]
 [debug] [QUEUEMANAGER] There are 297 schedules to process. [3.03 sec, 46.91 MB]
 [debug] [QUEUEMANAGER] There are 0 sessions to delete. [3.03 sec, 46.91 MB]
 [debug] [QUEUEMANAGER] There are 297 sessions to create. [3.03 sec, 46.91 MB]
 [debug] [QUEUEMANAGER] There are 0 sessions to update. [3.03 sec, 46.91 MB]
```

* `drush -vv queue-run openy_daxko_gxp --time-limit 60` - run every 3 minutes with cron.d
You should see a progress, ending with 

```
...
[debug] [GXP_DAXKO_QUEUE] Created session 926|Open Gym with Daxko id 12131448051021. [25.62 sec, 68.12 MB]
 [info] Processing item 364 from openy_daxko_gxp queue. [25.64 sec, 68.12 MB]
 [debug] [GXP_DAXKO_QUEUE] Created session 927|Open Gym with Daxko id 12131450051021. [25.87 sec, 68.46 MB]
 [info] Processing item 365 from openy_daxko_gxp queue. [25.89 sec, 68.46 MB]
 [debug] [GXP_DAXKO_QUEUE] Created session 928|ForeverWell Events with Daxko id 12149312051021. [26.02 sec, 68.8 MB]
 [info] Processing item 366 from openy_daxko_gxp queue. [26.03 sec, 68.8 MB]
 [debug] [GXP_DAXKO_QUEUE] Created session 929|Open Gym with Daxko id 12112489051021. [26.13 sec, 69.14 MB]
 [info] Processing item 367 from openy_daxko_gxp queue. [26.14 sec, 69.14 MB]
 [debug] [GXP_DAXKO_QUEUE] Created session 930|Open Gym with Daxko id 12096557051021. [26.22 sec, 69.48 MB]
 [info] Processing item 368 from openy_daxko_gxp queue. [26.23 sec, 69.48 MB]
 [debug] [GXP_DAXKO_QUEUE] Created session 931|BodyPump® with Daxko id 11706862051021. [26.31 sec, 69.82 MB]
 [info] Processing item 369 from openy_daxko_gxp queue. [26.31 sec, 69.82 MB]
 [debug] [GXP_DAXKO_QUEUE] Created session 932|Defend Together with Daxko id 11915717051021. [26.38 sec, 70.16 MB]
 [success] Processed 297 items from the openy_daxko_gxp queue in 25.85 sec. [26.38 sec, 70.16 MB]
```


* `drush -vv queue:list` - to get current count of batch items

You should see a list of queues like

```
...
 [debug] Try to validate bootstrap phase 0 [1.06 sec, 38.76 MB]
 ------------------------------------------ ------- --------------------------------- 
  Queue                                      Items   Class                            
 ------------------------------------------ ------- --------------------------------- 
  entity_reference_revisions_orphan_purger   0       Drupal\Core\Queue\DatabaseQueue  
  media_entity_thumbnail                     0       Drupal\Core\Queue\DatabaseQueue  
  openy_daxko_gxp                            0       Drupal\Core\Queue\DatabaseQueue  
  social_posts_facebook_queue_worker         0       Drupal\Core\Queue\DatabaseQueue  
  social_posts_instagram_queue_worker        0       Drupal\Core\Queue\DatabaseQueue  
  social_posts_twitter_queue_worker          0       Drupal\Core\Queue\DatabaseQueue  
  social_posts_linkedin_queue_worker         0       Drupal\Core\Queue\DatabaseQueue  
 ------------------------------------------ ------- --------------------------------- 
```

Where openy_daxko_gxp shows remaining items to be synced.
When Syncer has a lot of items in queue it'll automatically split it to chunks in order to proceed excess items next run.
