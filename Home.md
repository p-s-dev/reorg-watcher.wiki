Welcome to the reorg-watcher wiki!


count logs of out-of-oder blocks with:

`docker logs $CONTAINER 2>&1 | grep "Blocks out of order" | cut -d "=" -f 2 | cut -d " " -f 1 | sort | uniq -c`