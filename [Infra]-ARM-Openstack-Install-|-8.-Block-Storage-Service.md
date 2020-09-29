# Block Storage Service
- Block Storage Service : 인스턴스 에게 블록스토리지를 제공
## 1. Controller Node 설정
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE cinder;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'localhost' IDENTIFIED BY 'dkagh1';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'%' IDENTIFIED BY 'stack';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
![1](https://user-images.githubusercontent.com/66814895/94535332-6e9e4b00-027c-11eb-9add-a5d902a505e1.png)
### 2) Cinder 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# cinder 유저 생성
$ openstack user create --domain default --password-prompt cinder
```
![2](https://user-images.githubusercontent.com/66814895/94535336-6fcf7800-027c-11eb-89f2-4c2109c4df35.png)
```
# service 프로젝트의 cinder유저에게 admin 권한 부여
$ openstack role add --project service --user cinder admin

# cinderv2 서비스 생성
$ openstack service create --name cinderv2 \
  --description "OpenStack Block Storage" volumev2
```
![3](https://user-images.githubusercontent.com/66814895/94535337-70680e80-027c-11eb-9aba-44b604849f43.png)
```
# cinderv3 서비스 생성
$ openstack service create --name cinderv3 --description "OpenStack Block Storage" volumev3
```
![4](https://user-images.githubusercontent.com/66814895/94535340-70680e80-027c-11eb-94b3-932ba4778613.png)
```
# cinderv2 service API endpoint - public 생성
$ openstack endpoint create --region RegionOne volumev2 public http://controller:8776/v2/%\(project_id\)s
```
![5](https://user-images.githubusercontent.com/66814895/94535342-7100a500-027c-11eb-8daa-09c87e16c1b4.png)
```
# cinderv2 service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne volumev2 internal http://controller:8776/v2/%\(project_id\)s
```
![6](https://user-images.githubusercontent.com/66814895/94535344-71993b80-027c-11eb-9f6a-eacd1a0c83c3.png)
```
# cinderv2 service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne volumev2 admin http://controller:8776/v2/%\(project_id\)s
```
![7](https://user-images.githubusercontent.com/66814895/94535348-7231d200-027c-11eb-9960-c690ca27d245.png)
```
# cinderv3 service API endpoint - public 생성
$ openstack endpoint create --region RegionOne volumev3 public http://controller:8776/v3/%\(project_id\)s
```
![8](https://user-images.githubusercontent.com/66814895/94535349-7231d200-027c-11eb-92db-bcdee95cb476.png)
```
# cinderv3 service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne volumev3 internal http://controller:8776/v3/%\(project_id\)s
```
![9](https://user-images.githubusercontent.com/66814895/94535351-72ca6880-027c-11eb-9e6a-248300eaaf20.png)
```
# cinderv3 service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne volumev3 admin http://controller:8776/v3/%\(project_id\)s
```
![10](https://user-images.githubusercontent.com/66814895/94535355-7362ff00-027c-11eb-9b03-9ff4f5ab4be2.png)
### 3) Cinder 설치 및 설정
```bash
$ apt install cinder-api cinder-scheduler
```
![11](https://user-images.githubusercontent.com/66814895/94535358-73fb9580-027c-11eb-99ec-c7e472144736.png)
```
$ vi /etc/cinder/cinder.conf
# 해당부분만 변경 및 추가

[database]
connection = mysql+pymysql://cinder:stack@controller/cinder
```
![13](https://user-images.githubusercontent.com/66814895/94535364-752cc280-027c-11eb-98c8-469e968e7f6d.png)
```
[DEFAULT]
transport_url = rabbit://openstack:stack@controller
auth_strategy = keystone
my_ip = 192.168.0.2
```
![12](https://user-images.githubusercontent.com/66814895/94535361-74942c00-027c-11eb-9a1c-6d76ec651e58.png)
```
[keystone_authtoken]
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = cinder
password = stack
```
![14](https://user-images.githubusercontent.com/66814895/94535365-75c55900-027c-11eb-99dd-90b8b400a804.png)
```
[oslo_concurrency]
lock_path = /var/lib/cinder/tmp
```
![15](https://user-images.githubusercontent.com/66814895/94535366-765def80-027c-11eb-9df2-d7606bca9590.png)
```
$ vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가
...
[cinder]
os_region_name = RegionOne
```
![17](https://user-images.githubusercontent.com/66814895/94535374-778f1c80-027c-11eb-9a08-a9994ad833ae.png)

### 4) DB 동기화
```bash
$ su -s /bin/sh -c "cinder-manage db sync" cinder
```
![16](https://user-images.githubusercontent.com/66814895/94535371-76f68600-027c-11eb-99a4-1a51b49ff7f7.png)
### 5) Cinder 재시작
```bash
$ service nova-api restart
```
![18](https://user-images.githubusercontent.com/66814895/94535380-7827b300-027c-11eb-8b95-b9180aa69a6b.png)
```
$ service cinder-scheduler restart
```
![19](https://user-images.githubusercontent.com/66814895/94535383-7827b300-027c-11eb-961b-c14fb21305bb.png)
```
$ service apache2 restart
```
## 2. Copute Node 설정
- Compute Node에 Strorage Node역할 부여
### 1) 볼륨그룹 생성 및 설정
```bash
# lvm2 프로비저닝 툴 설치
$ apt install lvm2 thin-provisioning-tools
```

![20](https://user-images.githubusercontent.com/66814895/94538697-4c59fc80-027f-11eb-98b7-da218021709e.png)
```
# pv, vg 확인
$ pvdisplay
```


![332](https://user-images.githubusercontent.com/66814895/94538904-8deaa780-027f-11eb-9348-5af3982b528b.png)
```
$ lvdisplay
```

![331](https://user-images.githubusercontent.com/66814895/94535420-7fe75780-027c-11eb-958d-2af72340fdf8.png)
```
$ vi /etc/lvm/lvm.conf
# 해당부분만 변경 및 추가

devices {
...
filter = [ "a/sda2/", "r/.*/"]
```
![21](https://user-images.githubusercontent.com/66814895/94535390-7958e000-027c-11eb-9b49-7fccb4eb50fd.png)
```
# 비활성 목록
#data_alignment_offset_detection = 1
```
![22](https://user-images.githubusercontent.com/66814895/94535393-7b22a380-027c-11eb-8b4a-7ca90af854f4.png)
```
#thin_pool_metadata_require_separate_pvs = 0
```
![23](https://user-images.githubusercontent.com/66814895/94535395-7b22a380-027c-11eb-8452-6c791d9753d2.png)
```
#thin_pool_autoextend_threshold = 100
```
![24](https://user-images.githubusercontent.com/66814895/94535398-7bbb3a00-027c-11eb-896a-09f476146009.png)
### 2) Cinder 설치 및 설정
```bash
$ apt install cinder-volume
```
![25](https://user-images.githubusercontent.com/66814895/94535399-7c53d080-027c-11eb-8492-0fa863f0c289.png)
```
$ vi /etc/cinder/cinder.conf
# 해당부분만 변경 및 추가

[database]
...
connection = mysql+pymysql://cinder:stack@controller/cinder
```
![27](https://user-images.githubusercontent.com/66814895/94535403-7d84fd80-027c-11eb-9572-ee3c9c664c7d.png)
```
[DEFAULT]
...
transport_url = rabbit://openstack:stack@controller
my_ip = 192.168.123.22
auth_strategy = keystone
enabled_backends = lvm
glance_api_servers = http://controller:9292
backup_driver = cinder.backup.drivers.swift
backup_swift_url = SWIFT_URL
```
![26](https://user-images.githubusercontent.com/66814895/94535401-7cec6700-027c-11eb-8a07-ac95cf553096.png)
```
[keystone_authtoken]
...
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_id = default
user_domain_id = default
project_name = service
username = cinder
password = stack
```
![28](https://user-images.githubusercontent.com/66814895/94535407-7d84fd80-027c-11eb-853d-3741b9ae53d8.png)
```
[lvm]
...
volume_driver = cinder.volume.drivers.lvm.LVMVolumeDriver
volume_group = cinder-volumes
iscsi_protocol = iscsi
iscsi_helper = tgtadm
```
![29](https://user-images.githubusercontent.com/66814895/94535409-7e1d9400-027c-11eb-9290-8d515ef6a2f8.png)
```
[oslo_concurrency]
...
lock_path = /var/lib/cinder/tmp
```
![30](https://user-images.githubusercontent.com/66814895/94535412-7eb62a80-027c-11eb-83eb-395cf64a03c1.png)
```
### 3) Cinder 재시작
```bash
$ service tgt restart
$ service cinder-volume restart
```

## 4. Verify operation - Block Storage Service 확인
```bash
# controller에서 실행
# admin 계정으로 접속
$ . admin-openrc
$ openstack volume service list
```

![32](https://user-images.githubusercontent.com/66814895/94535418-7fe75780-027c-11eb-8c1d-df66b4d9d990.png)