# # VLAN Project List

## VLAN Introduction
https://zh.wikipedia.org/wiki/%E8%99%9A%E6%8B%9F%E5%B1%80%E5%9F%9F%E7%BD%91

實體層（physical layer）
直接以交換機上的埠做為劃分VLAN的基礎。
這個方式的優點是簡單與直觀，因此，運用這種設定VLAN的情況十分普遍。但因為是實體層的設定，所以比較適合在規模不大的組織。

資料連結層（data link layer）
以每台主機的MAC位址做為劃分VLAN的基礎。方法是先建立一個比較複雜的資料庫，通常為某網路裝置的MAC位址與VLAN的對映關係資料庫。當該網路裝置連接到埠後，交換機會向VMPS（VLAN管理策略伺服器）來請求這個資料庫。找到相應對映關係，完成埠到VLAN的分配。
這個方式的優點是即使電腦在實體上的位置不同，也不影響VLAN的運作。但缺點是網管人員必須在交換機中設定組織內每一台裝置MAC位址與VLAN間的對映關係資料庫。因此，這種設定策略的管理複雜度會隨著越來越多的裝置、與實體位置的群落、和不同工作任務需要而增加。

網路層（network layer）
以每台裝置的IP位址做為劃分VLAN的基礎，以子網路視為VLAN設定的依據。
這個方式的優點是當網管人員已經將內部網段做好規劃與分配的情況下，將可大輻降低網管人員規劃並設定VLANs架構的複雜度。但缺點是原本傳統交換機不需要對訊框作任何處理，但在這個機制下，交換機不但必須剖析訊框(影格Frame），還必須進一步取出Source IP與Destination IP進行比對，連帶降低交換機接收與分派封包的效率。


## 802.1Q Introduction
https://zh.wikipedia.org/wiki/IEEE_802.1Q

802.1Q 允許多個網橋(Bridge)在資訊不被外洩的情況下公開的共用同一個實體網路，最大的用處是在乙太網路框架(Frame)的表頭上加上一個標記(Tag)，用來分辨來自不同VLAN的封包。

NAME SPACE 在REDHAT中應用，必須透過OPEN STACK所提供的框架，還有vSwitch的版本不可低於2.6.32-343.el6.x86_64，才可順利實作。

Red Hat Enterprise Linux OpenStack Platform includes a custom Red Hat Enterprise Linux kernel that supports the use of network namespaces. This kernel must be installed on nodes that will handle OpenStack networking traffic. Additionally the Open vSwitch plug-in will not work with kernels with versions lower than 2.6.32-343.el6.x86_64.

https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/3/html/Installation_and_Configuration_Guide/sect-Common_Networking_Configuration.html
