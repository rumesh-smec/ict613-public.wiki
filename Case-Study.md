[https://courses.cs.ut.ee/MTAT.08.004/2015_spring/uploads/Main/24_2.pdf](Ref)

##### spanning tree

interface e1/0
shutdown
spanning-tree mode rapid-pvst
spanning-tree portfast
spanning-tree bpduguard enable

##### Access Port
switchport mode access


##### 2.0
###### DC-L2-SW3
```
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
interface e2/0
shutdown
spanning-tree mode rapid-pvst
spanning-tree portfast edge bpduguard
interface e2/0
switchport mode access
no shutdown
exit
```