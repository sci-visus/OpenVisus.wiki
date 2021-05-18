![[images/diagram.png]]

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

Create a `visus.config` file to publish the new dataset (NOTE the prefix `/datasets` is the internal path used by Docker to mount $DATASETS):

```
cat <<EOF > $DATASETS/datasets.config
<visus>
  <datasets>
    <dataset name="2kbit1" url="/datasets/2kbit1/visus.idx" />
  </datasets>
</visus>
EOF
```

Fix permissions:

```
# change security as needed 
chmod -R a+rwX $DATASETS
```



To enable password security:

```
# change username/password as needed
USERNAME=visus
PASSWORD=visus
htpasswd -nb  $USERNAME $PASSWORD > $DATASETS/.htpasswd
chmod 644 $DATASETS/.htpasswd
```

Run the OpenVisus server:

```
# change tag as needed
TAG=2.1.123
sudo docker run --rm --publish 8080:80 --publish 443:443  -v $DATASETS:/datasets visus/mod_visus:$TAG

# (OPTIONAL) to debug with a shell
# sudo docker run --rm -it --publish 8080:80 --publish 443:443 -v $DATASETS:/datasets visus/mod_visus:$TAG /bin/bash
# /usr/local/bin/httpd-foreground
```


Check the server is up and running:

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

