## Installation

#### Required dependencies

```
# apt-get install git cmake build-essential bison flex libpcre3-dev libev-dev \
                  libavl-dev libprotobuf-c-dev protobuf-c-compiler libcmocka0 \
                  libcmocka-dev doxygen libssl-dev libssl-dev libssh-dev
````

#### libyang

```
# apt-get install libyang0.16 libyang-dev
```

#### Sysrepo

```
$ git clone https://github.com/sysrepo/sysrepo.git
$ cd sysrepo/
$ mkdir build; cd build
$ cmake -DCMAKE_BUILD_TYPE=Release -DGEN_LANGUAGE_BINDINGS=OFF .. && make
# make install
```

#### libnetconf2

```
$ git clone https://github.com/CESNET/libnetconf2.git
$ cd libnetconf2/
$ mkdir build; cd build
$ cmake .. && make
# make install
```

#### netopeer2

```
$ git clone https://github.com/CESNET/Netopeer2.git
$ cd Netopeer2
$ cd server
$ mkdir build; cd build
$ cmake .. && make
# make install
```

#### FRR

Build and install FRR using the `--enable-sysrepo` configure-time option.

## Usage

Install the FRR YANG modules in the Sysrepo datastore:
```
# sysrepoctl --install --yang=/usr/local/share/yang/frr-interface.yang
# sysrepoctl --install --yang=/usr/local/share/yang/frr-isisd.yang
```

Start sysrepod and netopeer2-server
```
# sysrepod -l 1 -d &
# netopeer2-server -d &
```

Start the FRR daemons with the sysrepo module:
```
# isisd -M sysrepo --log=stdout
```
