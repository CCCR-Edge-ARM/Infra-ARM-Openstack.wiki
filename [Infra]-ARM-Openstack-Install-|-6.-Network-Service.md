# Networking Service 
- Networking Service : 다른 OpenStack서비스들의 네트워크를 생성하고 인터페이스 디바이스에 대한 연결을 관리<br><br>
- Provider Network : 가장 기본적인 네트워크 방식, Layer2의 기술들을 사용
- Self-service Network : Provider Network서비스에 Layer3의 기술들을 추가

## Neutron 구성요소
- Neutron-server : 컨트롤러 노드에 설치. 네트워크, 서브넷, 라우터 생성 및 삭제와 SQL데이터베이스 관리 요청을 API를 통해 받아들임
- Neutron Plug-in : 다양한 소프트웨어, 하드웨어 기반의 기술을 사용해 네트워크를 구축<br>
    - Core Plug-in : L2 네트워킹 및 IP 주소관리와 같은 중요한 역할을 수행<br>
    - Service Plug-in : 방화벽, 로드밸런싱, VPN과같은 부가적인 역할을 수행<br>
- ML2(Module Layer 2) neutron plug-in : 다양한 Layer2 네트워크 기술을 동시에 사용할 수 있도록 해주는 프레임워크<br>
    - Type Driver : Openstack 네트워크의 작동 방식 (ex : VLAN, GRE, VXLAN)
    - Mechanism drivers : OpenStack 네트워크에 액세스하는 메커니즘을 정의 (ex : Open vSwitch, Linux bridge, L2 population)
