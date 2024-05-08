## Grafana and Loki memory issues
During the last couple of months we have faced some issues with the diskspace  getting exhausted. At first we made a hot fix deleting the logs, followed by setting up a cronjob deleting the logs every 12th hour. 
Fast this seemed to give some other issues, and the disk became full. 
We used the recovery console on DigitalOcean to access the Grafana-server. 

### Identifying the issue
There we could detect, that we had files that were deleted while still being open by processes and continued to use disk space. By running the cmd: `sudo lsof +L1`. we killed relevant processes by running the `sudo kill -HUP [PID]`. 
This freed up the memory on the disk of our server. 

We were now able to access our Grafana platform and ssh into the server again. 

### Mounting a volume and redirecting the data
Next point was to mount the volume we had on digitalocean. 
We stopped the Grafana server
`sudo systemctl stop grafana-server`

then we copied the Grafana data directory
`sudo rsync -av /var/lib/grafana /mnt/volume_fra1_02/`

we then updated the configuration file
`sudo nano /etc/grafana/grafana.ini`
Where we under [paths] updated the data path to '/mnt/volume_fra1_02/grafana'

Then we restarted the server
`sudo systemctl start grafana-server`


### Automating the mounting process
The last thing to do was to automate the process, so the volume will be mounted automatically when restarted. 
This was done by finding the UUID (Universal Unique Identifier).
`sudo blkid`

Editting the /etc/fstab -file
`sudo nano /etc/fstab`
Adding this line to the file: 
UUID=your-uuid /mnt/volume_fra1_02 ext4 defaults 0 2

Thereafter we tested the configuration, by rebooting the server and checking that everything was set up correctly. 


## Slow response on the /public-endpoint
Having the Grafana server being down, we could not monitor properly, but When visiting our running production application we concluded, that it was responding very slow. We looked into the query for fetching the tests from the database, and adjusted it to be more efficient, and secondly we looked at the indexing of the database, to optimise how to fetch data more efficiently. 
