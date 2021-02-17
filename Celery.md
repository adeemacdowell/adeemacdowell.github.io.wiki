purge --queues celery-knaps-dev --force %% celery -A knaps worker -l warning

celery -A knaps worker -l warning