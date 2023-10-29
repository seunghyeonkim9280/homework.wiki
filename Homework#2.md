1. SHP파일 다운로드 및 레이어 추가

부산시 행정경계에 대한 shp파일과 부산시 구별 인구에 대한 속성자료를 찾아 조인해 보고자 한다. 국가공간정보포털에서 부산시 행정경계에 관련된 shp파일을 다운로드할 수 있었다.

그리고 배경맵으로 openstreetmap을 사용하였고 투명도를 37로 낮추었다.

![977](https://github.com/seunghyeonkim9280/homework/assets/144196707/a13d088d-9da1-41a5-8822-1fd9fb1d43c6)


![978](https://github.com/seunghyeonkim9280/homework/assets/144196707/19d1cb05-eef9-44e0-b0e9-0aab31f377cd)

총객체수는 16개이며 속성테이블은 이와 같다 글자가 깨져서 인코딩을 korean으로 수정하였다.

2.영역에 대한 spreadsheet 가져오기(csv)

공공데이터 포털에서 부산시 집단급식소 현황에 관한 자료를 가져와 레이어추가를 하였다.
![9887](https://github.com/seunghyeonkim9280/homework/assets/144196707/acd71d38-7c77-4eb9-b01d-68b48f0a8ac6)

속성테이블의 객체수는 2887개였다.
![12341](https://github.com/seunghyeonkim9280/homework/assets/144196707/0737ff1a-522c-4ff9-9a0b-4a1823dd5f0f)

3.지오레퍼런싱 수행하기
구글 검색을 통해 부산시 행적구역 경계를 표시한 지도의 이미지 파일 찾아 사용하였다.
![12351212](https://github.com/seunghyeonkim9280/homework/assets/144196707/45eb8b0b-7fcf-4e8e-95c9-3eaccbca6c49)

![점10개](https://github.com/seunghyeonkim9280/homework/assets/144196707/b4900caf-09fb-442c-adb8-ca4a83abac87)
gcp점 10개를 지도의 경계부근에 찍었다.

![1231451242](https://github.com/seunghyeonkim9280/homework/assets/144196707/73db5c2c-c532-4f07-bbdb-f87bda91d9cf)
지오 레퍼런싱을 완료하고 투명도를 낮추었다.

잔여픽셀이 좀 큰곳은 수정하여 평균에러를 낮추어야 하는데 그러지 않아서 조금의 오차가 생긴것같다.
