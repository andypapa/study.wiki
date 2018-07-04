'Openstack 구현 실습 과정' 시나리오

1.Openstack 설치 사항

-기본 패스워드 : gtopenstack

-NTP 서버 : kr.pool.ntp.org

-컴퓨트 호스트 : (두번째 서버 IP 지정)

-Keystone 패스워드 : gtopenstack

-외부 네트워크 이름 : extnet

-OVS 외부 네트워크 이름 : br-ex

-외부 브릿지와 연결할 인터페이스 : ens33

-터널 인터페이스 : ens34

-데모 미설치

openstack 설치
yum install -y centos-release-openstack-queens (Openstack Queens 버전 다운로드)

yum update -y (Openstack 업데이트)

yum install -y openstack-packstack (Openstack-Packstack 다운로드)

packstack --gen-answer-file /root/answers.txt

vi /root/answers.txt (Openstack-Packstack 설치 설정값 파일 조정)

CONFIG_DEFAULT_PASSWORD=gtopenstack

CONFIG_NTP_SERVERS=kr.pool.ntp.org

CONFIG_COMPUTE_HOSTS=172.25.0.11

CONFIG_KEYSTONE_ADMIN_PW=gtopenstack

CONFIG_NEUTRON_OVS_BRIDGE_MAPPINGS=extnet:br-ex

CONFIG_NEUTRON_OVS_BRIDGE_IFACES=br-ex:ens33

CONFIG_NEUTRON_OVS_TUNNEL_IF=ens34

CONFIG_PROVISION_DEMO=n

packstack --answer-file /root/answers.txt

yum -y install openstack-utils

openstack-status

openstack-service restart

2.프로젝트 및 사용자 생성

프로젝트
-프로젝트 명 : GT

-쿼터 : Instance=5, RAM=2048M

source keystonerc_admin

프로젝트 생성
source keystonerc_admin

openstack project create GT

openstack quota set --instance 5 --ram 2048 GT

openstack project list (GT 프로젝트가 있는지 확인)

openstack quota list —compute

2)사용자

-기본 프로젝트 : GT

-사용자 명 : user1

-역할 : member

openstack user create --password gtopenstack --project GT user1 (패스워드:gtopenstack/ 최초 프로젝트 : GT/ 사용자 이름:user1)

openstack user show user1

프로젝트에 사용자, 역할 할당
openstack role add --project GT --user user1 member(text파일 깨짐으로 인해 member에 얖쪽 _붙여주기)

openstack role assignment list

3.플레이버 생성

-Flavor명 : m0.GT

-Flavor 사양 : VCPU:1,RAM=512M, 루트=10G, 스왑=1024M

플레이버 생성
openstack flavor create --ram 512 --disk 10 --vcpus 1 --swap 1024 m0.GT

openstack flavor show m0.GT

4.네트워크 생성

1)외부네트워크 생성

-이름:external

-서브넷이름: subext

-공급자 네트워크 유형 : flat

-물리 네트워크 이름 : extnet

-네트워크 주소 : (NAT에 할당된 네트워크 대역 지정)

-할당 풀 : 25번부터 100번까지(각자의 외부 IP에 따라 다름)

external 네트워크 생성(외부 네트워크 생성)
openstack network create --external --provider-network-type flat --provider-physical-network extnet external

openstack subnet create --network external --no-dhcp --allocation-pool start=172.25.0.25,end=172.25.0.100 --subnet-range 172.25.0.0/24 --gateway=172.25.0.2 subext

openstack network show external

openstack subnet show subext

2)내부 네트워크 생성

-이름 : internal

-서브넷 이름 : subint

-네트워크 주소 : 192.168.0.0/24

사용자 keystonerc 파일 생성
cp keystonerc_admin keystonerc_user1(admin 내용을 user1 복사)

사용자 User1 내용 수정
vi keystonerc_user1(uesr1 내용 수정)

②) V3.0일 경우

unset OS_SERVICE_TOKEN

export OS_USERNAME=user1 (변경)

export OS_PASSWORD='gtopenstack' (변경)

export OS_AUTH_URL=http://172.25.0.10:5000/v3

export PS1='[\u@\h \W(keystone_user1)]$ ' (변경)

export OS_PROJECT_NAME=GT (변경)

export OS_USER_DOMAIN_NAME=Default

export OS_PROJECT_DOMAIN_NAME=Default

export OS_IDENTITY_API_VERSION=3

. ./keystonerc_user1 (User1으로 전환)

internal 네트워크 생성(내부 네트워크 생성 및 설정)
#openstack network create --internal internal

