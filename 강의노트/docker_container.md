## 컨테이너 생성 실행 종료

생성 
docker create 이미지명:태그명
조회
docker ps (-a)
실행 
docker start 컨테이너명
중지
docker stop 컨테이너명
강제종료
docker kill 컨테이너명
삭제 
docker rm 컨테이너명
전체삭제
docker rm $(docker ps -qa)
생성 + 실행
-> docker run 이미지명
백그라운드 옵션 -d
포트연결 옵션 -p 내포트:컨테이너포트

## 컨테이너 관리 
로그조회
docker logs
n줄만 조회
docker logs --tail 줄수
실시간으로 조회
-f

내부접속
docker exec -it 컨테이너명 접속수단(bash)