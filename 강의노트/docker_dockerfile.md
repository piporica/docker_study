 # 도커파일

dockerfile
도커이미지를 만드는 파일...레시피
docker build -t 이미지이름:태그 도커파일위치


## FROM : 베이스 이미지 생성
FROM 이미지명:태그명
(태그 없을 경우 latest)

*컨테이너는 실행이 끝나면 알아서 종료됨*
방지하기 위해서는 -> ENTRYPOINT ["/bin/bash", "-c", "sleep 500"]

## COPY 파일복사 (PC에서)
COPY 호스트파일경로 컨테이너경로
- 도커파일의 경로에 기반함
- 와일드카드 사용가능
* 컨테이너 경로에 디렉토리를 쓰고싶으면 끝에도 슬래시 달아야함
COPY *.txt /text-files/

근데 이 경우 복사하기 싫은 파일이 있으면
.dockerignore 파일 만들어서 뺄 것
문법 .gitignore과 같음

COPY ./ /

## ENTRYPOINT 컨테이너 생성 후 최초 실행에 수행할 명령어
ENTRYPOINT \[명령문...\]
ENTRYPOINT ["node", "dist/main.js"]

## RUN: 이미지를 생성하는 과정에서 사용할 명령문
ENTRYPOINT와 다름!
RUN 명령문
ex)
RUN npm install
RUN apt update && apt install -y git

## WORKDIR: 작업 디렉토리 지정 
이후 실행하는 모든 명령문의 기본 디렉토리를 지정함
(exec -it로 접속했을 때도 이리로 들어감)
정리용
WORKDIR [작업 디렉토리로 사용할 절대 경로]
WORKDIR /usr/src/app

(이 때 모든 파일 옮기려면 COPY ./ ./로 할 것)


## EXPOSE : 컨테이너에서 노출시킬 포트 '문서화'
딱히 작동에 영향을 끼치진 않음
그냥 -p만 선언하면 무작위 포트에 연결해주기는 함
EXPOSE 포트번호


