## Build (from http://crosstool-ng.github.io/docs/install/):
1) ./bootstrap
2) ./configure --enable-local
3) make

## “Cross” target = arm-gnueabi, host = x86_64, build = x86_64 (build == host != target (“cross”)):
1) sudo mkdir -p /opt/pulsar/toolchain
2) sudo chmod 777 -R /opt/pulsar
3) ./ct-ng 

## “Canadian” target = arm-gnueabi, host = x86_64-mingw32, build = x86_64 (build != host != target (“canadian”)):
1) sudo mkdir -p /opt/pulsar/toolchain
2) sudo chmod 777 -R /opt/pulsar
3) ./ct-ng 

https://crosstool-ng.github.io/docs/toolchain-types/