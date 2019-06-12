1. TABLE 생성 
DROP TABLE topic;

### CREATE TABLE author (
  aid NUMBER(11) NOT NULL,
  name varchar(10) DEFAULT NULL,
  city varchar(10) DEFAULT NULL,
  profile_id VARCHAR2(11) DEFAULT NULL,
  PRIMARY KEY (aid)
);
INSERT INTO  author  VALUES (1,'egoing','seoul',1),(2,'leezche','jeju',2),(3,'blackdew','namhae',3);

DROP TABLE PROFILE;

CREATE TABLE  profile  (
  pid  NUMBER(11) NOT NULL,
  title  varchar(10) DEFAULT NULL,
  description varchar2(30),
  PRIMARY KEY ( pid )
);
INSERT INTO  profile  VALUES (1,'developer','developer is ...');,(2,'designer','designer is ..'),(3,'DBA','DBA is ...');



DROP TABLE  topic;
CREATE TABLE topic (
  tid NUMBER(11) NOT NULL,
  title varchar(45) DEFAULT NULL,
  author_id varchar(45) DEFAULT NULL,
  description varchar2(30),
  PRIMARY KEY (tid)
);
 INTO `topic` VALUES (1,'HTML','HTML is ...','1'),(2,'CSS','CSS is ...','2'),(3,'JavaScript','JavaScript is ..','1'),(4,'Database','Database is ...',NULL);

create table author 