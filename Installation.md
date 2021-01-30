# Platforms:
* [Windows and Linux ](https://github.com/shadowlaw/auto-mailer/blob/master/README.md)
* [Docker](#docker)

## Docker
### Using `docker run`
Creating and running the container
```
docker run -d \
	--name=auto-mailer \
	-v <path-to-watch-folder>:/etc/opt/auto-mailer/watch-folder \
	-v <path-to-logs-folder>:/etc/opt/auto-mailer/app/logs \
	-v <path-to-email-template-folder>:/etc/opt/auto-mailer/app/assets/message_data/email \
	-v <path-to-config-folder>:/etc/opt/auto-mailer/app/config \
	shadowless/auto-mailer 
```

### Using `docker-compose` 
Create a docker-compose.yaml file with the following content:
```
version: '3'
services:
  auto-mailer:
    image: shadowless/auto-mailer
    container_name: auto-mailer
    restart: unless-stopped
    volumes:
	  - <path-to-watch-folder>:/etc/opt/auto-mailer/watch-folder 
	  - <path-to-logs-folder>:/etc/opt/auto-mailer/app/logs 
	  - <path-to-email-template-folder>:/etc/opt/auto-mailer/app/assets/message_data/email 
	  - <path-to-config-folder>:/etc/opt/auto-mailer/app/config 
	  
```

Create and start the container with the following command:
```
docker-compose up -d
```

