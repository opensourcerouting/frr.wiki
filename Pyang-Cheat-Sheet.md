#### Obtaining and installing pyang
```sh
$ git clone https://github.com/mbj4668/pyang.git
$ cd pyang/
$ sudo python setup.py install
```

#### Validate YANG file:
```sh
$ pyang --ietf -p <dir-to-yang-models> module.yang
```

#### Generate tree representation of a YANG module:
```sh
$ pyang -f tree -p <dir-to-yang-models> module.yang
```

#### Indent YANG file:
```sh
$ pyang -p <dir-to-yang-models> \
    --keep-comments -f yang --yang-canonical \
    module.yang -o module.yang
```

#### Generate skeleton instance data:
XML:
```sh
$ pyang -p <dir-to-yang-models> \
    -f sample-xml-skeleton --sample-xml-skeleton-defaults \
    module.yang [augmented-module1.yang ...] -o module.xml
```

JSON:
```sh
$ pyang -p <dir-to-yang-models> \
    -f jsonxsl module.yang -o module.xsl
$ xsltproc -o module.json module.xsl module.xml
```

#### Validate XML instance data (works only with YANG 1.0):
```sh
$ yang2dsdl -v module.xml module.yang
```