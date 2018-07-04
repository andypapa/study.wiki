1) openstack 설치 (주의 Controller에서 수행)
yum install -y centos-release-openstack-queens (Openstack Queens 버전 다운로드)
        (yum install -y https://rdoproject.org/repos/rdo-release.rpm) (Openstack 최신 버전 다운로드 할때)
        (or yum install -y https://repos.fedorapeople.org/repos/openstack/openstack-newton/rdo-release-newton-5.noarch.rpm)
        (or yum install -y centos-release-openstack-newton)

yum update -y (Openstack 업데이트)

yum install -y openstack-packstack (Openstack-Packstack 다운로드)
         (allinone 설치 시 #packstack —allinone)

packstack --gen-answer-file /root/answers.txt (Openstack-Packstack 설치 설정값 파일 생성)

vi /root/answers.txt (Openstack-Packstack 설치 설정값 파일 조정)
CONFIG_DEFAULT_PASSWORD=openstack (기본 패스워드)
CONFIG_NTP_SERVERS=kr.pool.ntp.org (NTP 서버) 
CONFIG_COMPUTE_HOSTS=172.25.0.10,172.25.0.11 (두번째 서버 IP 지정)
CONFIG_KEYSTONE_ADMIN_PW=openstack (Keystone 패스워드 )
CONFIG_CINDER_VOLUMES_SIZE=10G (변경)
CONFIG_NEUTRON_OVS_BRIDGE_MAPPINGS=extnet:br-ex (외부네트워크 이름:OVS 외부브릿지 이름 변경)
CONFIG_NEUTRON_OVS_BRIDGE_IFACES=br-ex:ens33 (외부 브릿지와 연결할 인터페이스, ens33 시스템 첫번재 인터페에이스-NAT연결 변경)
CONFIG_NEUTRON_OVS_TUNNEL_IF=ens34 (터널 인터페이스, ens34 시스템의 두번째 인터페이스- Host-only 연결 변경)
CONFIG_PROVISION_DEMO=n (데모 미설치 변경)
CONFIG_HORIZON_SSL=n (변경)

packstack --answer-file /root/answers.txt (Openstack-Packstack 설치 설정값에 따라 업데이트/ Compute 실행하고 다음명령어 실행)
       - 설치중 root 패스워드 입력
yum -y install openstack-utils (Openstack-Util 프로그램 설치)
openstack-status
openstack-service restart
