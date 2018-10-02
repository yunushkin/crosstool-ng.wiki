http://crosstool-ng.github.io/docs/install/

## Build crosstool-ng:
1) ./bootstrap
2) ./configure --enable-local
3) make

## Build toolchain “cross” (target = arm-gnueabi, host = x86_64, build = x86_64 (build == host != target)):
1) sudo mkdir -p /opt/pulsar/toolchain
2) sudo chmod 777 -R /opt/pulsar
3) ./ct-ng 

## Build toolchain “canadian” (target = arm-gnueabi, host = x86_64-mingw32, build = x86_64 (build != host != target)):
1) sudo mkdir -p /opt/pulsar/toolchain
2) sudo chmod 777 -R /opt/pulsar
3) ./ct-ng 

https://crosstool-ng.github.io/docs/toolchain-types/