# DataBase 
## ERD v1.4
![Database_v1.4](https://github.com/yapp-project/yappian-server/blob/master/image/erd_db_v1.4.png)
- 변경사항 
    - 19.4.22 기획 변경 후 불필요한 테이블 삭제 및 구조 변경

## ERD v1.3
![Database_v1.3](https://github.com/yapp-project/yappian-server/blob/master/image/erd_db_v1.3.png)
- 변경사항 
    - 19.3.31 Join Table Mapping 변경 v1.3
        - User - Project `favorites table` 1:N
        - User - Project `joined table` N:N
        - User - Task `work table` N:N