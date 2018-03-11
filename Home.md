Welcome to the reorg-watcher wiki!


count logs of out-of-oder blocks with:

`docker logs $CONTAINER 2>&1 | grep "Blocks out of order" | cut -d "=" -f 2 | cut -d " " -f 1 | sort | uniq -c`

Sample results from instance running inn aws `us-west-2b`:

```     
     46 aka
     33 etsc
     42 etz
     34 genom
     40 hotelbyte
     38 music
     34 pirl
   1595 tomo
      6 whale
```

