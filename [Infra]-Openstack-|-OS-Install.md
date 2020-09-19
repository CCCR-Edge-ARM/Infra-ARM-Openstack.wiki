# 0. OS Install
## V-raptor
### OS Version
- [Ubuntu Server 18.04.5 arm64](http://ftp.kaist.ac.kr/ubuntu-cdimage/ubuntu-server/bionic/daily/20200810/bionic-server-arm64.iso)
- 다운받은 OS 이미지로 부팅USB 제작

![11](https://user-images.githubusercontent.com/66814895/93426444-056f1d00-f8f7-11ea-94c1-a5adb03115f6.png)

- V-raptor에 PCIe 확장카드 연결 후 부팅USB 삽입

### Serial 통신을 통하여 OS 설치 ( 사용한 시리얼통신 프로그램 : Terra Term )
- V-raptor에 OS를 새로 설치하기 위해서는 시리얼 통신을 할 필요가 있음
> V-raptor의 전원을 킨 후 esc를 눌러 바이오스로 진입한 다음 Boot Manager 선택
![1](https://user-images.githubusercontent.com/66814895/93427865-7dd6dd80-f8f9-11ea-9fa5-4f712f18de4e.png)<br><br><br>
준비한 부팅USB를 선택하여 부팅<br>
![2](https://user-images.githubusercontent.com/66814895/93427531-ebced500-f8f8-11ea-8f89-41611be4a4d2.png)<br><br><br>
Install Ubuntu Server를 선택하여 OS설치 시작<br>
![3](https://user-images.githubusercontent.com/66814895/93427626-1751bf80-f8f9-11ea-8984-ca620c15be98.png)<br><br><br>
언어 선택<br>
![4](https://user-images.githubusercontent.com/66814895/93427796-639cff80-f8f9-11ea-86a4-0f598ed3e78d.png)<br><br><br>
국가 선택<br>
![5](https://user-images.githubusercontent.com/66814895/93427841-76173900-f8f9-11ea-8544-dfb20c67971e.png)<br><br><br>
사용 언어 선택<br>
![6](https://user-images.githubusercontent.com/66814895/93427847-77486600-f8f9-11ea-8326-ab180e768ceb.png)<br><br><br>
네트워크 설정 - Netplan을 수정하여 네트워크를 설정하려고 하기 때문에 지금 설정하지 않음<br>
![7](https://user-images.githubusercontent.com/66814895/93427849-78799300-f8f9-11ea-9138-bee754f3fccb.png)<br><br><br>
Hostname, user 등 설정<br>
![8](https://user-images.githubusercontent.com/66814895/93427854-7adbed00-f8f9-11ea-94ea-8e11bead8d5b.png)<br><br><br>
디스크 파티셔닝 - 디폴트 설정을 사용하여 디스크 파티셔닝<br>
![9](https://user-images.githubusercontent.com/66814895/93427858-7b748380-f8f9-11ea-92b2-4d65a2a9901a.png)<br><br><br>
보안 업데이트 설정 - 네트워크가 설정되어있으면 자동설치 진행
![10](https://user-images.githubusercontent.com/66814895/93427861-7ca5b080-f8f9-11ea-9cfc-e971b44bce1e.png)<br><br><br>
설치 완료<br>
진행되는 패키지 설치에서 아무것도 설치 X (자동으로 Openssh 설치하면 나중에 패키지 설치할 시 오류 발생)<br>
![11](https://user-images.githubusercontent.com/66814895/93427865-7dd6dd80-f8f9-11ea-9fa5-4f712f18de4e.png)<br><br><br>

- 원격접속을 위해 openssh-server 설치
```bash
$ apt update
$ apt upgrade
$ apt install openssh-server
```