#openstack subnet create --dhcp --subnet-range 192.168.0.0/24 --network internal subint

#openstack network show internal

#openstack subnet show subint

라우터 생성
-이름 : router1

-인터페이스 : subint

-게이트웨이 : external

라우터 생성
#openstack router create router1

#openstack router set --external-gateway external router1

#openstack router show router1

#openstack router add subnet router1 subint

#openstack router show router1

#openstack subnet list

#router1 Ping 확인(openstack router list에서 ID 확인해서 qrouter-(ID 넣음) ping 172.25.0.2)

#ip netns exec qrouter-(라우터ID) ping 172.25.0.2

#openstack router show router1

#openstack router list (router1)

4)유동 IP 생성

-GT 프로젝트에 유동 IP 2개 생성

Floating ip 생성(외부 네트워크에 IP 2개 생성)
openstack floating ip create external (Floating IP 생성)

openstack floating ip create external (Floating IP 생성)

openstack floating ip list (Floating IP 확인)

5.이미지 생성

-이름 : image01

-이미지 경로 : https://download.cirros-cloud.net/0.3.5-x86_64-disk.img

Cirros.img 파일 다운 받기 및 이미지 생성(크롬을 통해 다운로드)
https://download.cirros-cloud.net/0.3.5/cirros-0.3.5-x86_64-disk.img

sftp를 통해 img 파일 업로드
파일질라를 통해서 172.25.0.10(ID:root PW:kt010 Port=22(이유는 SFTP 같은 경우에는 22포트 사용)에 접속 후 디렉토리(root)에 qcow,img 파일 업로드

이미지 생성
openstack image create --file=/root/cirros-0.3.5-x86_64-disk.img --disk-format qcow2 --unprotected image01

openstack image list(image01 이미지 파일 생성되었는지 확인)

openstack image show image01(image01에 대한 상세한 정보)

6,보안그룹 및 키페어 생성

1)보안 그룹

-이름 : sec1

-규칙 : SSH,ALL ICMP

보안 그룹 생성 및 규칙 생성(sec1에 3개의 규칙 추가)
openstack security group create sec1

openstack security group rule create --protocol tcp --dst-port 22 --ingress sec1(SSH설정)

openstack security group rule create --protocol icmp --ingress sec1(ALL ICMP)

openstack security group show sec1

2)키페어

-이름 : key1

keypair 생성
openstack keypair create key1 > /root/key1.pem (key1 생성)

chmod 600 key1.pem (key1의 사용권한 설정)

openstack keypair list (key1 확인)

openstack keypair show key1(key1에 대한 상세한 정보)

7.인스턴스 실행

-이름 : vm01

-이미지 : image01

-플레이버 : m0.GT

-네트워크 : internal

-보안그룹 : sec1

-키페어 : key1

-유동 IP 하나 연결

16)인스턴스 설치 명령어

Network 확인법 : Internal 네트워크 확인(openstack network list)에서 Internal ip를 net-id에 넣어주기(internal)

openstack server create --image image01 --flavor m0.GT --security-group sec1 --key-name key1 --nic net-id=(프라이빗 네트워크 ID) vm01 (cirros 인스턴스 생성)

openstack server add floating ip vm01 172.25.0.xx(임의의 Floating Ip 시로스 부여)

openstack server show vm01(vm01에 대한 상세한 정보)

ssh -i key1.pem cirros@172.25.0.xx (Cirros인스턴스 SSH 접속 가능한지 확인)

exit

8.볼륨 생성 및 연결

-이름 : vol01

-사이즈 : 2G

-연결 : vm01

17)볼륨 생성(Cirros OS 볼륨)

openstack volume create --size 2 --image image01 vol01

openstack server add volume vm01 vol01(서버에 볼륨 디스크를 붙여줌.)

openstack server show vol01

9.볼륨 스낵샷 생성

-이름 : snap01

-스냅샷 기반 볼륨 이름 : vol02

-사이즈 : 3G

snapshot (스냅샷 : 백업 역할)
openstack volume create --size 3 vol02

openstack volume list

openstack volume snapshot list

openstack volume snapshot create --force --volume vol02 snap01

openstack volume snapshot list

openstack volume snapshot show snap01

10.오브젝트 스토리지 사용

-컨테이너 이름 : con1

-오브젝트 파일 : /root/answers.txt. 파일 업로드

SWIFT Container 생성(오브젝트 스토리지 생성)
swift list

openstack container create con01

swift upload con01 /root/answers.txt (업로드)

swift list con01 (con1 컨테이너에 있는 리스트를 보여줌.)