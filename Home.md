Welcome to the TIL wiki!
## GitHub Flow 실전편(개인)
1. 저장소 생성
2. 이슈 라벨, 마일스톤 설정
3. 프로젝트 칸반 만들기
4. 위키 개설하기
5. issue 쓰기(구현전에 꼭 만들기)
6. git clone
7. 브랜치(a) 만들기
8. 이슈에 따라 작업하기(저장 후 add, commit) (이슈 하나가 브랜치 하나(default))
9. 브랜치(a)에서 push 하기
10. github에서 Pull Request 생성하기
11. 코드리뷰(해줄 사람이 있다면)
12. Merge, 작업에 사용된 브랜치 지우기
13. remote의 업데이트 된 main을 로컬에도 적용($ git fetch origin main && git merge FETCH_HEAD)
14. 7~12의 작업을 모든 이슈를 해결할 때 까지 반복



깃 명령어
cd (폴더 만들기)
ls(현재 위치 확인)

git clone https://github.com/LEEHR95/fibo-ghflow.git (새로만든 랩포연결)
touch(파일 새로 만들기)
vi 만든 파일 이름 .py (만든 파일 안에 내용만들기)
--> i (텍스트 작성가능) - esc (종료) 아랫 하단에 명령어 입력 가능 - :wq (저장 후 나가기)

 (폴더로 이동)
vi 입력한 것 보기 cat
1개의 커밋 한뒤 하기
git add {파일명}.py
git commit -m 하기

git push origin main (푸쉬,최종)

로컬 브랜치 -> 깃헙에서 합치기 -> 로컬 메인에서 fetch -> 로컬 메인에서 머지 -> 로컬 브랜치 삭제

깃허브 홈페이지
- 라벨 설정
- 대략적인 이슈
- 프로젝트 생성-칸바? k~

개발팀 규칙? https://www.conventionalcommits.org/ko/v1.0.0/ 

https://github.com/kingwangzzang1234/TIL