- Layer3 agent : Neutron-server로부터 라우터 관리, 라우팅, 플로팅IP에 대한 메세지를 받아 관리
- DHCP agent : Neutron-server로부터 네트워크 삭제 및 생성에 대한 메세지를 받으며 dnsmasq기능을 사용해 DHCP서버로 사용됨
- Metadata agent : Neutron-server와 통신하며 IP주소, 호스트네임, 프로젝트 등 인스턴스가 요청한 정보를 제공
## 1. Controller Node 설정A
### 1) DB 설정
```bash
$ mysql

MariaDB [(none)]> CREATE DATABASE neutron;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'localhost' \
  IDENTIFIED BY 'stack';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'%' \
  IDENTIFIED BY 'stack';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> exit
```
![1](https://user-images.githubusercontent.com/66814895/94186526-c554ff00-fee1-11ea-9e23-8c66d21219da.png)
### 2) Neutron 사용자, 서비스, 엔드포인트 생성 및 권한 설정
```bash
# admin 계정으로 접속
$ . admin-openrc

# neutron 유저 생성
$ openstack user create --domain default --password-prompt neutron
```

![2](https://user-images.githubusercontent.com/66814895/94186530-c5ed9580-fee1-11ea-9493-1dbe4ea8cf03.png)
```
# service 프로젝트의 neutron유저에게 admin 권한 부여
$ openstack role add --project service --user neutron admin

# neutron 서비스 생성
$ openstack service create --name neutron --description "OpenStack Networking" network
```
![3](https://user-images.githubusercontent.com/66814895/94186532-c6862c00-fee1-11ea-977b-e04cc3f5efc4.png)

```
# Networking service API endpoint - public 생성
$ openstack endpoint create --region RegionOne network public http://controller:9696
```
![4](https://user-images.githubusercontent.com/66814895/94186534-c71ec280-fee1-11ea-9108-251065156ef6.png)
```
# Networking service API endpoint - internal 생성
$ openstack endpoint create --region RegionOne network internal http://controller:9696
```
![5](https://user-images.githubusercontent.com/66814895/94186535-c7b75900-fee1-11ea-9b4e-34f86326fdce.png)
```
# Networking service API endpoint - admin 생성
$ openstack endpoint create --region RegionOne network admin http://controller:9696
```

![6](https://user-images.githubusercontent.com/66814895/94186536-c84fef80-fee1-11ea-9aa0-79d9742bfe49.png)
### 3) Neutron 설치 및 설정
```bash
$ apt install neutron-server neutron-plugin-ml2 \
  neutron-linuxbridge-agent neutron-l3-agent neutron-dhcp-agent \
  neutron-metadata-agent
```
![7](https://user-images.githubusercontent.com/66814895/94186538-c84fef80-fee1-11ea-9d8e-e5ea8f09e1e7.png)
> 설치 도중 IPv6 라우터서비스가 시작 실패하였다고 뜸
> ![8](https://user-images.githubusercontent.com/66814895/94186542-c8e88600-fee1-11ea-9f7c-9ba9335fab29.png)
> Openstack 내의 네트워크에서는 IPv6는 사용하지 않으므로 무시하면 됨
```
# neutron 설정파일 수정
$ vi /etc/neutron/neutron.conf
# 해당부분만 변경 및 추가

[database]
...
connection = mysql+pymysql://neutron:stack@controller/neutron
```

![9](https://user-images.githubusercontent.com/66814895/94186545-c9811c80-fee1-11ea-9543-1e18c0d01a82.png)
```
[DEFAULT]
...
core_plugin = ml2
service_plugins = router
allow_overlapping_ips = true
transport_url = rabbit://openstack:stack@controller
auth_strategy = keystone
notify_nova_on_port_status_changes = true
notify_nova_on_port_data_changes = true
```

![10](https://user-images.githubusercontent.com/66814895/94186546-ca19b300-fee1-11ea-82dc-3247029a9000.png)
```
[keystone_authtoken]
...
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = stack
```
![11](https://user-images.githubusercontent.com/66814895/94186549-cab24980-fee1-11ea-8467-20ae0ea321d0.png)
```
[nova]
...
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = nova
password = stack
```
![12](https://user-images.githubusercontent.com/66814895/94186550-cab24980-fee1-11ea-8ee1-c33ab1cf7848.png)
```
[oslo_concurrency]
...
lock_path = /var/lib/neutron/tmp
```

![13](https://user-images.githubusercontent.com/66814895/94186552-cb4ae000-fee1-11ea-83b1-a2e8e14c94ee.png)
```
# Modular Layer 2 (ML2) plug-in 설정파일 수정
$ vi /etc/neutron/plugins/ml2/ml2_conf.ini
# 해당부분만 변경 및 추가

[ml2]
...
type_drivers = flat,vlan,vxlan
tenant_network_types = vxlan
mechanism_drivers = linuxbridge,l2population
extension_drivers = port_security
```

![14](https://user-images.githubusercontent.com/66814895/94186553-cbe37680-fee1-11ea-8fd0-684bea8dbe79.png)
```
[ml2_type_flat]
...
flat_networks = provider
```

![15](https://user-images.githubusercontent.com/66814895/94186556-cc7c0d00-fee1-11ea-9d7c-338a9757a393.png)
```
[ml2_type_vxlan]
...
vni_ranges = 1:1000
```

![16](https://user-images.githubusercontent.com/66814895/94186559-cc7c0d00-fee1-11ea-825c-79bd11ec39bd.png)
```
[securitygroup]
...
enable_ipset = true
```

![17](https://user-images.githubusercontent.com/66814895/94186561-cd14a380-fee1-11ea-9282-e63243c9a797.png)
```
# Linux bridge agent 설정파일 수정
$ vi /etc/neutron/plugins/ml2/linuxbridge_agent.ini
# 해당부분만 변경 및 추가

[linux_bridge]
...
physical_interface_mappings = provider:eth0
```

![제목 없음](https://user-images.githubusercontent.com/66814895/94188646-a86dfb00-fee4-11ea-9bc9-5d84890e457f.png)

```
[vxlan]
...
enable_vxlan = true
local_ip = 192.168.0.2
l2_population = true
```
![18](https://user-images.githubusercontent.com/66814895/94186563-cdad3a00-fee1-11ea-97d4-e37e20eb2b68.png)

```
[securitygroup]
...
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver
```
![제목 없음2](https://user-images.githubusercontent.com/66814895/94189075-3b0e9a00-fee5-11ea-8c7f-1a81c9aba322.png)

```
$ sysctl net.bridge.bridge-nf-call-iptables
$ sysctl net.bridge.bridge-nf-call-ip6tables
```
![19](https://user-images.githubusercontent.com/66814895/94186566-ce45d080-fee1-11ea-86d1-869a14046943.png)
```
# layer-3 agent 설정파일 수정
$ vi /etc/neutron/l3_agent.ini
# 해당부분만 변경 및 추가

[DEFAULT]
...
interface_driver = linuxbridge
```
![20](https://user-images.githubusercontent.com/66814895/94186570-ce45d080-fee1-11ea-879c-ad5362b2c3be.png)
```
# DHCP agent 설정파일 수정
$ vi /etc/neutron/dhcp_agent.ini
# 해당부분만 변경 및 추가

[DEFAULT]
...
interface_driver = linuxbridge
dhcp_driver = neutron.agent.linux.dhcp.Dnsmasq
enable_isolated_metadata = true
```
![21](https://user-images.githubusercontent.com/66814895/94186573-cede6700-fee1-11ea-857f-0670b79fcd52.png)
```
# metadata agent 설정파일 수정
$ vi /etc/neutron/metadata_agent.ini
# 해당부분만 변경 및 추가

[DEFAULT]
...
nova_metadata_host = controller
metadata_proxy_shared_secret = stack
```
![22](https://user-images.githubusercontent.com/66814895/94186576-cf76fd80-fee1-11ea-8305-955fee05c8c0.png)
```
# nova 설정파일 수정
vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가
...
[neutron]
url = http://controller:9696
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = neutron
password = stack
service_metadata_proxy = true
metadata_proxy_shared_secret = stack

```

![23](https://user-images.githubusercontent.com/66814895/94186577-d00f9400-fee1-11ea-8539-8b2c9ecbf1fc.png)
### 4) DB 구성
```bash
$ su -s /bin/sh -c "neutron-db-manage --config-file /etc/neutron/neutron.conf \
  --config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head" neutron
```
![24](https://user-images.githubusercontent.com/66814895/94186580-d00f9400-fee1-11ea-8752-b3856ba75e31.png)
### 5) Neutron 재시작
```bash
$ service nova-api restart
$ service neutron-server restart
$ service neutron-linuxbridge-agent restart
$ service neutron-dhcp-agent restart
$ service neutron-metadata-agent restart
$ service neutron-l3-agent restart
```
## 2. Compute Node 설정
### 1) Neutron 설치 및 설정
```bash
$ apt install neutron-linuxbridge-agent
```
![25](https://user-images.githubusercontent.com/66814895/94186581-d0a82a80-fee1-11ea-9a03-0c84f8071c22.png)
```
# neutron 설정파일 수정
$ vi /etc/neutron/neutron.conf
# 해당부분만 변경 및 추가

[DEFAULT]
...
transport_url = rabbit://openstack:stack@controller
auth_strategy = keystone
```
![26](https://user-images.githubusercontent.com/66814895/94186582-d140c100-fee1-11ea-8831-16c7d38a2882.png)
```
[keystone_authtoken]
...
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = stack
```

![27](https://user-images.githubusercontent.com/66814895/94186586-d1d95780-fee1-11ea-882f-6266604d71c0.png)
```
[oslo_concurrency]
...
lock_path = /var/lib/neutron/tmp
```


![28](https://user-images.githubusercontent.com/66814895/94186587-d1d95780-fee1-11ea-8ba8-3f97c274e1c3.png)
```
# Linux bridge agent 설정파일 수정
$ vi /etc/neutron/plugins/ml2/linuxbridge_agent.ini
# 해당부분만 변경 및 추가

[linux_bridge]
physical_interface_mappings = provider:eth0
```


![29](https://user-images.githubusercontent.com/66814895/94186588-d271ee00-fee1-11ea-9459-e90227da6a2a.png)
```
[vxlan]
enable_vxlan = true
local_ip = 192.168.0.3
l2_population = true
```
![30](https://user-images.githubusercontent.com/66814895/94186591-d30a8480-fee1-11ea-8402-8084b017ec10.png)
```
[securitygroup]
...
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver
```
![31](https://user-images.githubusercontent.com/66814895/94186596-d3a31b00-fee1-11ea-9957-ff0cdb083eb0.png)
```
$ sysctl net.bridge.bridge-nf-call-iptables
$ sysctl net.bridge.bridge-nf-call-ip6tables
```

![32](https://user-images.githubusercontent.com/66814895/94186597-d3a31b00-fee1-11ea-8ef2-85d2b2161f33.png)
```
# nova 설정파일 수정
vi /etc/nova/nova.conf
# 해당부분만 변경 및 추가

[neutron]
...
url = http://controller:9696
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = neutron
password = stack
```

![33](https://user-images.githubusercontent.com/66814895/94186598-d43bb180-fee1-11ea-870a-a017a1978c9e.png)
### 2) Neutron 재시작
```bash
$ service nova-compute restart
$ service neutron-linuxbridge-agent restart
```
## 3. Verify operation - 네트워크 확인
```bash
# 뉴트론 서비스 확인
neutron ext-list
```

![34](https://user-images.githubusercontent.com/66814895/94186600-d4d44800-fee1-11ea-9995-f2d633411b68.png)
```
# 뉴트론 에이전트 확인
neutron agent-list
```
![35](https://user-images.githubusercontent.com/66814895/94186604-d56cde80-fee1-11ea-9a86-944f3c78502b.png)