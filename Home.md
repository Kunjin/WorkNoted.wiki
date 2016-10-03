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

## 架網設備比較
http://giboss.pixnet.net/blog/post/26798642-hub(%E9%9B%86%E7%B7%9A%E5%99%A8)%E3%80%81bridge(%E6%A9%8B%E6%8E%A5%E5%99%A8)%E3%80%81switch(%E4%BA%A4%E6%8F%9B%E5%99%A8)%E8%88%87rou

1. Bridge是一個用來連接不同的網路區段(segment)的設備，例如﹐可以用一個 bridge 來連接兩個 Ethernet。
P.S：雖然Bridge被用來分割網路，但是它們並不會隔離廣播或多點傳播的封包，會有Broadcast Storm的問題。

2. Switch 的作用是在區域網路中，將網路作連接的動作。Switch 有一個table，記錄著每一台電腦的MAC 位址。

## Tool Comparison
### LINUX 內建
1. 內建IP TOOL
用以提供建立虛擬網卡。

相關COMMAND：
* IP LINK (CENTOS7) = VCONFIG (CENTOS6)
* IP ADDRESS(CENTOS7) = IFCONFIG(CENTOS6) 

2. 內建BR TOOL
用以建立虛擬橋接器
相關COMMAND：
BRCTL --HELP詳細說明

* 建立的VLAN，重開機後資料全部重置，需將資料自行創建至/etc/sysconfig/network-script/才可永久保存。
* HOST內建立的BR，無法連結至外部HOST。

### OPEN VSWITCH
用以建立虛擬交換機。
相關COMMAND：
ovs-vsctl --HELP詳細說明

* 建立虛擬橋接器後，可透過指令連結至外部，如以下網址。
http://openvswitch.org/support/config-cookbooks/port-tunneling/

## 目前vagrant-libvirt架構
透過eth0 取得內網ip後，才可上網，但須耗費大量static ip。
而libvirt本身自行建立一個內網(virbr1)，可供vagrant管理下的kvm image在此區網下運作。
但無法使用該網段連結至其他host。

## 預計虛網架構
透過目前兩台主機皆安裝OPEN VSWITCH，並使用其架設交換器，將vagrant-libvirt的區網橋接至open vswitch建立的虛擬交換器，然後再透過open vswitch的功能，連接至另一台host，串起兩邊kvm的區網。


## 以下尚未完成
NAME SPACE 在REDHAT中應用，必須透過OPEN STACK所提供的框架，還有vSwitch的版本不可低於2.6.32-343.el6.x86_64，才可順利實作。

Red Hat Enterprise Linux OpenStack Platform includes a custom Red Hat Enterprise Linux kernel that supports the use of network namespaces. This kernel must be installed on nodes that will handle OpenStack networking traffic. Additionally the Open vSwitch plug-in will not work with kernels with versions lower than 2.6.32-343.el6.x86_64.

https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux_OpenStack_Platform/3/html/Installation_and_Configuration_Guide/sect-Common_Networking_Configuration.html
