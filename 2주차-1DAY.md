
### SQL JOIN을 학습한다.
* TABLE 생성 
DROP TABLE topic;

>  CREATE TABLE author (
   aid NUMBER(11) NOT NULL,
  name varchar(10) DEFAULT NULL,
  city varchar(10) DEFAULT NULL,
  profile_id VARCHAR2(11) DEFAULT NULL,
  PRIMARY KEY (aid)
);
> INSERT INTO  author  VALUES (1,'egoing','seoul',1),(2,'leezche','jeju',2),(3,'blackdew','namhae',3);

> DROP TABLE PROFILE;

> CREATE TABLE  profile  (
  pid  NUMBER(11) NOT NULL,
  title  varchar(10) DEFAULT NULL,
  description varchar2(30),
  PRIMARY KEY ( pid )
);
>INSERT INTO  profile  VALUES (1,'developer','developer is ...');,(2,'designer','designer is ..'),(3,'DBA','DBA is ...');



> DROP TABLE  topic;

> CREATE TABLE topic (
   tid NUMBER(11) NOT NULL,
   title varchar(45) DEFAULT NULL,
   author_id varchar(45) DEFAULT NULL,
   description varchar2(30),
   PRIMARY KEY (tid)
);
> INSERT INTO `topic` VALUES (1,'HTML','HTML is ...','1'),(2,'CSS','CSS is ...','2'),(3,'JavaScript','JavaScript is ..','1'),(4,'Database','Database is ...',NULL);

create table author 



### 2. 그룹웨어 SQL을 작성해본다.
* a) 2019년6월 부서별 급여 대상자를 출력하세요. * 부서명/사용자이름 출력한다.
* 퇴사한 직원은 퇴사월까지 나와야 한다.
* 2019년6월 입사자도 급여 대상자이다.
* 부서의 정렬순서와 입사일자 순으로 정렬한다.

* b) 전월 급여까지 출력한다.

조건
1. 퇴사일자 IS NOT NULL, 퇴사일자 >= '201906'
2. 퇴사일자 IS NULL -> 재직중
3. 입사일자 <= '201906'      

                 
>  SELECT A2.DEPT_NAME, A1.USER_NAME, A3.SALARY
    FROM E00_USER A1
         INNER JOIN E00_DEPT A2 on (A1.DEPT_CODE = A2.DEPT_CODE)
         LEFT OUTER JOIN USER_SALARY A3 on (A1.USER_CODE = A3.USER_CODE AND A3.YYYYMM = 
 TO_CHAR(ADD_MONTHS(TO_DATE('201906', 'YYYYMM'), -1), 'YYYYMM'))
   WHERE SUBSTR(A1.JOIN_DATE, 1, 6) <= '201906'
     AND CASE
    WHEN NVL(SUBSTR(A1.RETIRE_DATE, 1, 6), '999912') >= '201906' THEN 'Y'
    WHEN A1.RETIRE_DATE IS NULL THEN 'Y'
    ELSE 'N' END = 'Y'
ORDER BY A2.SORT_SEQ, A1.JOIN_DATE
