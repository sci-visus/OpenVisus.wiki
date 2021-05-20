### Diagram


In this example, we are going to run an OpenVisus server inside a Docker container.
The datasets are stored in a shared (between the host and the Docker instance) directory.

The Apache server will run (under a `daemon` account) some workers that will use 
OpenVisus plugin to serve requests.

Default `HTTP/HTTPS` (`80/443`) ports will be mapped to `8080/443` to the external.

![[images/diagram.png]]

More complex cases require a front-facing load balancer with multi-server instances in the backend.


### Create a dataset directory

Create a dataset directory that will be used as a storage space to publish data:

```
# change as needed
DATASETS=/mnt/data/datasets
mkdir -p $DATASETS
```

Download a dataset to use just for testing and unzip it into the dataset directory:

```
cd $DATASETS
wget https://github.com/sci-visus/OpenVisus/releases/download/files/2kbit1.zip
unzip 2kbit1.zip -d ./2kbit1
rm -f 2kbit1.zip
```

Create a `visus.config` file to publish the new dataset 
(NOTE the prefix `/datasets` is the internal path used by Docker to mount `$DATASETS`):

```
cat <<EOF > $DATASETS/datasets.config
<visus>
  <ModVisus>
     <Dynamic enabled='false' filename='/datasets/datasets.config' msec='5000' />
  </ModVisus>
  <datasets>
    <dataset name="2kbit1" url="/datasets/2kbit1/visus.idx" />
  </datasets>
</visus>
EOF
```

### Dynamic datasets

If your config file is going to change at runtime
(i.e., you will add/remove datasets at runtime) just change the `Dynamic/enable` value to `true`.

In this way, the workers will watch in a background thread (in the example every 5 seconds) for `datasets.config` changes 
and will fire a reload event if needed.

### Fix file permissions

Fast way of fixing permissions, set `read-write` permissions to all datasets:

```
# change security as needed 
chmod -R a+rwX $DATASETS
```

Another possible way: assuming all the files in `$DATASETS` will be needed by apache,
you first need to find out all the groups owning the files

```
find $DATASETS -printf "%g %G\n" | sort | uniq 
```

Then you should create a custom Dockerfile adding the same groups (if not already in the container),
and add the `daemon` user (i.e., `apache` user) as a member of those groups so it will have permission
to access the files:

```
mkdir Docker
cd Docker

# CHANGE TAG AS NEEDED
TAG=1.2.124 

# here I am assuming you have two groups to add
cat <<EOF > Dockerfile
FROM visus/mod_visus:$TAG
RUN addgroup --gid <group-id-1> <group-name-1>
RUN addgroup --gid <group-id-2> <group-name-2>
RUN usermod -a -G <group-name-1>,<group-name-2> daemon 
EOF
```

Then you build the image:

```
sudo docker build --tag visus/example:$TAG .
```

Another way (not tested) is to directly add the groups from command line:

```
docker run --rm --group-add audio --group-add nogroup --group-add 777 busybox id

```


### (OPTIONAL) Enable password security


To enable password security:

```
# change username/password as needed
MODVISUS_USERNAME=visus
MODVISUS_PASSWORD=visus
htpasswd -nb  $MODVISUS_USERNAME $MODVISUS_PASSWORD > $DATASETS/.htpasswd
chmod 644 $DATASETS/.htpasswd
```

if you want a very strong password you can always generate it using:

```
MODVISUS_USERNAME=visus
MODVISUS_PASSWORD=`openssl rand -base64 48`

# save in a file for later use
cat <<EOF > .mod_visus.identity.sh
#!/bin/bash
export MODVISUS_USERNAME=$MODVISUS_USERNAME
export MODVISUS_PASSWORD=$MODVISUS_PASSWORD
EOF
chmod 600 ./.mod_visus.identity.sh
source ./.mod_visus.identity.sh
```



### Run the OpenVisus server

You can run the server from the external:

```
# change as needed
IMAGE=visus/mod_visus:$TAG
sudo docker run --rm --publish 8080:80 --publish 443:443  -v $DATASETS:/datasets $IMAGE
```

Or if you want to debug with an internal shell:

```
sudo docker run --rm -it --publish 8080:80 --publish 443:443 -v $DATASETS:/datasets $IMAGE /bin/bash
/usr/local/bin/httpd-foreground
```

## Test OpenVisus server

To check if the server is up and running, from another shell:

```
# should return an HTML document (BODY it works)
curl http://localhost:8080

# internal messages
curl http://localhost:8080/server-status

# it should return an XML list with 2kbit1 inside
curl http://localhost:8080/mod_visus?action=list

# it should return a text file with (version) as first line
curl http://localhost:8080/mod_visus?dataset=2kbit1 
```

if you enabled password security using the command:

```
# change as needed
MODVISUS_USERNAME=visus
MODVISUS_PASSWORD=visus
curl -u$MODVISUS_USERNAME:$MODVISUS_PASSWORD ...
```
