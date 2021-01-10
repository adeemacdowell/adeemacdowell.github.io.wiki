# Cron File

`crontab -e`

Insert:

`SHELL=/bin/bash`

`* * * * * bash /home/adee/dev/authweb2/scripts/crons/daily.sh`

# SH file

`#!/bin/bash`

`cd /home/adee/dev/authweb2`

`source venv/bin/activate`

`python -u manage_local.py cron_day`
