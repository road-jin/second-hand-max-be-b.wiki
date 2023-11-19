## API 성능 테스트

### 1. 카테고리 전체 조회 

- TPS 1728 -> 2006   **16% 증가**

**캐시 적용 전**

![카테고리 조회 그래프](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%8F%E1%85%A1%E1%84%90%E1%85%A6%E1%84%80%E1%85%A9%E1%84%85%E1%85%B5%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%84%91%E1%85%B3.png)

![카테고리 조회 디테일](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%8F%E1%85%A1%E1%84%90%E1%85%A6%E1%84%80%E1%85%A9%E1%84%85%E1%85%B5%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%83%E1%85%B5%E1%84%90%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%AF.png)



**캐시 적용 후**

![카테고리 조회 캐시 그래프](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%8F%E1%85%A1%E1%84%90%E1%85%A6%E1%84%80%E1%85%A9%E1%84%85%E1%85%B5%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%8F%E1%85%A2%E1%84%89%E1%85%B5%20%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%84%91%E1%85%B3.png)

![카테고리 조회 캐시 디테일](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%8F%E1%85%A1%E1%84%90%E1%85%A6%E1%84%80%E1%85%A9%E1%84%85%E1%85%B5%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%8F%E1%85%A2%E1%84%89%E1%85%B5%20%E1%84%83%E1%85%B5%E1%84%90%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%AF.png)



### 2. 나의 동네 전체 조회 

- TPS 930 -> 1463  **57% 증가**

**캐시 적용 전**

![나의 동네 조회 그래프](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%82%E1%85%A1%E1%84%8B%E1%85%B4%20%E1%84%83%E1%85%A9%E1%86%BC%E1%84%82%E1%85%A6%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%84%91%E1%85%B3.png)

![나의 동네 조회 디테일](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%82%E1%85%A1%E1%84%8B%E1%85%B4%20%E1%84%83%E1%85%A9%E1%86%BC%E1%84%82%E1%85%A6%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%83%E1%85%B5%E1%84%90%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%AF.png)



**캐시 적용 후**

![나의 돵네 조회 캐시 그래프](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%82%E1%85%A1%E1%84%8B%E1%85%B4%20%E1%84%83%E1%85%AA%E1%86%BC%E1%84%82%E1%85%A6%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%8F%E1%85%A2%E1%84%89%E1%85%B5%20%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%84%91%E1%85%B3.png)

![나의 동네 조회 캐시 디테일](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%82%E1%85%A1%E1%84%8B%E1%85%B4%20%E1%84%83%E1%85%A9%E1%86%BC%E1%84%82%E1%85%A6%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%8F%E1%85%A2%E1%84%89%E1%85%B5%20%E1%84%83%E1%85%B5%E1%84%90%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%AF.png)



### 3. 상품 단건 조회 

- TPS 114 -> 1388  **10배 증가**

**캐시 적용 전**

![상품 조회 그래프](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%89%E1%85%A1%E1%86%BC%E1%84%91%E1%85%AE%E1%86%B7%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%84%91%E1%85%B3.png)

![상품 조회 디테일](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%89%E1%85%A1%E1%86%BC%E1%84%91%E1%85%AE%E1%86%B7%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%83%E1%85%B5%E1%84%90%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%AF.png)



**캐시 적용 후**

![상품 조회 캐시 그래프](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%89%E1%85%A1%E1%86%BC%E1%84%91%E1%85%AE%E1%86%B7%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%8F%E1%85%A2%E1%84%89%E1%85%B5%20%E1%84%80%E1%85%B3%E1%84%85%E1%85%A2%E1%84%91%E1%85%B3.png)

![상품 조회 캐시 디테일](https://raw.githubusercontent.com/road-jin/imagebox/main/images/%E1%84%89%E1%85%A1%E1%86%BC%E1%84%91%E1%85%AE%E1%86%B7%20%E1%84%8C%E1%85%A9%E1%84%92%E1%85%AC%20%E1%84%8F%E1%85%A2%E1%84%89%E1%85%B5%20%E1%84%83%E1%85%B5%E1%84%90%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%AF.png)