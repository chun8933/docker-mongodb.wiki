docker run --name mongodb \
-e MONGO_INITDB_ROOT_USERNAME=<USERNAME> \
-e MONGO_INITDB_ROOT_PASSWORD=<PASSWORD> \
-v /mnt/mongodb:/data/db \
--network bridge \
-p 27017:27017 \
-d \
mongo:latest