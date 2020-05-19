Welcome to the ict613-public wiki!

R1
```
interface dialer1
ip address negotiated
ip mtu 1492
encapsulation ppp
dialer pool 1
ppp chap hostname RS1-R
ppp chap password RS1PASS
```

##### Configure Physical Router Interface
```
interface ethernet0/1
no ip address
pppoe enable group global
pppoe-client dial-pool-number 1
```

##### Spanning-tree setup
```
spanning-tree mode pvst
spanning-tree portfast edge default
spanning-tree portfast edge bpduguard default
spanning-tree extend system-id
```
##### L3 EitherChannel 
###### both ports must be same ports (either access or trunk) | If it is access, both ports must be same vLan. | if its tunk, it should have same vLan

##### PAgb => CISCO => Port Agggigation protocol
channel-group 1 mode <desirable/auto> | one of side or both must be desirable 

##### LACP => IEEE => Link Aggregation protocol
channel-group 1 mode <active/passive>  | one side or both must be active

```
show etherchannel summary
```
##### LACP
```
interface range fastEthernet 0/1 - 2
channel-group 1 mode active 

shot spanning-tree v1
show interface portchannel 1
```
[[https://raw.githubusercontent.com/rumesh-smec/ict613-public/master/Etherchannel.PNG|alt=octocat]]
