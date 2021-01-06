<!-- Heading -->
# System
#### java path
---
<!-- Content -->
##### OpenJDK 설치
1. 설치 가능한 JDK 버전 확인<br>
`yum list java*jdk-dvel`<br>
위와 같이 입력하면 아래 그림에서와 같이 설치 가능한 JDK버전을 확인할 수 있다.<br>
'java-1.8.0-openjdk-dvel.x86_64'를 설치하겠다.<br>
![java-1.8.0-openjdk-dvel.x86_64](https://github.com/forewalk/elastic/blob/main/java_1.png)<br>
다음 명령어를 입력하여 openJDK를 설치한다.<br>
2. OpenJDK 설치 및 JAVA 버전 확인<br>
```
sudo yum install -y java-1.8.0-openjdk-devel.x86_64
java -version
```
설치를 마친 후 JAVA버전까지 확인하면 설치는 완료된다.<br>
![java_version](https://github.com/forewalk/elastic/blob/main/java_2.png)

3. JAVA_HOME 환경변수 설정<br>
```
다음 명령어를 차례대로 입력하여 JAVA_HOME 환경변수를 설정한다.
- javac 라는 명령어의 위치 확인<br>
which javac
- javac의 심볼릭 링크를 통해 원본 파일의 위치 추출<br>
readlink -f /usr/bin/javac
- profile 파일을 vi에디터로 열어 아래 export 구문을 추가한 후 저장<br>
vi /etc/profile
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.161-0.b14.el7_4.x86_64
- 저장한 파일을 아래 명령어를 이용해 수정된 내용을 적용<br>
source /etc/profile
- JAVA_HOME 이 제대로 적용되었는지 확인<br>
echo #JAVA_HOME
```
<br>

4. 결과 화면<br>
아래와 같이 JAVA_HOME 이 제대로 적용되었는지 확인한다.<br>

![confirm](https://github.com/forewalk/elastic/blob/main/java_3.png)
