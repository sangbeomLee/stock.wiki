
# Stock App 리팩토링: 구조파악

> 다른 open source Stock App 의 문제점을 파악하고 리팩토링 하는 작업을 진행합니다.

## 개선
- MVC 디자인패턴으로 구현 하려합니다.
- UI: - 스토리보드와 코드베이스 → coordinatePattern 과 xml 을 이용하여 분리하려고 합니다.
- setup 과 update 를 구분하여 정의하려 합니다.
- 전체적인 네이밍 개선이 필요해 보입니다.
- 각 기능에 추가할 점이 있다면 추가하겠습니다.

## 목표
- 내 코드가 아닌 다른사람의 코드를 보면서 어떠한 생각을 가지고 작성했는지 생각하며 코드 작성 해 보기
- 가독성이 좋아 이야기처럼 읽히는 코드를 추구하기
- 구조 변경 및 기능 추가
- Issues 관리, WIKI, PR 등 GitHub 도구를 적극 활용하기


## 기능

### MyStocksViewController.swift

> userDefault 에 저장된 리스트를 가져와 데이터를 요청한 후 stock list 로 보여준다.

- 삭제면 삭제 왼쪽으로 스왑이면 스왑 하나씩만하기
- fetchStockData 등 네트워크 관련 동작을 분리한다.

### AddStockViewController.swift

> Stock 리스트를 보여주며 원하는 stock 을 누르면 해당 데이터를 즉각 받아온다.

- searchController 에서 입력받은 것을 바로 네트워크 통신을 통해 가져온다.
- Code 로 UI 작성
- 선택한 후 취소할 수가 없다.
- 누르자마자 데이터를 가져온다. → 버튼을 눌렀을 때 하는 편이 좋겠다.
- 처음에 기본 popularSymbols 를 가지고 있는데 이 부분에서 단순히 이름만 보여주는게 아니라 약자를 풀어쓰거나 간략히 설명하는 글도 같이 나왔으면 좋겠다. + 더 한다면 해당 셀을 눌렀을 경우 간략한 정보가 밑으로 쭉 나오게 했으면 좋겠다. (대댓글 처럼)

### DetailViewController

> 선택된 Stock 의 정보를 뿌려줍니다.  뉴스, 프로필, 이미지 등등등 의 정보를 보여줍니다.

- DetailSection 으로 나뉘어 TableView 에 보여줍니다.
- 관련된 모든 뉴스를 보여줍니다. → 개수재한을 두고 페이지를 넘기는 형식으로 바꿔보자.

### Finnhub

> Stock API 를 통해 받아오는 model 이며 각 필요한 URL 을 반환합니다.

- extension URL 을 통해 network 통신을 진행합니다.