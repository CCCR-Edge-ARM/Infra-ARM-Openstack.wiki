# Placement Service 
- Placement Service : 리소스의 클래스 별 사용 가능한 양과 사용중인 양을 확인
- root 계정으로 진행
- 모든 비밀번호는 stack
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE placement;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON placement.* TO 'placement'@'localhost' IDENTIFIED BY 'stack';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON placement.* TO 'placement'@'%' IDENTIFIED BY 'stack';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
![1](https://user-images.githubusercontent.com/66814895/93977727-e0c2eb80-fdb5-11ea-874c-fb794ca7fa4d.png)

### 2) Placement 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# placement 유저 생성
$ openstack user create --domain default --password-prompt placement
```
![2](https://user-images.githubusercontent.com/66814895/93973697-9b9bbb00-fdaf-11ea-9565-e681a3e2e5c6.png)
```
# service 프로젝트의 placement유저에게 admin 권한 부여
$ openstack role add --project service --user placement admin

# placement 서비스 생성
$ openstack service create --name placement --description "Placement API" placement
```
![3](https://user-images.githubusercontent.com/66814895/93973699-9c345180-fdaf-11ea-910e-8c524941476f.png)
```
# placement service API endpoint - public 생성
$ openstack endpoint create --region RegionOne placement public http://controller:8778
```
![4](https://user-images.githubusercontent.com/66814895/93973700-9c345180-fdaf-11ea-81ce-97a8988b311c.png)
```
# placement service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne placement internal http://controller:8778
```
![5](https://user-images.githubusercontent.com/66814895/93973704-9ccce800-fdaf-11ea-87f2-618b65f291f3.png)
```
# placement service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne placement admin http://controller:8778
```
![6](https://user-images.githubusercontent.com/66814895/93973705-9d657e80-fdaf-11ea-91d3-55c132f2ca55.png)
### 3) Placement 설치 및 설정
```bash
$ apt install placement-api
```
![7](https://user-images.githubusercontent.com/66814895/93973706-9dfe1500-fdaf-11ea-8d80-2e747a05cbf1.png)
```
$ vi /etc/placement/placement.conf
# 해당부분만 변경 및 추가

[placement_database]
...
connection = mysql+pymysql://placement:stack@controller/placement
```
![8](https://user-images.githubusercontent.com/66814895/93973707-9dfe1500-fdaf-11ea-9532-afcfc8cba1cd.png)
```
[api]
...
auth_strategy = keystone
```
![9](https://user-images.githubusercontent.com/66814895/93973708-9e96ab80-fdaf-11ea-822e-a143aae06aab.png)
```
[keystone_authtoken]
...
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = placement
password = stack
```
![10](https://user-images.githubusercontent.com/66814895/93973710-9f2f4200-fdaf-11ea-9123-d6d19fc887e2.png)
### 4) DB 동기화
```bash
# 무시) /usr/lib/python3/dist-packages/pymysql/cursors.py:165: Warning: (1280, "Name 'alembic_version_pkc' ignored for PRIMARY key.")
$ su -s /bin/sh -c "placement-manage db sync" placement
```
![11](https://user-images.githubusercontent.com/66814895/93973713-9fc7d880-fdaf-11ea-9dad-62cd6212288d.png)
### 5) Apache2 재시작
```bash
$ service apache2 restart
```
### 6) Verify operation - 상태 확인 
```bash
# admin 계정으로 접속
$ . admin-openrc

# 서비스 준비 상태 확인
$ placement-status upgrade check
```
![12](https://user-images.githubusercontent.com/66814895/93973715-9fc7d880-fdaf-11ea-9129-7838c339e55f.png)

```
$ pip install osc-placement
$ openstack --os-placement-api-version 1.2 resource class list --sort-column name
```
![13](https://user-images.githubusercontent.com/66814895/93973716-a0606f00-fdaf-11ea-8079-955bee73e8f2.png)
```
$ openstack --os-placement-api-version 1.6 trait list --sort-column name
```
![14](https://user-images.githubusercontent.com/66814895/93973719-a0f90580-fdaf-11ea-9b25-29b9ab861d28.png)