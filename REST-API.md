# REST API 시연
REST API를 통해서 데이터베이스에 데이터를 CRUD(Create, Read, Update, Delete)합니다.

| Collection       | URL                                          | Action          |
| ---------------- | -------------------------------------------- | --------------- |
| 음식점           | /restaurants                                 | GET, POST       |
| 음식점 상세정보  | /restaurants/:restaurantid                   | GET, PUT, DELTE |
| 음식점 리뷰      | /restaurants/:restaurantid/reviews           | GET, POST       |
| 음식점 리뷰 정보 | /restaurants/:restaurantid/reviews/:reviewid | GET, PUT, DELTE |
| 음식점 메뉴      | /restaurants/:restaurantid/menu              | GET, POST       |

<br><br>

* **음식점 리스트**

Longitude와 Latitude를 쿼리로 전달해 현재 위치에서 가까운 음식점 리스트를 가져옵니다.
<img src='https://user-images.githubusercontent.com/73764308/99344520-a1a3a900-28d3-11eb-9e35-2ccf8c5a932d.PNG' alt="음식점리스트" width="700px">

<br><br>

* **음식점 등록**

POST 방식으로 음식정 정보를 등록합니다.

<img src="https://user-images.githubusercontent.com/73764308/99344519-a10b1280-28d3-11eb-823f-208d79ee9727.PNG" width="700px">

<br><br>

* **음식점 아이디를 통해 음식점 정보 가져오기**

GET방식으로 음식점 아이디를 입력해 음식점 정보를 가져옵니다.

<img src="https://user-images.githubusercontent.com/73764308/99344513-9fd9e580-28d3-11eb-846a-3831979f340b.PNG" width="700px">

<br><br>

* **음식점 메뉴 등록**

POST방식으로 음식점에 음식을 등록합니다.

<img src="https://user-images.githubusercontent.com/73764308/99344517-a10b1280-28d3-11eb-84c6-89e94fddaba6.PNG" width="700px">