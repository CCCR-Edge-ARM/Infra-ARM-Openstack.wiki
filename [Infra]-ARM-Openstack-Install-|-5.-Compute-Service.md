# Compute Service
- Compute Service : 클라우드 컴퓨팅 시스템을 관리<br>
  Nova를 통하여 가상머신을 생성, 삭제 및 관리

## 1. Controller Node 설정
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE nova_api;
MariaDB [(none)]> CREATE DATABASE nova;
MariaDB [(none)]> CREATE DATABASE nova_cell0;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'localhost' IDENTIFIED BY 'stack';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'%' IDENTIFIED BY 'stack';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'localhost' IDENTIFIED BY 'stack';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'%' IDENTIFIED BY 'stack';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'localhost' IDENTIFIED BY 'stack';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'%' IDENTIFIED BY 'stack';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
![1](https://user-images.githubusercontent.com/66814895/94181774-ed8d2f80-feda-11ea-98c3-55ffb5961627.png)
### 2) Nova 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# nova 유저 생성
$ openstack user create --domain default --password-prompt nova
```
![2](https://user-images.githubusercontent.com/66814895/94181778-eebe5c80-feda-11ea-8d32-a42111d61409.png)
```
# service 프로젝트의 nova유저에게 admin 권한 부여
$ openstack role add --project service --user nova admin

# nova 서비스 생성
$ openstack service create --name nova \
  --description "OpenStack Compute" compute
```
![3](https://user-images.githubusercontent.com/66814895/94181780-eebe5c80-feda-11ea-8a8b-5935f5b6479b.png)
```
# Compute service API endpoint - public 생성
$ openstack endpoint create --region RegionOne \
  compute public http://controller:8774/v2.1
```
![4](https://user-images.githubusercontent.com/66814895/94181781-ef56f300-feda-11ea-92e2-80085d3ed451.png)
```
# Compute service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne \
  compute internal http://controller:8774/v2.1
```
![5](https://user-images.githubusercontent.com/66814895/94181782-efef8980-feda-11ea-9d73-0945115fbb7c.png)
```
# Compute service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne \
  compute admin http://controller:8774/v2.1
```
![6](https://user-images.githubusercontent.com/66814895/94181783-efef8980-feda-11ea-96bf-212c60520513.png)
### 3) Nova 설치 및 설정
```bash
$ apt install nova-api nova-conductor nova-consoleauth \
  nova-novncproxy nova-scheduler
```
![7](https://user-images.githubusercontent.com/66814895/94181785-f0882000-feda-11ea-98fb-3b827481a6d7.png)
```
$ vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가

[api_database]
...
connection = mysql+pymysql://nova:stack@controller/nova_api
```
![8](https://user-images.githubusercontent.com/66814895/94181786-f120b680-feda-11ea-881c-7f828bef4758.png)
```
[database]
...
connection = mysql+pymysql://nova:stack@controller/nova
```
![제목 없음](https://user-images.githubusercontent.com/66814895/94182387-e1ee3880-fedb-11ea-93ef-d7146c2af4ce.png)
```
[DEFAULT]
...
transport_url = rabbit://openstack:stack@controller
my_ip = 192.168.0.2
use_neutron = true
firewall_driver = nova.virt.firewall.NoopFirewallDriver
```
![9](https://user-images.githubusercontent.com/66814895/94181788-f1b94d00-feda-11ea-9122-a06fb45aca00.png)
```
[api]
...
auth_strategy = keystone
```
![10](https://user-images.githubusercontent.com/66814895/94181790-f1b94d00-feda-11ea-84e7-b47d76077540.png)

```
[keystone_authtoken]
...
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = nova
password = stack
```
![11](https://user-images.githubusercontent.com/66814895/94181791-f251e380-feda-11ea-871a-fcaa2e30b4bb.png)

```
[vnc]
enabled = true
...
server_listen = 192.168.0.2
server_proxyclient_address = 192.168.0.2
```
![12](https://user-images.githubusercontent.com/66814895/94181792-f2ea7a00-feda-11ea-9c31-bedbe905f047.png)

```
[glance]
...
api_servers = http://controller:9292
```
![13](https://user-images.githubusercontent.com/66814895/94181794-f3831080-feda-11ea-8249-06fb37216e35.png)

```
[oslo_concurrency]
...
lock_path = /var/lib/nova/tmp
```

![제목 없음2](https://user-images.githubusercontent.com/66814895/94182924-a2741c00-fedc-11ea-8318-9b9b3d8de5c6.png)


```
[placement]
# 다른 옵션은 주석처리로 비활성화
...
region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://controller:5000/v3
username = placement
password = stack
```
![14](https://user-images.githubusercontent.com/66814895/94181797-f41ba700-feda-11ea-943b-75634a486c80.png)


### 4) DB 동기화
```bash
# nova-api database 구성
$ su -s /bin/sh -c "nova-manage api_db sync" nova

# cell0 database 등록
$ su -s /bin/sh -c "nova-manage cell_v2 map_cell0" nova

# cell1 cell 생성
$ su -s /bin/sh -c "nova-manage cell_v2 create_cell --name=cell1 --verbose" nova

# nova database 구성
# 무시) /usr/lib/python3/dist-packages/pymysql/cursors.py:165: Warning: (1831, 'Duplicate index `block_device_mapping_instance_uuid_virtual_name_device_name_idx`. This is deprecated and will be disallowed in a future release')
#  result = self._query(query)
# /usr/lib/python3/dist-packages/pymysql/cursors.py:165: Warning: (1831, 'Duplicate index `uniq_instances0uuid`. This is deprecated and will be disallowed in a future release')
#  result = self._query(query)
$ su -s /bin/sh -c "nova-manage db sync" nova

# nova cell0와 cell1이 등록 되었는지 확인
$ su -s /bin/sh -c "nova-manage cell_v2 list_cells" nova
```
![15](https://user-images.githubusercontent.com/66814895/94181801-f4b43d80-feda-11ea-9104-9378ce71e25e.png)

### 5) Nova 재시작
```bash
$ service nova-api restart
```
![16](https://user-images.githubusercontent.com/66814895/94181802-f4b43d80-feda-11ea-916e-ef4cef1cb295.png)
```
$ service nova-scheduler restart
```

![17](https://user-images.githubusercontent.com/66814895/94181803-f54cd400-feda-11ea-8c76-07d0e56d47b7.png)
```
$ service nova-consoleauth restart
```

```
$ service nova-conductor restart
```
![18](https://user-images.githubusercontent.com/66814895/94181807-f5e56a80-feda-11ea-90ac-752b91d7e1dd.png)
```
$ service nova-novncproxy restart
```
![19](https://user-images.githubusercontent.com/66814895/94181810-f67e0100-feda-11ea-841d-933e5ac72d25.png)
## 2. Compute Node 설정
### 1) Nova 설치 및 설정
```bash
$ apt install nova-compute

$ vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가

[DEFAULT]
...
transport_url = rabbit://openstack:stack@controller
my_ip = 192.168.0.3
use_neutron = true
firewall_driver = nova.virt.firewall.NoopFirewallDriver
```
![2](https://user-images.githubusercontent.com/66814895/94532582-06019f00-0279-11eb-8ebe-7a4958c8e9ab.png)
```
[api]
...
auth_strategy = keystone
```
![3](https://user-images.githubusercontent.com/66814895/94532214-87a4fd00-0278-11eb-804e-df9f01d9ebe0.png)
```
[keystone_authtoken]
...
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = nova
password = stack
```
![4](https://user-images.githubusercontent.com/66814895/94532215-883d9380-0278-11eb-87fc-77321972dbc7.png)
```
[vnc]
...
enabled = true
server_listen = 0.0.0.0
server_proxyclient_address = 192.168.0.3
novncproxy_base_url = http://controller:6080/vnc_auto.html
```
![5](https://user-images.githubusercontent.com/66814895/94532217-88d62a00-0278-11eb-9f63-4b6272fa55e6.png)
```
[glance]
...
api_servers = http://controller:9292
```
![6](https://user-images.githubusercontent.com/66814895/94532220-896ec080-0278-11eb-9dfc-1b79df8f5498.png)
```
[oslo_concurrency]
...
lock_path = /var/lib/nova/tmp
```
![7](https://user-images.githubusercontent.com/66814895/94532225-8a075700-0278-11eb-9f28-1419c7a77fc3.png)
```
[placement]
...
region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://controller:5000/v3
username = placement
password = stack
```
![8](https://user-images.githubusercontent.com/66814895/94532226-8a075700-0278-11eb-927d-f134305690d1.png)
### 2) Compute Node 가상화 지원 확인
>```bash
># compute Node가 가상 머신에 대한 하드웨어 가속을 지원하는지 확인
>$ egrep -c '(vmx|svm)' /proc/cpuinfo
># 결과값이 1보다 커야 가상머신 생성 가능
>
># 결과값이 0일때
>$ vi /etc/nova/nova-compute.conf
>
>[libvirt]
>...
>virt_type = qemu
>```

[Openstack 가상화 타입 확인](https://docs.openstack.org/nova/latest/user/support-matrix.html)<br>

![9](https://user-images.githubusercontent.com/66814895/94532228-8a9fed80-0278-11eb-94b5-3bb27e1eae27.png)

- arm64(aarch64)는 amdx86_64와 다르기 때문에 하드웨어 가속 확인 명령어가 작동하지 않음
- Openstack에서 가상화 타입 확인을 해보면 Libvirt QEMU는 amdx86_64만 지원, Libvirt KVM은 amdx86_64, arm64(aarch64) 둘다 지원 하므로서 
nova-compute.conf에서 virt_type을 kvm으로 설정 해주어야함

> virt_type = qemu 로 설정하고 인스턴스 생성할 시 오류 발생
>```
>nova-compute.log 파일 내용중
>...
>Failed to build and run instance: libvirt.libvirtError: unsupported configuration: CPU mode 'host-passthrough' for aarch64 qemu domain on aarch64 host >is not supported by hypervisor
>...
>WARNING nova.virt.libvirt.driver [-] The libvirt driver is not tested on qemu/aarch64 by the OpenStack project and thus its quality can not be ensured.
>For more information, see: https://docs.openstack.org/nova/latest/user/support-matrix.html
>```
>위의 버그문이 생성되면서 인스턴스 생성이 실패함
- kvm 설치
```
$ sudo apt-get install qemu-kvm libvirt-bin virtinst bridge-utils cpu-checker

$ sudo adduser $USER kvm

$ kvm-ok

# [solved] UEFI not supported 이슈

$ sudo add-apt-repository -y cloud-archive:stein

$ sudo apt update

$ sudo apt install -y virt-manager qemu-efi

### 5) Nova 재시작
```bash
$ service nova-compute restart
```

## 3. Compute Node를 cell database에 추가
```bash
# controller에서 실행
# admin 계정으로 접속
$ . admin-openrc

# compute host가 데이터베이스 안에 있는지 확인

# compute host 탐색
$ su -s /bin/sh -c "nova-manage cell_v2 discover_hosts --verbose" nova
```
![11](https://user-images.githubusercontent.com/66814895/94532696-292c4e80-0279-11eb-8d7c-78e7306e583d.png)
```
# compute host 탐색에서 확인된 unmapped compute의 값이 0이라면 수동으로 새로운 compute node를 추가해줘야함
# 새로운 compute node를 추가
$ nova-manage cell_v2 discover_hosts

$ openstack compute service list --service nova-compute
```
![10](https://user-images.githubusercontent.com/66814895/94532229-8bd11a80-0278-11eb-94fe-62d76683c3a5.png)

## 4. Verify operation - Controller Node -- Compute Node 확인
```bash
# controller에서 실행
# admin 계정으로 접속
$ . admin-openrc

# Compute Service가 성공적으로 시작 / 등록 되었는지 확인
# 이 명령어의 결과값은 controller node의 사용 준비된 2개의 서비스 컴포넌트와 compute node의 사용준비된 1개의 서비스 컴포넌트가 출력 되어야 함
$ openstack compute service list
```
![20](https://user-images.githubusercontent.com/66814895/94181812-f67e0100-feda-11ea-8654-818ea7022992.png)
```
# 구성한 서비스의 엔드포인트가 Identity 서비스와 연결이 되었는지 확인
$ openstack catalog list
```

![21](https://user-images.githubusercontent.com/66814895/94181815-f7169780-feda-11ea-84ef-4d42e26ce095.png)
```
# 이미지 업로드 확인
$ openstack image list
```

![22](https://user-images.githubusercontent.com/66814895/94181816-f7af2e00-feda-11ea-98ec-35b0955f8240.png)
```
# 셀과 placement서비스의 작동 확인
$ nova-status upgrade check

```

![23](https://user-images.githubusercontent.com/66814895/94181817-f847c480-feda-11ea-9bb2-6f18c25ef0e2.png)