# Welcome to the tuto_for_noobs wiki!

## Mattermost

### Update mattermost on a VPS

* session opening
open your terminal
connect to your ssh 

* get last version
wget https://releases.mattermost.com/4.1.0/mattermost-team-4.1.0-linux-amd64.tar.gz
explore mattermost website for latest version number

* Stop mattermost service
sudo service mattermost stop

* Back up the config.json file within mattermost
(with cyberduck for example)

* Extract the files
tar -xvzf mattermost-team-4.1.0-linux-amd64.tar.gz

* Copy new files to mattermost opt/
cp -r mattermost /opt

* Replace config.json by the backed up one
(with cyberduck for example)

* Restart mattermost
sudo service mattermost start