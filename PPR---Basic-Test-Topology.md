
### Topology
```
+-------+       +-------+                                                 +-------+
|       |       |       |                                                 |       |
| HOST1 |       | HOST2 |                                                 | HOST3 |
|       |       |       |                                                 |       |
+---+---+       +---+---+                                                 +---+---+
    |               |                                                         |
    |fd00:10:1::/64 |                                                         |
    +-----+  +------+                                           fd00:20:1::/64|
          |  |fd00:10:2::/64                                                  |
          |  |                                                                |
        +-+--+--+                                                         +---+---+
        |       |                                                         |       |
        |  CE1  |                                                         |  CE2  |
        |       |                                                         |       |
        +---+---+                                                         +---+---+
            |                                                                 |
            |                                                                 |
            |fd00:10:0::/64                                     fd00:20:0::/64|
            |                                                                 |
            |                                                                 |
        +---+---+             +-------+             +-------+             +---+---+
        |       |4000:101::/64|       |4000:102::/64|       |4000:103::/64|       |
        |  R11  +-------------+  R12  +-------------+  R13  +-------------+  R14  |
        |       |             |       |             |       |             |       |
        +---+---+             +--+-+--+             +--+-+--+             +---+---+
            |                    | |                   | |                    |
            |4000:104::/64       | |4000:106::/64      | |4000:108::/64       |
            +---------+ +--------+ +--------+ +--------+ +--------+ +---------+
                      | |4000:105::/64      | |4000:107::/64      | |4000:109::/64
                      | |                   | |                   | |
                   +--+-+--+             +--+-+--+             +--+-+--+
                   |       |4000:110::/64|       |4000:111::/64|       |
                   |  R21  +-------------+  R22  +-------------+  R23  |
                   |       |             |       |             |       |
                   +--+-+--+             +--+-+--+             +--+-+--+
                      | |                   | |                   | |
                      | |4000:113::/64      | |4000:115::/64      | |4000:117::/64
            +---------+ +--------+ +--------+ +--------+ +--------+ +---------+
            |4000:112::/64       | |4000:114::/64      | |4000:116::/64       |
            |                    | |                   | |                    |
        +---+---+             +--+-+--+             +--+-+--+             +---+---+
        |       |4000:118::/64|       |4000:119::/64|       |4000:120::/64|       |
        |  R31  +-------------+  R32  +-------------+  R33  +-------------+  R34  |
        |       |             |       |             |       |             |       |
        +-------+             +---+---+             +---+---+             +-------+
                                  |                     |
                                  |4000:121::/64        |
                                  +----------+----------+
                                             |
                                             |
                                         +---+---+
                                         |       |
                                         |  R41  |
                                         |       |
                                         +-------+
```

