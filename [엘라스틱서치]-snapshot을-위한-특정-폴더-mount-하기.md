<!-- Heading -->
# Elasticsearch
#### snapshot
---
<!-- Content -->
엘라스틱서치가 노드 3개가 구동중이라면 snapshot을 위해 하나의 폴더를 다같이 바라보는 nfs 설정을 해줘야 한다.(쉐어드 스토리지)<br>
그러기 위해, linux시스템의 하나의 특정 IP와 폴더에 mount가 필요한데, 이 과정을 서술한다.<br>

```
1. 3개 중 하나의 서버에 snapshot 폴더 생성
/home/elastic/elasticsearch/snapshot

2. nfs 서비스가 설치 되어 있는지 확인
rpm -qa | grep nfs-util

3. 설치되어 있지 않다면 yum으로 설치
yum -y install nfs-utils

4. 서버가 될 서버의 exports에 client IP 기입
sudo vi /etc/exports

5. 여기서 sudo 권한 없으면 /etc/sudoers에 넣어주고 작업하는게 편함
chmod 777 ./sudoers
chmod 440 ./sudoers

6. nfs 서비스 재시작
service nfs restart

7. 확인
sudo exportfs -v

8. nfs chkconfig
chkconfig --level 2345 rpcbind on

9. 확인
chkconfig --list

10. 방화벽 오픈
firewall-cmd --permanent --add-service=rpc-bind
firewall-cmd --permanent --add-service=mountd
firewall-cmd --permanent --add-port=2049/tcp
firewall-cmd --permanent --add-port=2049/udp
firewall-cmd --reload
``` 
 
###### 클라이언트
```
1. 접속 확인
showmount -e 192.168.9.22
2. 경로 생성
mkdir /home/elastic/elasticsearch/snapshot
3. 마운트
sudo mount -t nfs 192.168.9.22:/home/elastic/elasticsearch/snapshot /home/elastic/elasticsearch/snapshot
4. 확인
df -h
```

[참고](https://jang8584.tistory.com/201)<br>
[참고](https://unix.stackexchange.com/questions/373880/rpc-port-mapper-failure-unable-to-receive-errno-113-no-route-to-host)<br>
[참고](https://m.blog.naver.com/PostView.nhn?blogId=hanajava&logNo=220422771247&proxyReferer=https%3A%2F%2Fwww.google.com%2F)<br>

___
clnt_create: RPC: Program not registered

오류발생시, 서버에서 nfs가 실행되고 있는지 확인<br><br>
[참고](https://epdl-studio.tistory.com/43)<br><br>
```
재시작시에도 적용할 수 있게 처리
vi /etc/fstab
[NFS서버IP주소]:/[공유디렉토리]    /[마운트디렉토리] nfs defaults    0 0  
192.168.9.20  :/nfs              /nfs             nfs defaults    0 0
```
