## compose 활용
- 여러 개 띄울 시 전후관계가 중요할 때 

ex) 서버가 DB가 healty할때 만들어져야 한다면

services:
  my-server:
    build: .
    ports:
     - 8080:8080
    depends_on:
     my-db:
      condition: service_health
  my-db:
    image: mysql
    enviroment:
      MYSQL_ROOT_PASSWORD: pwd123
      MYSQL_DATABASE: mydb
    volumes:
      - ./mysql_data:/val/lib/mysql
    ports:
      - 3306:3306
    healthcheck:
      test: ["CMD", "mysqladmin", "ping"]
      interval: 5s
      timeout: 30s
      retries: 10


## 그런데 연결이 안 된다면
-> 각 컨테이너간 네트워크가 독립적이기 때문

컨테이너간 네트워킹을 할 때는 compose.yml에 정의한 service 이름으로 통신 가능 
