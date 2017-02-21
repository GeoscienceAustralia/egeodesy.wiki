# Configuration Export

## AWS deployment of OpenAM

See [Devs ~ Deploy to AWS.](Devs ~ Deploy to AWS.)

## Docker deployment of OpenAM

The `ssoadm` tool referred to is `/opt/openam/tools/admin/openam/bin/ssoadm`.

```
./ssoadm export-svc-cfg -u amadmin -f /tmp/pw -e 12345 -o /tmp/config.out
```

The amadmin password should be saved to a file `/tmp/pw`.  The exported config will be found in `/tmp/config.out`.
