## Create image and run the image in a container
`docker-compose up --build`

## Tag image and upload to Docker Hub
Tag image with: `docker tag [Image OD] mrgottham/osdevgrp:websites`<br>
Push image with: `docker push mrgottham/osdevgrp:websites`

## Create container in Azure (downloading from Docker Hub)
`az container create --resource-group [Resource group name] --name websites-osdevgrp --image mrgottham/osdevgrp:websites --registry-login-server index.docker.io --registry-password [Registry password] --registry-username [Registry username] --dns-name-label websites-osdevgrp --memory 0.5 --ports 80 443`