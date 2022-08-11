# 호텔 예약 취소 여부 예측을 위한 백엔드 서버 개발

## branch 전략

- github flow를 따른다.
- 브랜치명 : branch(모두 다 소문자)-이슈번호

## branch 종류

1. main branch, develop branch

- main
   - 제품으로 출시될 수 있는 branch
   - 사용자에게 배포 가능한 상태만 관리한다.
- develop
   - 다음 출시 버전을 개발하는 branch
   - 기능 개발을 위해 다수의 branch를 병합하기 위해 사용한다.
   - 모든 기능이 추가되고 버그가 수정되어 배포 가능한 안정적인 상태일 경우,
   - develop branch를 main branch로 병합한다.

2. feature branch

- feature
   - 새로운 기능 개발 및 버그 수정이 필요할 때마다 develop branch부터 나눈다.
   - 개발이 완료되면 develop branch로 merge 하여 다른 사람들과 공유한다.
- fix
    develop branch에서 발생한 버그를 수정하는 branch


## commit message 규칙

- **[branch name(다 소문자)] message**
- ex. [fix] 개발 규칙 오타 수정
- 본문내용: 
- **issue : #이슈번호** 
- 한글 사용
- 첫 줄은 단어 위주 사용
- 첫 줄 이후는 추가적인 부가 설명 필요 시에만 작성


## 개발 프로세스

1. issue 생성
   이슈 제목 작성시 **[브랜치 이름(첫글자는 소문자)]제목**
1. issue 기반 branch 생성
1. issue와 관련된 feature 개발 완료
1. 개인별 repo or branch에서는 각자 스타일에 맞춰서 commit
1. merge commit 생성 시(PR) commit message 규칙에 맞춰서 squash merge로 feature branch 제거
1. PR이 주요 branch로 merge되기 위한 조건
   **(PR제목 형식, 이슈와 동일)**
   - 최소 2명의 review의 승인
   - 승인 시, 'LGTM' 작성
1. 이슈 작성한 사람이 PullRequest 완료 이후 merge

## 주의할 점

- .gitignore에 동기화하지 않을 파일과 디렉토리를 모두 포함하지 말고 commit -all을 주의해서 할 것! 다 commit 하지 말것! 