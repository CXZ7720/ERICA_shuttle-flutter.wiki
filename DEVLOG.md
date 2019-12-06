# DEVLOG : 개발일지

***2019.11.07***
- Flutter 프로젝트 기본 구조 작성
- GridView 와 Card 를 이용한 UI 제작

***2019.11.08***
- 상단 카드에 삽입될 이미지 연결

***2019.11.13***
- 기존 GridView 구조를 버리고 Container 와 Row, Column 위젯을 이용하여 구조 재설계

***2019.11.22***
- [버스시간안내 API](https://github.com/CXZ7720/ERICA_shuttlecock_API) 로부터 데이터를 가져오는 부분 설계
- 메인 View 부분과 일부 비즈니스 로직 처리 분리. 반복되는 UI 드로잉 함수 또한 별도의 파일로 분리. (`main.dart`, `api.dart`, `reusable_card.dart`)
- Future Builder 기능을 이용해 API 로부터 가져온 데이터를 비동기로 처리하여 출력

***2019.11.28***
- 버스 정류장 별 Card Component 제작
- API 를 통해 가져온 시간표를 행선지와 함께 출력하도록 함.
- Style 같이 별도의 변수로 저장 될 수 있는 데이터는 따로 파일로 분리해서 import 하여 사용할 수 있도록 함. : `const.dart`
- Pull to refresh Dart Package 를 이용하여 "당겨서 새로고침" 기능구현.


***2019.11.29***
- readme.MD 문서작성
- license.MD 문서작성 - GPL3.0 적용.

***2019.11.30***
- 첫차와 막차는 별도로 표시될 수 있도록 함.
- SDK 의 최소 요구 버전 상향(2.1.0 -> 2.2.0)

***2019.12.02***
- API 요청 URL을 Google App Engine 으로 변경 - FutureBuilder 의 로딩시간을 획기적으로 단축.
- 버스 시간을 표시하는 Card 의 아이템 배치 변경.(첫차/막차 표시와 행선지를 두줄로)