### Configuration
```yaml
#  +-------+       +-------+                                                 +-------+
#  |       |       |       |                                                 |       |
#  | HOST1 |       | HOST2 |                                                 | HOST3 |
#  |       |       |       |                                                 |       |
#  +---+---+       +---+---+                                                 +---+---+
#      |               |                                                         |
#      |fd00:10:1::/64 |                                                         |
#      +-----+  +------+                                           fd00:20:1::/64|
#            |  |fd00:10:2::/64                                                  |
#            |  |                                                                |
#          +-+--+--+                                                         +---+---+
#          |       |                                                         |       |
#          |  CE1  |                                                         |  CE2  |
#          |       |                                                         |       |
#          +---+---+                                                         +---+---+
#              |                                                                 |
#              |                                                                 |
#              |fd00:10:0::/64                                     fd00:20:0::/64|
#              |                                                                 |
#              |                                                                 |
#          +---+---+             +-------+             +-------+             +---+---+
#          |       |4000:101::/64|       |4000:102::/64|       |4000:103::/64|       |
#          |  R11  +-------------+  R12  +-------------+  R13  +-------------+  R14  |
#          |       |             |       |             |       |             |       |
#          +---+---+             +--+-+--+             +--+-+--+             +---+---+
#              |                    | |                   | |                    |
#              |4000:104::/64       | |4000:106::/64      | |4000:108::/64       |
#              +---------+ +--------+ +--------+ +--------+ +--------+ +---------+
#                        | |4000:105::/64      | |4000:107::/64      | |4000:109::/64
#                        | |                   | |                   | |
#                     +--+-+--+             +--+-+--+             +--+-+--+
#                     |       |4000:110::/64|       |4000:111::/64|       |
#                     |  R21  +-------------+  R22  +-------------+  R23  |
#                     |       |             |       |             |       |
#                     +--+-+--+             +--+-+--+             +--+-+--+
#                        | |                   | |                   | |
#                        | |4000:113::/64      | |4000:115::/64      | |4000:117::/64
#              +---------+ +--------+ +--------+ +--------+ +--------+ +---------+
#              |4000:112::/64       | |4000:114::/64      | |4000:116::/64       |
#              |                    | |                   | |                    |
#          +---+---+             +--+-+--+             +--+-+--+             +---+---+
#          |       |4000:118::/64|       |4000:119::/64|       |4000:120::/64|       |
#          |  R31  +-------------+  R32  +-------------+  R33  +-------------+  R34  |
#          |       |             |       |             |       |             |       |
#          +-------+             +---+---+             +---+---+             +-------+
#                                    |                     |
#                                    |4000:121::/64        |
#                                    +----------+----------+
#                                               |
#                                               |
#                                           +---+---+
#                                           |       |
#                                           |  R41  |
#                                           |       |
#                                           +-------+

---

routers:

  host1:
    links:
      eth-ce1:
        peer: [ce1, eth-host1]
    frr:
      zebra:
      staticd:
      config: |
        interface eth-ce1
         ipv6 address fd00:10:1::1/64
        !
        ipv6 route ::/0 fd00:10:1::100

  host2:
    links:
      eth-ce1:
        peer: [ce1, eth-host2]
    frr:
      zebra:
      staticd:
      config: |
        interface eth-ce1
         ipv6 address fd00:10:2::1/64
        !
        ipv6 route ::/0 fd00:10:2::100

  host3:
    links:
      eth-ce2:
        peer: [ce2, eth-host3]
    frr:
      zebra:
      staticd:
      config: |
        interface eth-ce2
         ipv6 address fd00:20:1::1/64
        !
        ipv6 route ::/0 fd00:20:1::100

  ce1:
    links:
      eth-host1:
        peer: [host1, eth-ce1]
      eth-host2:
        peer: [host2, eth-ce1]
      eth-rt11:
        peer: [rt11, eth-ce1]
    frr:
      zebra:
      staticd:
      config: |
        interface eth-host1
         ipv6 address fd00:10:1::100/64
        !
        interface eth-host2
         ipv6 address fd00:10:2::100/64
        !
        interface eth-rt11
         ipv6 address fd00:10:0::100/64
        !
        ipv6 route ::/0 fd00:10:0::11

  ce2:
    links:
      eth-host3:
        peer: [host3, eth-ce2]
      eth-rt14:
        peer: [rt14, eth-ce2]
    frr:
      zebra:
      staticd:
      config: |
        interface eth-host3
         ipv6 address fd00:20:1::100/64
        !
        interface eth-rt14
         ipv6 address fd00:20:0::100/64
        !
        ipv6 route ::/0 fd00:20:0::14

  rt11:
    links:
      lo-ppr:
      eth-ce1:
        peer: [ce1, eth-rt11]
      eth-rt12:
        peer: [rt12, eth-rt11]
      eth-rt21:
        peer: [rt21, eth-rt11]
    shell: |
      # GRE tunnel for preferred packets (PPR)
      ip -6 tunnel add tun-ppr mode ip6gre remote 6000:2::1 local 6000:1::1 ttl 64
      ip link set dev tun-ppr up
      # PBR rules
      ip -6 rule add from fd00:10:1::/64 to fd00:20:1::/64 iif eth-ce1 lookup 10000
      ip -6 route add default dev tun-ppr table 10000
    frr:
      zebra:
      staticd:
      isisd:
      config: |
        interface lo-ppr
         ipv6 address 6000:1::1/128
         ipv6 address 6000:1::2/128
         ipv6 address 6000:1::3/128
        !
        interface lo
         ipv6 address 5000::11/128
         ipv6 router isis 1
        !
        interface eth-ce1
         ipv6 address fd00:10:0::11/64
        !
        interface eth-rt12
         ipv6 address 4000:101::11/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt21
         ipv6 address 4000:104::11/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        ipv6 route fd00:10::/32 fd00:10:0::100
        !
        ppr group VOIP
         ppr ipv6 6000:1::1/128 prefix 5000::11/128 metric 50
          pde ipv6-node 5000::14/128
          pde ipv6-node 5000::23/128
          pde ipv6-node 5000::22/128
          pde ipv6-node 5000::21/128
          pde ipv6-node 5000::11/128
         !
         ppr ipv6 6000:2::1/128 prefix 5000::14/128 metric 50
          pde ipv6-node 5000::11/128
          pde ipv6-node 5000::21/128
          pde ipv6-node 5000::22/128
          pde ipv6-node 5000::23/128
          pde ipv6-node 5000::14/128
         !
        !
        ppr group INTERFACE_PDES
         ppr ipv6 6000:1::2/128 prefix 5000::11/128
          pde ipv6-node 5000::14/128
          pde ipv6-node 5000::23/128
          pde ipv6-node 5000::33/128
          pde ipv6-interface 4000:121::41/64
          pde ipv6-node 5000::32/128
          pde ipv6-interface 4000:113::21/64
          pde ipv6-node 5000::11/128
         !
         ppr ipv6 6000:2::2/128 prefix 5000::14/128
          pde ipv6-node 5000::11/128
          pde ipv6-node 5000::21/128
          pde ipv6-node 5000::32/128
          pde ipv6-interface 4000:121::41/64
          pde ipv6-node 5000::33/128
          pde ipv6-interface 4000:116::23/64
          pde ipv6-node 5000::14/128
         !
        !
        ppr group BROKEN
         ppr ipv6 6000:1::3/128 prefix 5000::11/128 metric 1500
          pde ipv6-node 5000::14/128
          pde ipv6-node 5000::23/128
          ! non-existing node!!!
          pde ipv6-node 5000::99/128
          pde ipv6-node 5000::21/128
          pde ipv6-node 5000::11/128
         !
         ppr ipv6 6000:2::3/128 prefix 5000::14/128 metric 1500
          pde ipv6-node 5000::11/128
          pde ipv6-node 5000::21/128
          ! non-existing node!!!
          pde ipv6-node 5000::99/128
          pde ipv6-node 5000::23/128
          pde ipv6-node 5000::14/128
         !
        !
        router isis 1
         net 49.0000.0000.0000.0011.00
         is-type level-1
         topology ipv6-unicast
         ppr on
         ppr advertise VOIP
         ppr advertise INTERFACE_PDES
         ppr advertise BROKEN
        !

  rt12:
    links:
      eth-rt11:
        peer: [rt11, eth-rt12]
      eth-rt13:
        peer: [rt13, eth-rt12]
      eth-rt21:
        peer: [rt21, eth-rt12]
      eth-rt22:
        peer: [rt22, eth-rt12]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::12/128
         ipv6 router isis 1
        !
        interface eth-rt11
         ipv6 address 4000:101::12/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt13
         ipv6 address 4000:102::12/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt21
         ipv6 address 4000:105::12/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt22
         ipv6 address 4000:106::12/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0012.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt13:
    links:
      eth-rt12:
        peer: [rt12, eth-rt13]
      eth-rt14:
        peer: [rt14, eth-rt13]
      eth-rt22:
        peer: [rt22, eth-rt13]
      eth-rt23:
        peer: [rt23, eth-rt13]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::13/128
         ipv6 router isis 1
        !
        interface eth-rt12
         ipv6 address 4000:102::13/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt14
         ipv6 address 4000:103::13/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt22
         ipv6 address 4000:107::13/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt23
         ipv6 address 4000:108::13/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0013.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt14:
    links:
      lo-ppr:
      eth-ce2:
        peer: [ce2, eth-rt14]
      eth-rt13:
        peer: [rt13, eth-rt14]
      eth-rt23:
        peer: [rt23, eth-rt14]
    shell: |
      # GRE tunnel for preferred packets (PPR)
      ip -6 tunnel add tun-ppr mode ip6gre remote 6000:1::1 local 6000:2::1 ttl 64
      ip link set dev tun-ppr up
      # PBR rules
      ip -6 rule add from fd00:20:1::/64 to fd00:10:1::/64 iif eth-ce2 lookup 10000
      ip -6 route add default dev tun-ppr table 10000
    frr:
      zebra:
      staticd:
      isisd:
      config: |
        interface lo-ppr
         ipv6 address 6000:2::1/128
         ipv6 address 6000:2::2/128
         ipv6 address 6000:2::3/128
        !
        interface lo
         ipv6 address 5000::14/128
         ipv6 router isis 1
        !
        interface eth-ce2
         ipv6 address fd00:20:0::14/64
        !
        interface eth-rt13
         ipv6 address 4000:103::14/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt23
         ipv6 address 4000:109::14/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        ipv6 route fd00:20::/32 fd00:20:0::100
        !
        router isis 1
         net 49.0000.0000.0000.0014.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt21:
    links:
      eth-rt11:
        peer: [rt11, eth-rt21]
      eth-rt12:
        peer: [rt12, eth-rt21]
      eth-rt22:
        peer: [rt22, eth-rt21]
      eth-rt31:
        peer: [rt31, eth-rt21]
      eth-rt32:
        peer: [rt32, eth-rt21]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::21/128
         ipv6 router isis 1
        !
        interface eth-rt11
         ipv6 address 4000:104::21/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt12
         ipv6 address 4000:105::21/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt22
         ipv6 address 4000:110::21/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt31
         ipv6 address 4000:112::21/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt32
         ipv6 address 4000:113::21/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0021.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt22:
    links:
      eth-rt12:
        peer: [rt12, eth-rt22]
      eth-rt13:
        peer: [rt13, eth-rt22]
      eth-rt21:
        peer: [rt21, eth-rt22]
      eth-rt23:
        peer: [rt23, eth-rt22]
      eth-rt32:
        peer: [rt32, eth-rt22]
      eth-rt33:
        peer: [rt33, eth-rt22]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::22/128
         ipv6 router isis 1
        !
        interface eth-rt12
         ipv6 address 4000:106::22/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt13
         ipv6 address 4000:107::22/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt21
         ipv6 address 4000:110::22/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt23
         ipv6 address 4000:111::22/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt32
         ipv6 address 4000:114::22/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt33
         ipv6 address 4000:115::22/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0022.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt23:
    links:
      eth-rt13:
        peer: [rt13, eth-rt23]
      eth-rt14:
        peer: [rt14, eth-rt23]
      eth-rt22:
        peer: [rt22, eth-rt23]
      eth-rt33:
        peer: [rt33, eth-rt23]
      eth-rt34:
        peer: [rt34, eth-rt23]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::23/128
         ipv6 router isis 1
        !
        interface eth-rt13
         ipv6 address 4000:108::23/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt14
         ipv6 address 4000:109::23/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt22
         ipv6 address 4000:111::23/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt33
         ipv6 address 4000:116::23/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt34
         ipv6 address 4000:117::23/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0023.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt31:
    links:
      eth-rt21:
        peer: [rt21, eth-rt31]
      eth-rt32:
        peer: [rt32, eth-rt31]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::31/128
         ipv6 router isis 1
        !
        interface eth-rt21
         ipv6 address 4000:112::31/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt32
         ipv6 address 4000:118::31/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0031.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt32:
    links:
      eth-rt21:
        peer: [rt21, eth-rt32]
      eth-rt22:
        peer: [rt22, eth-rt32]
      eth-rt31:
        peer: [rt31, eth-rt32]
      eth-rt33:
        peer: [rt33, eth-rt32]
      eth-sw1:
        peer: [sw1, eth-rt32]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::32/128
         ipv6 router isis 1
        !
        interface eth-rt21
         ipv6 address 4000:113::32/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt22
         ipv6 address 4000:114::32/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt31
         ipv6 address 4000:118::32/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt33
         ipv6 address 4000:119::32/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-sw1
         ipv6 address 4000:121::32/64
         ipv6 router isis 1
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0032.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt33:
    links:
      eth-rt22:
        peer: [rt22, eth-rt33]
      eth-rt23:
        peer: [rt23, eth-rt33]
      eth-rt32:
        peer: [rt32, eth-rt33]
      eth-rt34:
        peer: [rt34, eth-rt33]
      eth-sw1:
        peer: [sw1, eth-rt33]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::33/128
         ipv6 router isis 1
        !
        interface eth-rt22
         ipv6 address 4000:115::33/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt23
         ipv6 address 4000:116::33/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt32
         ipv6 address 4000:119::33/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt34
         ipv6 address 4000:120::33/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-sw1
         ipv6 address 4000:121::33/64
         ipv6 router isis 1
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0033.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt34:
    links:
      eth-rt23:
        peer: [rt23, eth-rt34]
      eth-rt33:
        peer: [rt33, eth-rt34]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::34/128
         ipv6 router isis 1
        !
        interface eth-rt23
         ipv6 address 4000:117::34/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        interface eth-rt33
         ipv6 address 4000:120::34/64
         ipv6 router isis 1
         isis network point-to-point
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0034.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

  rt41:
    links:
      eth-sw1:
        peer: [sw1, eth-rt41]
    frr:
      zebra:
      isisd:
      config: |
        interface lo
         ipv6 address 5000::41/128
         ipv6 router isis 1
        !
        interface eth-sw1
         ipv6 address 4000:121::41/64
         ipv6 router isis 1
         isis hello-multiplier 3
        !
        router isis 1
         net 49.0000.0000.0000.0041.00
         is-type level-1
         topology ipv6-unicast
         ppr on
        !

switches:
  sw1:
    links:
      eth-rt32:
        peer: [rt32, eth-sw1]
      eth-rt33:
        peer: [rt33, eth-sw1]
      eth-rt41:
        peer: [rt41, eth-sw1]

frr:
  base-config: |
    hostname %(node)
    password 1
    log file %(logdir)/%(node).log
    log commands
    !
    debug zebra rib
    debug isis ppr
    debug isis events
    debug isis route-events
    debug isis spf-events
    debug isis lsp-gen
    !
```