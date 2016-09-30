VLAN Project List

802.1Q 最大的用處是在乙太網路框架(Frame)的表頭上加上一個標記(Tag)，用來分辨來自不同VLAN的封包

NAME SPACE 在REDHAT中應用，必須透過OPEN STACK所提供的框架，還有vSwitch的版本不可低於2.6.32-343.el6.x86_64，才可順利實作。
Red Hat Enterprise Linux OpenStack Platform includes a custom Red Hat Enterprise Linux kernel that supports the use of network namespaces. This kernel must be installed on nodes that will handle OpenStack networking traffic. Additionally the Open vSwitch plug-in will not work with kernels with versions lower than 2.6.32-343.el6.x86_64.

https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/3/html/Installation_and_Configuration_Guide/sect-Common_Networking_Configuration.html
