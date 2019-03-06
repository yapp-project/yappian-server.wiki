# yappian-server wiki

## STACK
- BACKEND : Spring Boot 2.x  
- DATABASE : MySQL 
- FRONTEND : REACT.JS   
- AWS : EC2, S3  
- CD/CI : TRAVIS CI, CODE-DEPLOY  
- SOURCE VERSION CONTROL : GIT  
- REPOSITORY : GITHUB  
- ISSUE TRACKER : ZEN HUB
- COMMUNICATION : SLACK

## PROCESS 
- 기능별 Branch(`feature/*`)에서 작업을 진행한다.
- 해당 Branch에서 작업이 완료되면 `develop` Branch로 병합한다.
- `develop` Branch 검토후 `master` Branch로 병합한다.
- `master` Branch에서 구현된 기능은 항상 동작하여야한다. 

## DEPLOY
- 추후 입력 

## HOW TO RUN
- 프로젝트 최상위 폴더에서 진행한다.
```bash
#!/usr/bin/env bash
git checkout master
git pull origin master
./gradlew test # test 진행
./gradlew build clean # 프로젝트 실행 
```

## MEMBER
- 고다경, 김지혜