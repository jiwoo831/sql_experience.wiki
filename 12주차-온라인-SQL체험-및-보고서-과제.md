# 실습 환경 
* 실습 사이트 : https://sqltest.net/
<img width="446" height="143" alt="스크린샷 2025-12-06 144520" src="https://github.com/user-attachments/assets/c671e18c-ee66-48cc-95f3-3f3773c6a495" />
MySQL 5.6 선택

# 테이블 구조 이해

## A-1 구조 확인
* 실행 명령어 : DESCRIBE mysql_test_a;
* 실행 결과: mysql_test_a 테이블의 필드명(Field), 데이터 타입(Type), 키 설정(Key) 등을 확인하였다.
<img width="2180" height="1320" alt="스크린샷 2025-12-06 144610" src="https://github.com/user-attachments/assets/3f14408c-c34f-45e1-ba96-dad7e2bb7d38" />

##  A-2 전체 조회
* 실행 명령어: SELECT * FROM mysql_test_a;
* 실행 결과: 테이블에 저장된 초기 튜플(레코드) 상태를 전체 조회하였다.
<img width="2310" height="1149" alt="스크린샷 2025-12-06 144647" src="https://github.com/user-attachments/assets/098f8a06-2712-4f5d-b0aa-a747d4271fe0" />

# 데이터 조작 언어 (DML) 실습
##  B-1 데이터 입력(INSERT)
* 실행 명령어: INSERT INTO mysql_test_a (id, firstname, lastname, email) 
VALUES (6, 'Jiwoo', 'Yang', 'jiwoo@email.com');
SELECT * FROM mysql_test_a;
* 실행 결과: 새로운 레코드를 삽입한 후, SELECT 문을 통해 id 6번 데이터가 정상적으로 추가되었음을 확인하였다.
<img width="2239" height="1161" alt="스크린샷 2025-12-06 144851" src="https://github.com/user-attachments/assets/85510db8-500f-481e-9243-c9ee0af25d87" />

##  B-2 데이터 수정(UPDATE)
* 실행 명령어: UPDATE mysql_test_a 
SET email = 'new_email@test.com' 
WHERE id = 1;
SELECT * FROM mysql_test_a;
* 실행 결과: 조건절(WHERE)을 사용하여 id가 1인 레코드의 이메일 속성값을 수정하고 결과를 확인하였다.
<img width="2187" height="1207" alt="스크린샷 2025-12-06 145328" src="https://github.com/user-attachments/assets/ea8fae2b-e685-4235-9ca6-07d318d00eb1" />

##  B-3 데이터 조회(SELECT 조건)
* 실행 명령어: SELECT firstname, email 
FROM mysql_test_a 
WHERE id >= 3;
* 실행 결과: WHERE id >= 3 조건을 만족하는 튜플만 필터링하였으며, 전체 속성이 아닌 firstname과 email 속성만 투영(Projection)하여 조회하였다.
<img width="2478" height="1123" alt="스크린샷 2025-12-06 145414" src="https://github.com/user-attachments/assets/4f021f9c-37ef-46b1-bbc8-167d1f4177f2" />

##  B-4 데이터 삭제(DELETE)
* 실행 명령어: DELETE FROM mysql_test_a 
WHERE id = 6;
SELECT * FROM mysql_test_a;
* 실행 결과: 앞서 B-1 단계에서 삽입했던 id 6번 레코드를 삭제하고, 최종적으로 데이터가 사라진 것을 확인하였다.
<img width="2303" height="1161" alt="스크린샷 2025-12-06 145543" src="https://github.com/user-attachments/assets/3ece0ce9-f11b-4687-aac4-9f40f4b12ae7" />