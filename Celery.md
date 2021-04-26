# Celery

purge --queues celery-knaps-dev --force %% celery -A knaps worker -l warning

celery -A knaps worker -l warning

# Redis

Install redis-server

sudo apt-get install redis-server

$ redis-cli

