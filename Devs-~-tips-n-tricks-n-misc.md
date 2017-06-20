### Stopping npm serve process
* We do this for e2e testing
```
1. Find the pid
$ netstat -vatnp | grep 5555

2. Kill the process
$ kill 12345
```