[https://courses.cs.ut.ee/MTAT.08.004/2015_spring/uploads/Main/24_2.pdf](Ref)

##### 2.0
###### DC-L2-SW3
```
conf t
interface e1/0
shutdown
spanning-tree mode rapid-pvst
spanning-tree portfast edge bpduguard
interface e2/0
switchport mode access
no shutdown
exit
```

```
conf t
interface e2/0
shutdown
spanning-tree mode rapid-pvst
spanning-tree portfast edge bpduguard
interface e2/0
switchport mode access
no shutdown
exit
```

```
conf t
vtp version 2
vtp mode transparent
vtp domain example.com
vtp password NetSec
exit
```