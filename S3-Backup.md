## To run S3 Backup

1. cd `fossology/utils/backup/S3/`
2. Use something like tmux or screen, because the backup will take a while depending on the data you're transfering, cpu power and the connection speed you got available to S3.
3. Make sure, you are running with sudo permissions and execute the fo-backup-s3 or fo-restore-s3 script

### Proxy
* If you're mainly using a proxy, make sure you connect to S3 directly as proxies can be unreliable
* The script is going to download the Amazon S3 Tool from the offical Python PIP repositories. If your python environment is setup to use a proxy, you can run the ./install script first to avoid changing the configuration of your python instance first  