0) hostname 변경
hostnamectl set-hostname controller
exit

su- 를 통해 Controller로 변경 됐는지 확인

1) SELinux Permissive 모드 전환
① sestatus
sestatus
setenforce 0
sestatus (Current Mode : Permissive 로 변경됐는지 확인.)

② vi /etc/sysconfig/selinux
vi /etc/sysconfig/selinux
SELINUX=disabled (변경)

sestatus (Mode from config file=disabled 변경됐는지 확인.)

2) firewalld, NetworkManager 중지
systemctl stop firewalld
systemctl disable firewalld
systemctl stop NetworkManager
systemctl disable NetworkManager

3) interface 정보 수정
① cd /etc/sysconfig/network-scripts/
cd /etc/sysconfig/network-scripts/

vi ifcfg-ens33
TYPE=Ethernet
BOOTPROTO=static (또는 none으로 수정)
NAME=ens33
DEVICE=ens33
ONBOOT=yes (번경)
IPADDR=172.25.0.10 (추가)
NETMASK=255.255.255.0 (추가)
GATEWAY=172.25.0.2 (추가)
DNS1=8.8.8.8 (추가)

vi ifcfg-ens34
TYPE=Ethernet
BOOTPROTO=static
NAME=ens34
DEVICE=ens34
ONBOOT=yes (변경/ 재시작하면 적용 되도록 하기 위해서 yes)
IPADDR=192.168.0.10 (추가)
NETMASK=255.255.255.0 (추가)

systemctl restart network (시스템 적용을 위해서 재시작)
ping 8.8.8.8 (Ping이 잘 나오는지 확인)

4) NTP설정
yum install -y ntp
systemctl status ntpd

vi /etc/ntp.conf
#server 0.centos.pool.ntp.org iburst
#server 1.centos.pool.ntp.org iburst
#server 2.centos.pool.ntp.org iburst
#server 3.centos.pool.ntp.org iburst
server kr.pool.ntp.org iburst

systemctl restart ntpd
ntpq -p
date
systemctl enable ntpd

① yum -y update
② cat /etc/hosts

vi /etc/hosts
127.0.0.1 localhost localhost.localdomain localhost4 localhost4.localdomain4
::1 localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.0.10 controller controller.example.com (추가)
192.168.0.11 compute compute.example.com (추가)

5) controller power off 후 clone 복제. 
sync;poweroff (POwer off)
Controller Node VM 오른쪽 마우스 클릭 > Manage > Clone
Virtual Machine Clone Wizard 실행> 다음 버튼 클릭
The current state in the virtual machine 선택 > 다음 버튼 클릭
Create a full clone 선택 > 다음 버튼 클릭
가상머신이름 Compute-node 입력, VM 저장위치선택 > 마침 버튼 클릭
My Computer 리스트에 Compute Node 가상머신이 생성됨

hostname compute 변경(hostnamectl set-hostname compute)

vi /etc/sysconfig/network-scripts/ifcfg-ens33 IP변경 (172.25.0.11)
vi /etc/sysconfig/network-scripts/ifcfg-ens34 IP변경 (192.168.0.11)

systemctl restart network (시스템 적용을 위해서 재시작)
Controller/Compute에 ping 8.8.8.8 을 통해 통신 잘 되는지 확인!!