### MySQL 데이터베이스 생성시 다음과 같이 인코딩 설정
CREATE SCHEMA IF NOT EXISTS `database_name` DEFAULT CHARACTER SET utf8 ;

> 그럼에도 불구하고 REQUEST데이터 및 FILE에서 읽어들인 한글이 JAVA 디버그 상에서는 정상적으로 표기되나 Mybatis를 통해 SQL문이 실행된 경우에는 한글이 물음표(?)로 입력되는 현상

### 다음과 같이 database.properties 파일에서 DB driver 연결시 인코딩 지정을 추가로 지정하여 해결

connectionStringForDevDb=jdbc:mysql://127.0.0.1:3306/database_name?useCursors=false&sendStringParametersAsUnicode=false**&characterEncoding=utf8**