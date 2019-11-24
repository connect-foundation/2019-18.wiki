## 배포시리즈(2) - Nginx

nginx 설정은 **root** 에서 한다.

```shell
su
```

nginx 설치는 간단한 apt-get install 과 컴파일 방법이 있는데 간단하게 apt-get install nginx 로 설치 했다.

```shell
sudo apt-get update
sudo apt-get install nginx
```

**nginx 설정 파일** 위치는

```shell
cd /etc/nginx 
```

nginx 의 **메인 설정 파일**은

```shell
# /etc/nginx
vim nginx.conf
```

위 파일은 왠만하면 건드는 일이 없다고 한다. 수정하지 말자 애초에 readonly이다.

nginx.conf 에서 조금 중요한건

```shell
##
# Virtual Host Configs
##

include /etc/nginx/conf.d/*.conf;
include /etc/nginx/sites-enabled/*;
```

메인 설정파일은 /etc/nginx/con.d/에 위치하고 .conf 로 끝나는 모든 파일을 참조하고 있다는 점이다. 

해당 위치로 가서 내가 필요한 nginx 파일을 만들어 주면 메인 설정파일이 잘 세팅해준다.

```shell
cd /etc/nginx/conf.d
touch default.conf
vim default.conf
```

```shell
server {
	# 80을 듣고 있다.
  listen 80;
  # 해당 서버의 주소이다. (NCloud 공인IP 주소)
  server_name 101.101.163.55;
  # error 로그를 기록하라고 설정한다.
  error_log /var/log/101.101.163.55.error debug;

	# 해당 서버의 location 단위이다. 즉, 101.101.163.55라는 서버 주소를 가지고 URL이 /로 시작하는 모든 요청은 아래 location 블록이 처리한다.
  location / {
  		# react 를 build 하면 build 라는 폴더가 생긴다. 그 곳을 root로 매핑시켜준다.
      root /root/project/2019-18/client/build;
      # 시작점은 root 에 있는 index.html이다.
      index index.html;
      # ? 잘 모르겠다. 
      try_files $uri $uri/ /index.html;
  }
  
  # 해당 서버의 location 단위이다. 즉, 101.101.163.55라는 서버 주소를 가지고 URL 이 /api로 시작하는 모든 요청은 아래 location 블록이 처리한다. 순서를 유의할 필요가 없나 의문이든다. 
  location /api {
  	# reverse proxy를 사용하기 위해 proxy_pass 를 사용했다. react 처리 중에 서버의 도움이 필요하다면 101.101.163.55/api/* 형태를 띄는 request를 날리면 된다. 
    proxy_pass http://localhost:3050$request_uri;
  }
  
}
```

그리고 나서 

```shell
service nginx start
```

해주면 된다. 만약 

```shell
service nginx status
```

명령어를 쳤을때 nginx 가 이미 구동되고 있다면

```shell
service nginx reload
```

명령어를 사용하면 수정사항이 반영된다.

서버를 끄고 싶다면

```shell
service nginx stop
```

을 하면 된다.



## 특정 port로 돌고있는 process 죽이기

node서버를 자꾸 npm start 로 구동하고 나서 수정사항이 생길때 ctrl+c를 하고 다시 npm start 를 하면

자꾸 3050port가 이미 사용중이라고 오류를 보낸다. 아래 명령어를 이용해 죽이면 된다.

```shell
lsof -i:3050
kill $(lsof -t -i:3050)
```

