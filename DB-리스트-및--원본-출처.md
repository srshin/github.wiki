``
# DB Table List 
1. AddressTable
2. AddressTable2 
3. AdminTable
4. OnionPriceTable
5. OnionTable
6. RegionTable
7. UserTable
8. WeatherTable
9. WeatherTable2
10. WeatherTable3

# DB 데이터 원본 출처

## 기상 관련 DB

1-1 
* 테이블명 : WeatherTable , WeatherTable2 , WeatherTable3 
* SQL `create table WeatherTable (`
`stnId number(10),`
`taDate varchar2(30),`
`average number(20,3),`
`taMax number(20,3),`
`taMin number(20,3),`
`rnDay number(20,3),`
`sunLight number(20,3)`
`);`
* create table weathertable2
as 
select a.ONENAME, stnname, tadate, average, tamax, tamin, rnday, sunlight
from weathertable w, weatherbranch b, ADDRESSTABLE2 a
where w.stnid = b.stnid and a.TWONAME like  b.STNNAME||'%' ;

* create table weathertable3 
as
select onename, tadate, round(avg(average), 2) average,  round(avg(tamax), 2) tamax , round(avg(tamin), 2) tamin , round(avg(rnday), 2) rnday , round(avg(sunlight),2) sunlight 
from weathertable2 w
group by onename, tadate
order by onename, tadate;
* CSV 파일명 : 종관기상정리.csv
* 원본 출처 : [기상자료개방포털](https://data.kma.go.kr/cmmn/main.do)

1-2
* 테이블명 : WeatherBranch
* SQL `create table WeatherBranch (`
`stnId number(10),`
`stnName varchar2(20),`
`stnBranch varchar2(50),`
`latitude number(20,5),`
`longitude number(20,5)`
`);`
* CSV 파일명 : 종관기상지점.csv
* 원본 출처 : 

1-3
* 테이블명 : AddressTable, AddressTable2
* SQL `create table AddressTable(`
`depthOneId varchar2(50),`
`deptOneName varchar2(50),`
`depthTwoId  varchar2(50),`
`deptTwoName varchar2(50),`
`depthThreeId  varchar2(50),`
`deptThreeName varchar2(50)`
`);`
* 
create table addresstable2
as
select distinct depthoneid, deptonename, depthtwoid, depttwoname
from addresstable 
where depttwoname is not null
order by depthoneid;


ALTER TABLE addresstable2 RENAME COLUMN depthoneid TO oneid;
ALTER TABLE addresstable2 RENAME COLUMN deptonename TO onename;
ALTER TABLE addresstable2 RENAME COLUMN depthtwoid TO twoid;
ALTER TABLE addresstable2 RENAME COLUMN depttwoname TO twoname;

* CSV 파일명 : 행정구역코드.csv
* 원본 출처 : 

## 양파 관련 DB
1-1
* 테이블명 : OnionTable
* SQL 
`  create table onionTable (year varchar2(30), region varchar2(30), area number(38), unitOutput number(38), output number(38));`
* CSV 파일명 : onionTalbe_rowdata(2000~2017).csv
* 원본 출처 : [국가통계포털](http://kosis.kr/index/index.do;jsessionid=11JHA97MjC26dfGOolmndJIQv6vR31TPMl8E6gwaNwfs36yvUruT75xYeonrd8HF.STAT_WAS1_servlet_engine1)

1-2
* 테이블명 : RegionTable
* SQL
`  create table RegionTable(id number(38), region varchar2(30));`

1-3. 
* 테이블명 : OnionPriceTable
* SQL 
 
* CSV 파일명 : 가격정보.csv
* 원본 출처 : [농산물유통정보](https://www.kamis.or.kr/customer/price/wholesale/period.do)

## 유저, 어드민 DB
1-1 
* 테이블명 : userTable 
* SQL 
` create table userTable(
id varchar2(20) primary key,
password varchar2(50) not null,
email varchar2(60) not null);` 
* CSV 파일명 : none
* 원본 출처 : 가상데이타

1-2
* 테이블명 : adminTable
* SQL (1)
` create table adminTable(
id varchar2(20) primary key,
password varchar2(50) not null,
email varchar2(60) not null);` 
* SQL (2)
` insert into adminTable values('admin', '1234', 'admin@encore.com');`
* CSV 파일명 : none
* 원본 출처 : 가상데이타
