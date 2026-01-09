# docker compose
여러 개의 도커 컨테이너를 하나의 서비스로 정의 및 구성, 하나의 묶음으로 관리할 수 있게 하는 툴

: 여러 개의 컨테이너를 관리하기에 용이
: 명령어 간소화 가능

docker compose up
: compose.yml 파일 기반으로 실행 
-d 하면 백그라운드
--build 하면 실행 전 이미지 재빌드

docker compose down
: 중지시키고 삭제 (stop + rm)

docker compose ps
: compose 파일에 정의된 컨테이너 보여줌 
-a 하면 중지중인것도 포함

docker compose logs
: compose 파일에 정의된 컨테이너 로그

docker compose pull
: 이미지 다운/업데이트



## compose.yml 문법
yml 파일은 들여쓰기로 구분하므로 주의해서 작성

services:
    서비스명:
        container_name: 컨테이너명(선택)
        image: (사용할 이미지)
        build: 도커파일위치 (빌드할거면)
        ports: 
        - 호스트포트:컨테이너포트
        volumes:
        - 호스트위치:컨테이너위치
        environment:
        MYSQL_ROOT_PASSWORD: pwd123

✅ Docker CLI → compose.yml로 변환
https://www.composerize.com/

✅ compose.yml → Docker CLI로 변환
https://www.decomposerize.com/

