# nginx

참고: 생활코딩

https://www.opentutorials.org/module/384/4511



## 설치를 위한 다운로드


```shell
mkdir practice
cd practice
```

### nginx 안정버전(stable version) 다운받기

http://nginx.org/en/download.html

```shell
wget http://nginx.org/download/nginx-1.16.1.tar.gz
tar -xvf nginx-1.16.1.tar.gz
```

### 의존성: PCRE 다운받기

```shell
wget https://ftp.pcre.org/pub/pcre/pcre-8.43.tar.bz2
tar -xvf pcre-8.43.tar.bz2
```

### 의존성: oepnssl 다운받기

https://www.openssl.org/source/

```shell
wget https://github.com/openssl/openssl/archive/OpenSSL_1_1_1d.tar.gz
tar -xvf OpenSSL_1_1_1d.tar.gz
```

### 의존성: zlib 다운받기

http://zlib.net/

```shell
wget http://zlib.net/zlib-1.2.11.tar.gz
tar -xvf zlib-1.2.11.tar.gz
```

### 외부 모듈: echo module 다운받기

https://www.nginx.com/resources/wiki/modules/index.html

```shell
wget https://github.com/openresty/echo-nginx-module/archive/v0.61.tar.gz
tar -xvf v0.61.tar.gz
```



## 설치


```shell
sudo apt-get update
sudo apt-get install gcc g++
cd nginx-1.16.1

# ../해당 패키지 버전 주의
sudo ./configure --with-zlib=../zlib-1.2.11 --with-pcre=../pcre-8.43 --with-openssl=../openssl-OpenSSL_1_1_1d --with-http_ssl_module --with-debug --add-module=../echo-nginx-module-0.61 --prefix=/usr/local/nginx --user=www-data --group=www-data

sudo apt-get install make
sudo make
sudo make install
```

 /usr/loca/nginx를 사용했기 때문이 이 디렉토리에 NGINX의 파일들이 모두 모여있다. 

- conf : 설정파일
- html : 기본 document_root
- logs : 로그 파일
- sbin : nginx 실행파일



## NGINX 실행


NGINX를 실행보자. 성공했다면 아무런 메시지도 출력되지 않을 것이다. 

```shell
sudo /usr/local/nginx/sbin/nginx
```

NGINX가 설치된 머신의 호스트(IP)로 접근해보자. 

![image](https://user-images.githubusercontent.com/31717060/69427481-e2291f00-0d72-11ea-92cc-92f450dc9e2c.png)



## init 설정

------

NGINX와 같은 소프트웨어들을 서비스 혹은 백그라운드 에플리케이션이라고 부른다. 이러한 부류의 프로그램들은 표준화된 인터페이스를 가지고 있는데 아래와 같다. 

- service nginx start : 시작 
- service nginx stop : 정지
- service nginx restart : 재시작
- service nginx reload : 설정파일을 재로드
- service nginx status : 현재 상태 

NGINX를 실행하고, 또 부팅시에 자동으로 동작하도록 하려면 /etc/init.d 에 init 스크립트를 위치시켜야 하는데 이 스크립트는 nginx의 소스에 포함되어 있지 않다.

```shell
sudo wget https://raw.github.com/JasonGiedymin/nginx-init-ubuntu/master/nginx -O /etc/init.d/nginx
sudo chmod +x /etc/init.d/nginx
sudo update-rc.d -f nginx defaults
# perl: warning: Setting locale failed.
export LC_CTYPE=en_US.UTF-8
export LC_ALL=en_US.UTF-8
sudo update-rc.d -f nginx defaults
service nginx start
# root 비밀번호를 요구한다. aws EC2의 경우는 아래와 같이 root 로 이동해서 명령어를 치면 된다.
sudo su
service nginx start
service nginx status
service nginx stop
```



