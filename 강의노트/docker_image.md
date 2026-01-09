도커: 이식성이 좋아서 씁니다
특정 프로그램을 다른 곳으로 쉽게 옮겨 설치/실행할 수 있음

## 이미지 
다운로드
docker pull 이미지명
조회
docker image ls
전체조회
docker images 
삭제
docker image rm 이미지명
전체삭제
dorker image rm $(docker images -q)

-f 추가하면 중지된 컨테이너의 이미지도 삭제


