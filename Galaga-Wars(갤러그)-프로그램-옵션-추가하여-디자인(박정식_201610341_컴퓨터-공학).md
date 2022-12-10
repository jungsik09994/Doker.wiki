# 기획 의도
- 기존에 주로 볼 수 있는 간단한 슈팅 게임 코드를 가져와서, 원하는 다양한 서브 옵션들을 추가하여 더 재미있는 미니 게임으로 커스터마이징 연습

# 설치환경
Processing Progaram 4.1.1(+ Sound Libraries 추가)

# 참고한 사이트
갤러그 기본 코드

https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=jcosmoss&logNo=221166092935

https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=jcosmoss&logNo=221170401192

https://nfish.tistory.com/entry/Processing-%EB%A7%88%EC%A7%80%EB%A7%89-%EA%B3%BC%EC%A0%9C

사운드 옵션 추가

https://blog.naver.com/PostView.nhn?blogId=a7343&logNo=222181980034&parentCategoryNo=&categoryNo=25&viewDate=&isShowPopularPosts=true&from=search

함수 사용 방법

https://rasino.tistory.com/66

클래스 참조

https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=technoetic2k&logNo=220118766815

갤러그 이미지 및 소리
- google 검색(이미지)
- https://jun1517.tistory.com/1468(소리)

# 코드

[졸프 과제_201610341 박정식.zip](https://github.com/jungsik09994/Doker/files/10200092/_201610341.zip)

# 실행화면
갤러그 실행 화면 

![image](https://user-images.githubusercontent.com/120255499/206855123-0419b07f-2565-41fd-a8cb-ddee498aa522.png)

# 참고사항

원본 코드에서 수정 내용

1. 음악(사운드) - 게임 배경음악(시작,정지), 죽는효과음, 슈팅효과음(마우스클릭)
2. 배경이미지, 조종하는 오브젝트 이미지, 떨어지는 오브젝트 이미지
3. 스코어 측정(맞춘 갯수 당 5점, 기회는 10번제한)
4. 죽는 이유 변경(기회 10번소진 or 선 아래로 내려가면 사망)
5. 텍스트 추가(죽거나 기회 소진 시 재시작 해달라는 문구, 스코어, 기회 표시)

게임방법

1. 처음 시작 시 기회는 10번 주어진다 
	> 기회 10번소진시 게임 끝
	> 못 맞추고 운석이 아래로 떨어질시 사망(끝)
2. 재시작을 할 경우는 아무키나 누르면 된다
	> 기회 초기화, 스코어 초기화

