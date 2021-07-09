Go to `portal.osn.xsede.org` and use the `University of Utah` institution login.

If you have the right configurations in `rclone` you can do the transfer in the background:

```
# optional delete 
rclone -vv delete osn:vpascuccibucket1/visus-server-foam
rclone -vv --progress sync WasabiDrone:visus-server-foam osn:vpascuccibucket1/visus-server-foam
```

You can copy S3 to S3:

```
# SOURCE DATASET public bucket on wasabi
SRC=https://s3.us-west-1.wasabisys.com/visus-server-foam/visus.idx?layout=hzorder

# DESTINATION DATASET credentials for osn (endpoint==mghp.osn.xsede.org)
PYTHONPATH=build/RelWithDebInfo
ACCESS_KEY=XXXXXX
SECRET_ACCESS_KEY=YYYYYYYY
DST=https://mghp.osn.xsede.org/vpascuccibucket1/visus-server-foam
```

Run the copy:

```
python Samples/python/cloud_storage/s3.py copy-blocks --src $SRC --dst $DST --num-threads 8

# NOTES: sometimes we get STATUS_FORBIDDEN  on wasabi
# 103400580 NetService:623 28088:22172 GET connection 3 wait 10 running 526 status STATUS_FORBIDDEN 
#      url https://s3.us-west-1.wasabisys.com/visus-server-foam/2/data/0000000000006980
```

You can open S3 datasets using any of the following URLs:

```
# see CloudStorage::guessType
https://s3.us-west-1.wasabisys.com/visus-server-foam/visus.idx?layout=hzorder
https://mghp.osn.xsede.org/vpascuccibucket1/visus-server-foam/visus.idx?layout=hzorder
```


