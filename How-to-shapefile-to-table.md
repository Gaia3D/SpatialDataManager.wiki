일반 적인 Shape 파일을 데이터베이스에 저장하는 방법
## 각 디비별로 커멘드 라인이나 툴이 존재합니다.
* Oracle : [http://www.oracle.com/technetwork/database/enterprise-edition/downloads/jsfconvert-readme-129638.pdf](http://www.oracle.com/technetwork/database/enterprise-edition/downloads/jsfconvert-readme-129638.pdf)
* Pgsql : [http://gis.stackexchange.com/questions/39238/how-to-import-shp2pgsql](http://gis.stackexchange.com/questions/39238/how-to-import-shp2pgsql)
* Mssql : [http://www.sharpgis.net/page/shape2sql](http://www.sharpgis.net/page/shape2sql)
![https://sites.google.com/site/tadpole10image/commons/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-04-16%2014.28.54.png?attredirects=0](https://sites.google.com/site/tadpole10image/commons/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202015-04-16%2014.28.54.png?attredirects=0)

## SDM에서는 다음과 같은 방법으로 처리합니다. 
* Shape -> WKT -> insert statement 문으로 합니다.
* Spaital Column -> WKT -> Shape 로 변경합니다. 
