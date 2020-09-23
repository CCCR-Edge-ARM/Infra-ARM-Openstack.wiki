# Image Service
- Image Service : 사용자에게 가상머신 이미지 검색, 등록, 사용을 제공
- root 계정으로 진행
- 모든 비밀번호는 stack
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE glance;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'localhost' IDENTIFIED BY 'stack';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'%' IDENTIFIED BY 'stack';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
![1](https://user-images.githubusercontent.com/66814895/93975761-e10db780-fdb2-11ea-9cd1-eb885d34d288.png)
### 2) Glance 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# glance 유저 생성
$ openstack user create --domain default --password-prompt glance
```
![2](https://user-images.githubusercontent.com/66814895/93975763-e1a64e00-fdb2-11ea-88c9-31bc7a45f0f6.png)
```
# service 프로젝트의 glance유저에게 admin 권한 부여
$ openstack role add --project service --user glance admin

# glance 서비스 생성
$ openstack service create --name glance --description "OpenStack Image" image
```
![3](https://user-images.githubusercontent.com/66814895/93975765-e23ee480-fdb2-11ea-881c-1956776b75f4.png)
```
# Image service API endpoint - public 생성
$ openstack endpoint create --region RegionOne image public http://controller:9292
```
![4](https://user-images.githubusercontent.com/66814895/93975766-e2d77b00-fdb2-11ea-9c30-81f5209b30e3.png)
```
# Image service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne image internal http://controller:9292
```
![5](https://user-images.githubusercontent.com/66814895/93975769-e3701180-fdb2-11ea-8a74-44814caaa18c.png)
```
# Image service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne image admin http://controller:9292
```
![6](https://user-images.githubusercontent.com/66814895/93975771-e408a800-fdb2-11ea-8a97-f7bdfe6d233f.png)
### 3) Glance 설치 및 설정
```bash
$ apt install glance
```
![7](https://user-images.githubusercontent.com/66814895/93975775-e408a800-fdb2-11ea-8ecb-763d87bddcb8.png)
```
$ vi /etc/glance/glance-api.conf
# 해당부분만 변경 및 추가

[database]
...
connection = mysql+pymysql://glance:stack@controller/glance
```
![8](https://user-images.githubusercontent.com/66814895/93975778-e4a13e80-fdb2-11ea-8dbe-1df952fc7772.png)
```
[keystone_authtoken]
...
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = glance
password = stack
```
![9](https://user-images.githubusercontent.com/66814895/93975779-e539d500-fdb2-11ea-84bd-efae7f2d16ac.png)
```
[paste_deploy]
...
flavor = keystone
```
![10](https://user-images.githubusercontent.com/66814895/93975782-e5d26b80-fdb2-11ea-9bc9-9490c7904097.png)
```
[glance_store]
...
stores = file,http
default_store = file
filesystem_store_datadir = /var/lib/glance/images/
```
![11](https://user-images.githubusercontent.com/66814895/93975784-e66b0200-fdb2-11ea-8b88-99d0dbd2e8aa.png)
- 참고<br>
오픈스택 Glance 문서에는 glance-registry 서비스와 API를 설정하는것이 있지만
Queens release부터 glance-registry를 지원 중단함으로서 
Queens release 이상을 사용한다면 glance-registry 설정 할 필요가 없음 
### 4) DB 동기화
```bash
# 무시) /usr/lib/python3/dist-packages/pymysql/cursors.py:165: Warning: (1280, "Name 'alembic_version_pkc' ignored for PRIMARY key.")
$ su -s /bin/sh -c "glance-manage db_sync" glance
```
![12](https://user-images.githubusercontent.com/66814895/93975786-e66b0200-fdb2-11ea-9ec6-047b79097593.png)
### 5) Glance-api 재시작
```bash
$ service glance-api restart
```
![13](https://user-images.githubusercontent.com/66814895/93975788-e79c2f00-fdb2-11ea-8eaa-3fb8132c5dcc.png)
### 6) Verify operation - 이미지 업로드
```bash
# admin 계정으로 접속
$ . admin-openrc

# 이미지 업로드를 위해 cirros 이미지 다운
$ wget http://download.cirros-cloud.net/0.5.1/cirros-0.5.1-x86_64-disk.img

# cirros 이미지 업로드
$ openstack image create "cirros" \
  --file cirros-0.5.1-x86_64-disk.img \
  --disk-format qcow2 --container-format bare \
  --public
```
![14](https://user-images.githubusercontent.com/66814895/93975790-e79c2f00-fdb2-11ea-8d8f-e0534c3bf38a.png)
```
# 이미지 업로드 확인
$ openstack image list
```
![15](https://user-images.githubusercontent.com/66814895/93975791-e834c580-fdb2-11ea-9854-caca03c17fb9.png)