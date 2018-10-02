I build (from http://crosstool-ng.github.io/docs/install/):
1) ./bootstrap
2) ./configure --enable-local
3) make


II build crosstool-ng target = arm-gnueabi, host = linux, build = linux (build == host != target (“cross”)):
1) sudo mkdir -p /opt/pulsar/arm-pulsar-linux-gnueabi
2) sudo chmod 777 -R /opt/pulsar
3) ./ct-ng 

https://crosstool-ng.github.io/docs/toolchain-types/