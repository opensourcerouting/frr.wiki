## Transactional CLI

This short demo shows some of the capabilities of the new transactional CLI:
[![asciicast](https://asciinema.org/a/jfV2Ud6GcDZPwekmgpchirIYQ.png)](https://asciinema.org/a/jfV2Ud6GcDZPwekmgpchirIYQ)




## ConfD + NETCONF + Cisco YDK

This is a very simple demo of _ripd_ being configured by a python script. The script uses NETCONF to communicate with _ripd_, which has the ConfD plugin loaded. The most interesting part, however, is the fact that the python script is not using handcrafted XML payloads to configure _ripd_. Instead, the script is using python bindings generated using Cisco's YANG Development Kit (YDK).

* Script used in the demo: https://gist.github.com/rwestphal/defa9bd1ccf216ab082d4711ae402f95

[![asciicast](https://asciinema.org/a/xKuOWbyGVtiD239dksyRvgTAD.png)](https://asciinema.org/a/xKuOWbyGVtiD239dksyRvgTAD)