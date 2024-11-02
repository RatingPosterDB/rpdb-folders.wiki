You can use Radarr and Sonarr webhooks to announce that posters need to be downloaded for new media. (by the RPDB Folders app)

## Radarr

- open the RPDB Folders web app
- press "Scan Settings"
- scroll down to "Scan Type"
- select "Radarr / Sonarr Webhooks"
- copy the "Radarr Webhook" URL
- open the Radarr web app
- from the left side navigation menu, choose Settings > Connect
- press the "+" button
- choose "Webhook" (should be at the end)
- you can leave the default "Notification Triggers" to the default options, just ensure that "On File Import" is also selected
- paste the "Radarr Webhook" URL (which was copied from RPDB Folders) in the "Webhook URL" field
- if you previously [set a password for RPDB Folders](https://github.com/RatingPosterDB/rpdb-folders/wiki/Advanced-Usage#security) then you should also write "rpdb" in the "Username" field and the RPDB Folders password in the "Password" field
- use the "Test" button to ensure that the webhook works
- "Save" the changes

## Sonarr

- open the RPDB Folders web app
- press "Scan Settings"
- scroll down to "Scan Type"
- select "Radarr / Sonarr Webhooks"
- copy the "Sonarr Webhook" URL
- from the left side navigation menu, choose Settings > Connect
- press the "+" button
- choose "Webhook" (should be at the end)
- you can leave the default "Notification Triggers" to the default options, just ensure that "On File Import" is also selected
- paste the "Sonarr Webhook" URL (which was copied from RPDB Folders) in the "Webhook URL" field
- if you previously [set a password for RPDB Folders](https://github.com/RatingPosterDB/rpdb-folders/wiki/Advanced-Usage#security) then you should also write "rpdb" in the "Username" field and the RPDB Folders password in the "Password" field
- use the "Test" button to ensure that the webhook works
- "Save" the changes

