## Coding-Convention
* 명명 규칙
  * Java 
    * 변수, 함수 : 카멜 케이스
    ```java
    private TestService testService;
    private String tableName;
    public String getTableName() { return tableName; }
    ```
    * 상수 : 대문자 스네이크 케이스
    ```java
    private final int MAX_COUNT = 10;
    ```
  * Database
    * 테이블, 뷰, 컬럼 : 소문자 스네이크 케이스
    ```
    table : free_board
    view : free_board_view
    column : no;
    column : member_no;
    ```
    * 컬럼의 접두어는 외부 테이블의 경우에만 사용하되, 줄여쓰지 않습니다.
    ```
    ex) table : board
    bno (X) -> no (O)
    board_no (X) -> no (O)
    mem_no (X) -> member_no (O)
    ```

<H2>Commit Log 작성 규칙</H2>

* [#'이슈 번호' '이슈 제목'] '코멘트' <br>
* 예시) [#9 관리자페이지] 도서 등록 폼 생성 작업 - 검색 및 등록에 사용할 SearchType 추가 <br>
* ※ '코멘트' 내용은 생략 가능합니다. (대충 적어도 된다는 뜻)

<H2>데이터베이스 정보</H2>
- IP : 220.70.33.29 <br/>
- 사용자 : whdtud <br/>
- 암호 : 01234567 <br/>