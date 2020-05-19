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

# Configure Physical Router Interface
```
interface ethernet0/1
no ip address
pppoe enable group global
pppoe-client dial-pool-number 1
```