CLI를 통한 클라우드 컴퓨팅 구성
source keystonerc_admin (admin계정으로 접속)
1) 프로젝트 생성
openstack project create project1

2) 사용자 생성
openstack user create —password openstack —project project1 user1 (패스워드:openstack/ 최초 프로젝트 : project1/ 사용자 이름:use1)

3) 역할 생성
openstack role create project1_role

4) 프로젝트에 사용자, 역할 할당
openstack role add —project project1 —user user1 project1_role
openstack role add —project project1 —user user1 _member_

5) Public 네트워크 생성(외부 네트워크 생성)
openstack network create —external —provider-network-type flat —provider-physical-network extnet public
openstack subnet create —network public —no-dhcp —allocation-pool start=172.25.0.100,end=172.25.0.150 —subnet-range 172.25.0.0/24 —gateway=172.25.0.2 public_subnet

6)플레이버 생성
openstack flavor create —id 6 —ram 2048 —disk 10 —vcpus 2 m1.myflavor

6) 사용자 keystonerc 파일 생성
cp keystonerc_admin keystonerc_user1(admin 내용을 user1 복사)

7) 사용자 User1 내용 수정
vi keystonerc_user1(uesr 내용 수정)
①) V2.0일 경우
unset OS_SERVICE_TOKEN
export OS_USERNAME=user1
export OS_PASSWORD=openstack
export OS_AUTH_URL=http://172.25.0.10:5000/v2.0
export PS1=’[\u@\h \W(keystone_user1)]\$ ’
export OS_TENANT_NAME=project1
export OS_REGION_NAME=RegionOne

②) V3.0일 경우
unset OS_SERVICE_TOKEN
export OS_USERNAME=user1 (변경)
export OS_PASSWORD=‘openstack’ (변경)
export OS_AUTH_URL=http://172.25.0.10:5000/v3
export PS1=’[\u@\h \W(keystone_user1)]\$ ’ (변경)
export OS_PROJECT_NAME=project1 (변경)
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_IDENTITY_API_VERSION=3

. ./keystonerc_user1 (User1으로 전환)
8) Private 네트워크 생성(내부 네트워크 생성 및 설정)
openstack network create —internal private
openstack subnet create —dhcp —subnet-range 10.0.0.0/24 —network private private_subnet

9) 가상 라우터 생성
openstack router create vRouter
openstack router set —external-gateway public vRouter
(neutron router-gateway-set vRouter public)
openstack router show vRouter
openstack router add subnet vRouter private_subnet
openstack router show vRouter
openstack subnet list

vRouter Ping 확인(openstack router list에서 ID 확인해서 qrouter-(ID 넣음) ping 172.25.0.2)
ip netns exec qrouter-라우터ID ping 172.25.0.2

openstack router show vRouter
openstack router list (vRouter)

10) keypair 생성
openstack keypair create key1 > /root/key1.pem (key 생성)
chmod 600 key1.pem (key의 사용권한 설정)
openstack keypair list (key 확인)

11) Floating ip 생성(외부 네트워크에 IP 2개 생성)
openstack floating ip create public (Floating IP 생성)
openstack floating ip create public (Floating IP 생성)
openstack floating ip list (Floating IP 확인)

12) CentOS7 Qcow2/ Cirros.img 파일 다운 받기
https://docs.openstack.org/image-guide/obtain-images.html 접속
(구글에서 getimage centos 검색해서 OpenStack Docs: Get images – OpenStack Documentation 접속)
=> CentOS7.qcow2 파일과 Cirros.imt 파일 다운받기

13) sftp를 통해 qcow2/img 파일 업로드
파일질라를 통해서 172.25.0.10(ID:root PW:kt010 Port=22(이유는 SFTP 같은 경우에는 22포트 사용)에 접속 후 디렉토리(root)에 qcow,img 파일 업로드

14) 이미지 생성
openstack image create —file=/root/CentOS-7-x86_64-GenericCloud.qcow2 —disk-format qcow2 —unprotected centos_img
openstack image create —file=/root/cirros-0.4.0-x86_64-disk.img —disk-format qcow2 —unprotected cirros_img
openstack image list(centos_img,cirros_img 이미지 파일 생성되었는지 확인)

16) 보안 그룹 생성 및 규칙 생성(sec1에 3개의 규칙 추가)
openstack security group create sec1
openstack security group rule create —protocol tcp —dst-port 80 —ingress sec1
openstack security group rule create —protocol tcp —dst-port 22 —ingress sec1
openstack security group rule create —protocol icmp —ingress sec1

17)인스턴스 설치 명령어
Network 확인법 : Private 네트워크 확인(openstack network list)에서 Private ip를 net-id에 넣어주기(private)
openstack server create —image centos_img —flavor m1.myflavor —security-group sec1 —key-name key1 —nic net-id=(프라이빗 네트워크 ID) centos_instance (centos 인스턴스 생성)
openstack server create —image cirros_img —flavor m1.myflavor —security-group sec1 —key-name key1 —nic net-id=(프라이빗 네트워크 ID) cirros_instance (cirros 인스턴스 생성)

*인스턴스 확인
openstack server list (centos_instance,cirros_instance 인스턴스 파일 생성됐는지 확인)

18)플로팅 IP에 CentOS,cirros 붙여주기.
openstack floating ip list (Centos,Cirros 인스턴스에 붙여주기 위한 Floating ip를 찾기) 
openstack server add floating ip centos_instance 172.25.0.xx(임의의 Floating Ip 센트OS 부여)
openstack server add floating ip cirros_instance 172.25.0.xx(임의의 Floating Ip 시로스 부여)

