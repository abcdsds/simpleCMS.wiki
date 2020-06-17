회원 관리
===

![image](https://user-images.githubusercontent.com/50533198/84944449-c0352680-b120-11ea-9c46-70cf1a81c15a.png)

* 서버내에서 페이징처리함.

회원 수정
===

![image](https://user-images.githubusercontent.com/50533198/84944528-da6f0480-b120-11ea-8b35-336a7cbb7b8b.png)

* 회원의 등급도 수정가능.


회원 삭제
===

* 실제 삭제처리되진 않으며 닉네임 이메일 아이디 앞에 delete-date-를 추가하여 수정함.

게시판 목록
===

![image](https://user-images.githubusercontent.com/50533198/84944623-05f1ef00-b121-11ea-8c88-38371509bf13.png)

* 데이터양이 얼마 안될것으로 예상되 데이터를 전부가져온후 클라이언트 단에서 페이징처리함.

게시판 등록
===

![image](https://user-images.githubusercontent.com/50533198/84944694-215cfa00-b121-11ea-862f-3503cfbdb3bb.png)

* url로 쓰일 경로와 접속가능한 회원 등급을 작성.

게시판 수정
===

![image](https://user-images.githubusercontent.com/50533198/84944766-3fc2f580-b121-11ea-87ae-28cd44c8f990.png)

* 하단에 관리자 추가 버튼을 누르면 유저 목록이 나오며 관리자로 선택가능함.
 * 이미 추가한 관리자는 추가 불가능.
 * 해제시 관리자 해제됨.

게시판 삭제
===

* 게시판에 등록된 글들은 삭제되지 않으며 deleted 필드가 y값으로 일괄 변경됨.
 * 쿼리가 일괄조회후 하나씩 수정하는 증상이 없게 작성함.

* 게시판과 게시판 매니저는 삭제됨.
 * 게시판 매니저는 deleteInBatch를 사용하여 일괄 삭제.

메뉴 목록
===

![image](https://user-images.githubusercontent.com/50533198/84945182-ea3b1880-b121-11ea-9704-0a56f7d5bff6.png)

* 클라이언트단에서 페이징처리.

메뉴 추가
===

![image](https://user-images.githubusercontent.com/50533198/84945515-5289fa00-b122-11ea-8ead-de0a5b97c6a8.png)

* 상위메뉴 추가시 추가한 상위메뉴의 하위메뉴로 등록됨.
 * 상위메뉴 추가 버튼을 누르면 상위메뉴는 상위메뉴가 없는 메뉴만 목록에 나타남.

* 메뉴 종류에서 게시판 선택후 게시판 추가 버튼을 누르면 게시판을 추가 가능
 * 이때 경로는 게시판의 경로와 동일하게 변경되며 수정불가능.

메뉴 수정
===

![image](https://user-images.githubusercontent.com/50533198/84945217-f8893480-b121-11ea-99f6-0ba2af51b1b2.png)

* 메뉴 종류는 페이지 , 링크 , 게시판이 있으며 각각 종류마다 나타나는 필드가 다름.
 * 링크와 페이지는 같으나 게시판은 게시판 등록 페이지가 뜸.

* 메뉴 종류에서 게시판 선택후 게시판 추가 버튼을 누르면 게시판을 추가 가능
 * 이때 경로는 게시판의 경로와 동일하게 변경되며 수정불가능.

메뉴 삭제
===

* 하위메뉴가 있는 메뉴는 삭제 불가능.


게시판 스키마
===

![image](https://user-images.githubusercontent.com/50533198/84946534-d55f8480-b123-11ea-9d72-c453e8a89f8a.png)


게시판 매니저 스키마
===

![image](https://user-images.githubusercontent.com/50533198/84946619-f1fbbc80-b123-11ea-98f3-e8a806c23694.png)


메뉴 스키마
===

![image](https://user-images.githubusercontent.com/50533198/84946708-13f53f00-b124-11ea-9d77-9525e9e5f1d0.png)




