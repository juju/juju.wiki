```bash
#!/bin/bash

set -e
go test -c $*
PKG=$(basename $(pwd))

while true ; do
  env GOMAXPROCS=$[ 1 + $[ RANDOM % 128 ]] ./$PKG.test $@ 2>&1
done
```