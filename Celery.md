# Celery

purge --queues celery-knaps-dev --force %% celery -A knaps worker -l warning

celery -A knaps worker -l warning

# Redis

Install redis-server, it should install rabbitmq for you too

sudo apt-get install redis-server

$ redis-cli

