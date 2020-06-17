게시글
===

![image](https://user-images.githubusercontent.com/50533198/84942123-58c9a780-b11d-11ea-88c0-be105e4d937d.png)

* 회원만 이용가능하며 게시판마다 접속할수있는 권한이 다름.
 * 예) admin 은 어느곳이나 접속가능하며 user는 user권한을 가진 게시판만 접속가능.
* 내부에서 직접 페이징처리해서 출력함.
* prev next 값은 따로 쿼리만들어서 가져옴.

게시글 작성
===

![image](https://user-images.githubusercontent.com/50533198/84942286-86aeec00-b11d-11ea-985f-2d514276d228.png)

게시글 뷰
===

![image](https://user-images.githubusercontent.com/50533198/84942332-9b8b7f80-b11d-11ea-9604-79a68597fc3c.png)

* 자신의 글일 경우 우측 상단에 수정 삭제가 뜨며 수정과 삭제가 가능함.
* 조회수는 중복체크 방지를 위해 쿠키를 사용.
* up버튼을 누르면 up이 증가 down버튼을 누르면 down이 증가하지만 한번만 가능함.

게시글 수정
===

![image](https://user-images.githubusercontent.com/50533198/84943111-d7731480-b11e-11ea-9d8e-7e42458e9199.png)

게시글 삭제
===

* 실제로 삭제되진 않고 deleted 필드의 값이 Y로 변경됨

댓글
===

![image](https://user-images.githubusercontent.com/50533198/84943331-2faa1680-b11f-11ea-8101-32f136debaaa.png)

* 게시글 뷰 페이지 하단에 위치하고 있음.

* querydsl로 post 데이터를 가져올때 같이 가져옴.
  * parent가 없는 댓글만 가져온후 그 하위 데이터들을 join해서 가져온후 출력

* 자기가 작성한 댓글에만 수정 삭제 버튼이 뜸.

* up버튼을 누르면 up이 증가 down버튼을 누르면 down이 증가하지만 한번만 가능함.

댓글 수정
===

![image](https://user-images.githubusercontent.com/50533198/84943487-62540f00-b11f-11ea-844b-2547d94b5fec.png)

* 댓글과 대댓글 모두 수정버튼 누르면 하단에 수정가능한 textarea가 나타남.
 * 마찬가지로 댓글 버튼 누르면 하단에 작성가능한 textarea가 나타남.

댓글 삭제
===

* 실제로 삭제되진 않고 deleted 필드의 값이 Y로 변경됨
  * 댓글이 대댓글일경우 삭제된 댓글이라고 나옴.


게시글 스키마
===

![image](https://user-images.githubusercontent.com/50533198/84946417-a34e2280-b123-11ea-8535-7fa09bc8dc99.png)


댓글 스키마
===

![image](https://user-images.githubusercontent.com/50533198/84946376-8fa2bc00-b123-11ea-9336-86caacb6bf09.png)


게시글 댓글 투표 스키마
===

![image](https://user-images.githubusercontent.com/50533198/84946926-60407f00-b124-11ea-9c81-a02a7c59bbfa.png)