*주의사항 : 플로팅 IP에 Centos,Cirros를 붙이고, 컴퓨터의 사정에 따라 약간 시간이 흐른후, ssh 접속가능)

*인스턴스 확인
openstack server list

ssh -i key1.pem cirros@172.25.xx(시로스 접속 가능한지 확인)
exit (exit를 통해 cirros와의 접속 끊고, User1으로 접속 가능)
. ./keystonerc_user1 (User1으로 전환)

19)볼륨 생성(빈 볼륨 & CentOS 볼륨)
openstack volume create —size 1 —type iscsi data-volume
openstack volume create —size 10 —type iscsi —image centos_img root-volume2
nova list (=openstack server list)
openstack volume list (볼륨 리스트 확인)
openstack server add volume centos_instance data-volume (서버에 볼륨 디스크를 붙여줌.)
(nova volume-attach centos_server 4b0e4343-4777-4cfa-a74c-5acab0422ddb /dev/vdb)

20) snapshot (스냅샷 : 백업 역할)
openstack volume list
openstack volume snapshot list
openstack volume snapshot create —force —volume data-volume volume-snapshot
openstack volume snapshot list

21) SWIFT Container 생성(오브젝트 스토리지 생성)
swift list
openstack container create busan_container
(openstack swift create container busan_container)

swift upload busan_container /root/answers.txt (업로드)
swift list busan_container (busan 컨테이너에 있는 리스트를 보여줌.)
swift download busan_container root/answers.txt (다운로드)

------------------------------------------------------------------------------------------------------------------------------
참고 사항
22)파티션 생성
ssh -i /root/key1.pem centos@172.25.0.XX
*인스턴스 확인
openstack server list
lsblk
fdisk -l
df -h
su -
fdisk /dev/vdb (파티션)

[root@centos-instance ~]# lsblk
NAME MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
vda 253:0 0 10G 0 disk
mqvda1 253:1 0 10G 0 part /
vdb 253:16 0 1G 0 disk

[root@centos-instance ~]# fdisk /dev/vdb
Welcome to fdisk (util-linux 2.23.2).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.
Device does not contain a recognized partition table
Building a new DOS disklabel with disk identifier 0×39d56afc.
Command (m for help): m (Command Action 이 확인하기 위함)
Command action
a toggle a bootable flag
b edit bsd disklabel
c toggle the dos compatibility flag
d delete a partition
g create a new empty GPT partition table
G create an IRIX (SGI) partition table
l list known partition types
m print this menu
n add a new partition
o create a new empty DOS partition table
p print the partition table
q quit without saving changes
s create a new empty Sun disklabel
t change a partition’s system id
u change display/entry units
v verify the partition table
w write table to disk and exit
x extra functionality (experts only)
Command (m for help): n (New Partion 생성)
Partition type:
p primary (0 primary, 0 extended, 4 free)
e extended
Select (default p): p
Partition number (1-4, default 1): (키보드 Enter)
First sector (2048-2097151, default 2048): (키보드 Enter)
Using default value 2048
Last sector, +sectors or +size{K,M,G} (2048-2097151, default 2097151): (키보드 Enter)
Using default value 2097151
Partition 1 of type Linux and of size 1023 MiB is set
Command (m for help): m ( Command Action 이 확인하기 위함)
Command action
a toggle a bootable flag
b edit bsd disklabel
c toggle the dos compatibility flag
d delete a partition
g create a new empty GPT partition table
G create an IRIX (SGI) partition table
l list known partition types
m print this menu
n add a new partition
o create a new empty DOS partition table
p print the partition table
q quit without saving changes
s create a new empty Sun disklabel
t change a partition’s system id
u change display/entry units
v verify the partition table
w write table to disk and exit
x extra functionality (experts only)
Command (m for help): w 
The partition table has been altered!
Calling ioctl() to re-read partition table.
Syncing disks.

lsblk 로 보면 파티션 vdb1이 생성한 걸 확인 가능.

mkfs.ext4 /dev/vdb1(포맷)
포맷하는 이유:linux에서 읽을수 있도록 파일 시스템을 읽을수 있도록 해주는 것.

mkdir /mnt/busan
mount /dev/vdb1 /mnt/busan(마운트)

vi /mnt/busan/hello
cat /mnt/busan/hello
exit
exit

cd /tmp
swift download busan_container root/answers.txt(다운로드할때는 root앞에 /가 없애야함.)

23)키페어 제거 방법
rm /root/.ssh/known_hosts (만약에 기존의 키값을 지울때)
cat /root/.ssh/known_hosts

24)센토스 인스턴스 접속 및 HTTP 설정
ls -l

centos로 접속
ssh -i key1.pem centos@172.25.0.xx
sudo passwd(관리자 권한의 패스워드 설정)

su – (관리자 권한 접속)
yum install -y httpd (에러가 나올꺼임 Because, DNS가 이상하게 잡혀있음.)

vi /etc/resolv.conf(접속 해서 DNS 8.8.8.8로 수정)
yum install -y httpd(Pass)
systemctl enable httpd
systemctl restart httpd

cat /etc/httpd/conf/httpd.conf|grep DocumentRoot
vi /var/www/html/hi.html 에 접속해서 HI!!! 작성 (wq;)

25)인스턴스에 볼륨 Add 및 Remove 방법
openstack server remove volume centos_instance data-volume
(nova volume-detach centos_server 4b0e4343-4777-4cfa-a74c-5acab0422ddb)
openstack server add volume centos_instance data-volume
