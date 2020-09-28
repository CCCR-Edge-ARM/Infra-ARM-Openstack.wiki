# Horizon Service
- Identity service : 유저가 대시보드를 통하여 오픈스택의 리소스를 제어 가능하게 해줌
### 1) Horizon 설치 및 설정
```bash
$ apt install openstack-dashboard
```
![1](https://user-images.githubusercontent.com/66814895/94412901-557e9700-01b5-11eb-8f43-e39c2446ddf4.png)
```
$ vi /etc/openstack-dashboard/local_settings.py
# 해당부분만 변경 및 추가
...
OPENSTACK_HOST = "192.168.0.2"
OPENSTACK_KEYSTONE_URL = "http://%s:5000/v3" % OPENSTACK_HOST
OPENSTACK_KEYSTONE_DEFAULT_ROLE = "user"
```
![2](https://user-images.githubusercontent.com/66814895/94412908-56172d80-01b5-11eb-9523-9667b2d5a1ec.png)
```
ALLOWED_HOSTS = '*'
```

![9](https://user-images.githubusercontent.com/66814895/94413922-b195eb00-01b6-11eb-8df5-430b736b1fd7.png)
```

SESSION_ENGINE = 'django.contrib.sessions.backends.cache'
```
![10](https://user-images.githubusercontent.com/66814895/94413930-b22e8180-01b6-11eb-83cb-610a1ad478fa.png)
```

CACHES = {
    'default': {
         'BACKEND': 'django.core.cache.backends.memcached.MemcachedCache',
         'LOCATION': '192.168.0.2:11211',
    }
}
```
![7](https://user-images.githubusercontent.com/66814895/94412922-58798780-01b5-11eb-9aaa-d9d1f51c52a0.png)
```

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True
```
![3](https://user-images.githubusercontent.com/66814895/94412912-56afc400-01b5-11eb-8af1-d4c2e77b1dee.png)
```

OPENSTACK_API_VERSIONS = {
    "identity": 3,
    "image": 2,
    "volume": 3,
}
```
![6](https://user-images.githubusercontent.com/66814895/94412919-57e0f100-01b5-11eb-8a53-45f6e0f76b46.png)
```
OPENSTACK_KEYSTONE_DEFAULT_DOMAIN = "default"
```

![11](https://user-images.githubusercontent.com/66814895/94413932-b2c71800-01b6-11eb-9e22-502a28c2e6e9.png)

```

TIME_ZONE = "Asia/Seoul"
```
![5](https://user-images.githubusercontent.com/66814895/94412917-57e0f100-01b5-11eb-958d-99c6cbeccccc.png)
```

vi /etc/apache2/conf-available/openstack-dashboard.conf
# 해당부분만 변경 및 추가
...
WSGIApplicationGroup %{GLOBAL}
```
![8](https://user-images.githubusercontent.com/66814895/94412923-59121e00-01b5-11eb-9f85-59c8d4def76d.png)
```

$ service apache2 reload
```
