VMWare 실행
1)네트워크 구성
Edit => Virtual Network Editor
VMnet1: subnet IP 192.168.0.0 
VMnet8: subnet IP 172.25.0.0 => NAT Setting 172.25.0.2(Gateway IP)

2)VM 생성
File > New Virtual Machine Wizard > Custom=>Workstation 14.x=> I will install the operating system later => LInux(Centos 7 64bit) => 
Name: controller => Number of process(코어 개수):4 Number of core per processor(쓰레드 기술):1 => 
8Gbyte => NAT=> LSI Logic(recommended) => SCCI => Create a new virtual disk => 100Gbyte/Store virtual disk as a single file=>
Customize Hardware Custom => Add/ Network Adapter(생성된 Network Adapter는 Host Only로 변경)

3)VM 설정
생성된 VM 마우스 우측 클릭 => Settings => Processor 탭에서 Virtualization engine 3개 체크 => 
CD/DVD 탭에서 Use ISO images file 클릭 후 Browse를 통해 CentOS DVD.iso (CentOS-7--x86_64-xxx file) 선택 => 
ADD를 통해 NetworkAdapter 생성 => 생성된 Network Adapter2는 Host-Only로 변경

4)VM 실행 및 Centos 설치
VM 실행 => Centos Install 설치

(VM 설정 경우에는 교육자료/오픈 스택 설치 매뉴얼 설명 보시면 더욱 도움이 될 것 같습니다.)
