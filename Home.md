# Welcome to the YAAS wiki!

## useful commands to run the automated tasks

### install rabbitmq-server
`sudo apt-get install rabbitmq-server`

### commands to run the service
`sudo systemctl enable rabbitmq-server`

`sudo systemctl start rabbitmq-server`

### commands to run celery
`celery -A YAAS worker -l info -B`


