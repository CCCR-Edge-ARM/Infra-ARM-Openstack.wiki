# Identity Service 
- Identity service : 인증, 권한을 관리하고 서비스 카탈로그를 제공하는 통일된 하나의 포인트를 제공 <br>
  Openstack의 서비스 및 리소스를 사용하려면 Identity Service(Keystone)을 통해 인증을 받아야 사용 가능
### root 계정으로 진행
### 모든 비밀번호는 stack
### 1) DB 생성
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE keystone;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' IDENTIFIED BY 'stack';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' IDENTIFIED BY 'stack';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
![1](https://user-images.githubusercontent.com/66814895/93970931-09dd7f00-fdaa-11ea-8874-220920595132.png)
### 2) Keystone 설치 및 설정
```bash
$ apt install keystone

$ vi /etc/keystone/keystone.conf
# 해당부분 변경 및 추가
...
[database]

connection = mysql+pymysql://keystone:stack@controller/keystone
```
![2](https://user-images.githubusercontent.com/66814895/93970933-0b0eac00-fdaa-11ea-8285-5f4663e08c94.png)
```
[token]
...
provider = fernet
```
![3](https://user-images.githubusercontent.com/66814895/93970935-0b0eac00-fdaa-11ea-8713-e71b7ba9a01e.png)
### 3) DB 동기화
```bash
$ su -s /bin/sh -c "keystone-manage db_sync" keystone
```
### 4) Fernet 키 저장소 초기화
```bash
$ keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
$ keystone-manage credential_setup --keystone-user keystone --keystone-group keystone
```
### 5) Keystone 부트스트래핑
```bash
$ keystone-manage bootstrap --bootstrap-password stack\
  --bootstrap-admin-url http://controller:5000/v3/ \
  --bootstrap-internal-url http://controller:5000/v3/ \
  --bootstrap-public-url http://controller:5000/v3/ \
  --bootstrap-region-id RegionOne
```
### 6) Apache HTTP 서버 구성
```bash
$ vi /etc/apache2/apache2.conf
# 해당부분 변경 및 추가
...
ServerName controller
```
![4](https://user-images.githubusercontent.com/66814895/93970937-0ba74280-fdaa-11ea-80e8-d7672b92c7c0.png)
```
$ service apache2 restart
```
![5](https://user-images.githubusercontent.com/66814895/93970939-0c3fd900-fdaa-11ea-89b4-3e15dd9a14ca.png)
### 7) Admin 계정 구성
```bash
$ export OS_USERNAME=admin
$ export OS_PASSWORD=stack
$ export OS_PROJECT_NAME=admin
$ export OS_USER_DOMAIN_NAME=Default
$ export OS_PROJECT_DOMAIN_NAME=Default
$ export OS_AUTH_URL=http://controller:5000/v3
$ export OS_IDENTITY_API_VERSION=3
```
![6](https://user-images.githubusercontent.com/66814895/93970940-0cd86f80-fdaa-11ea-8697-1a6b5430af20.png)
### 8) 도메인, 프로젝트, 사용자, 역할 생성
```bash
# example domain 생성
$ openstack domain create --description "An Example Domain" example
```
![7](https://user-images.githubusercontent.com/66814895/93970941-0d710600-fdaa-11ea-8f99-a0e2e60aec07.png)
```
# service project 생성
$ openstack project create --domain default \
  --description "Service Project" service
```
![8](https://user-images.githubusercontent.com/66814895/93970942-0d710600-fdaa-11ea-804d-6f8e96af88b9.png)
```
# myproject 생성
openstack project create --domain default \
  --description "Demo Project" myproject
```
![9](https://user-images.githubusercontent.com/66814895/93970943-0e099c80-fdaa-11ea-8328-d76db8315b11.png)
```
# myuser 생성
$ openstack user create --domain default \
  --password-prompt myuser
```
![10](https://user-images.githubusercontent.com/66814895/93970945-0ea23300-fdaa-11ea-9448-cf5935f1ad66.png)
```
# myrole 생성
$ openstack role create myrole


# myuser에 myrole 추가
$ openstack role add --project myproject --user myuser myrole
```
### 8) Verify operation - 사용자 인증 확인
- 임시 OS_URL 및 OS_PASSWORD 환경변수를 unset
```bash
$ unset OS_AUTH_URL OS_PASSWORD
```
- admin 사용자로 인증 토큰을 요청
```bash
$ openstack --os-auth-url http://controller:5000/v3 \
  --os-project-domain-name default --os-user-domain-name default \
  --os-project-name admin --os-username admin token issue
```
![11](https://user-images.githubusercontent.com/66814895/93970947-0f3ac980-fdaa-11ea-8adf-25a4a3238a4b.png)
- myuser 사용자로 인증 토큰을 요청
```bash
$ openstack --os-auth-url http://controller:5000/v3 \
  --os-project-domain-name Default --os-user-domain-name Default \
  --os-project-name myproject --os-username myuser token issue
```
![12](https://user-images.githubusercontent.com/66814895/93970949-0f3ac980-fdaa-11ea-93ea-f95941058ec9.png)
## Openstack 클라이언트 환경 스크립트
- 생성된 openstack 계정으로 접속하기 위한 클라이언트 환경 스크립트 생성
<br><br>
- Admin 계정
```bash
$ vi admin-openrc

export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=admin
export OS_USERNAME=admin
export OS_PASSWORD=stack
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2
```
![13](https://user-images.githubusercontent.com/66814895/93970951-0fd36000-fdaa-11ea-8134-b9cd642b9b7d.png)
```
# . admin-openrc 을 통하여 admin 계정 접속 가능
$ . admin-openrc
```


- myuser 계정
```bash
$ vi myuser-openrc

export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=myproject
export OS_USERNAME=myuser
export OS_PASSWORD=stack
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2
```
![14](https://user-images.githubusercontent.com/66814895/93970954-106bf680-fdaa-11ea-90ec-85945eee5fd8.png)
```
# . myuser-openrc 을 통하여 myuser 계정 접속 가능
$ . myuser-openrc
```
- openstack 토큰 확인
```
$ openstack token issue
```
![15](https://user-images.githubusercontent.com/66814895/93970957-11048d00-fdaa-11ea-9cb4-854819e16e49.png)