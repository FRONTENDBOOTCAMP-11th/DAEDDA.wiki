## 문제 상황

<table>
<tr>
<td>
<img src="https://github.com/user-attachments/assets/7a2e2297-ac22-4d1d-8ccb-b5bf93d292df" width="300px" />
</td>
<td>
<img src="https://github.com/user-attachments/assets/bd1405f5-3056-4af1-aa5f-0ed10c3de74b" />
</td>
</tr>
</table>

알바 내역 탭의 내가 시킨 일 페이지에서 일 목록을 불러올 때,

내가 등록한 일들을 조회하는 요청 외에도 모든 일들에 대해 상세 조회 요청을 한번씩 더 한다.

### 문제 이유

<img src="https://github.com/user-attachments/assets/20919b9f-5f10-47d0-983a-d6014d97a481" width="600px" />

내가 한 일(Worked)와 내가 시킨 일(Employed)에서 일 목록을 불러오기 위해서 각각 다른 API (GetMyProducts, GetMyOrders)를 사용한다. (쇼핑몰 API 활용의 한계)

하지만 리뷰 작성(reviewWirte) 페이지에서는 주문 내역(order) 데이터를 사용하고, GetMyProducts에서는 주문 내역을 획득할 수 없다.

따라서 EmployedItem 컴포넌트에서 GetProductDetail 요청을 한 후 응답에서 선택된 order를 

navigate의 state를 사용해 리뷰 페이지로 전달하도록 구현했는데,

이 때문에 불필요한 요청이 발생한 것이다.

> EmployedItem 컴포넌트에서 GetProductDetail 요청을 하면 안 된다.

### 해결 방법

**1. GetMyProducts에서도 order과 관련된 정보를 불러올 수 있게 한다.**

- 구인 글에서 지원자가 채택되면, product의 extra.worker 속성에 채택된 지원자의 id와 주문(지원) id를 저장한다.

<img src="https://github.com/user-attachments/assets/a6eb21cf-828b-42cb-bf1c-e65695e36bfe" width="400px" />


**2. 알바 내역, 리뷰 작성에서 렌더링, 기능 로직에 사용된 order를 product로 대체한다.**

- EmployedItem에 productId 대신 product를 전달한다.

![image](https://github.com/user-attachments/assets/4fba9e09-5bcf-43ae-bf0a-42d5dc42aa08)

 - 기존 EmployedItem에서 orderId가 필요했던 함수에 product.extra.worker.orderId를 사용한다.

![image](https://github.com/user-attachments/assets/a808098a-dcef-4451-9b20-de9c382f2fd0)

- 알바 내역 페이지에서 reviewWirte로 넘어갈 때, navigate의 state에 order 대신에 product를 전달한다.

![image](https://github.com/user-attachments/assets/bbedf323-37de-4818-b271-bf3b64ba42f9)

- reviewWirte 페이지에서 product를 사용한다.
    - worked -> reviewWrite: order를 전달해 order.products[0] 사용
    - employed -> reviewWrite: product 전달해 product 사용

### 결과

<table><thead>
  <tr>
    <th>페이지</th>
    <th>사용된 axios 요청 (이전)</th>
    <th>사용된 axiod 요청 (이후)</th>
  </tr></thead>
<tbody>
  <tr>
    <td rowspan="2">내가 한 일 (Worked)</td>
    <td>GetOrders</td>
    <td>GetOrders</td>
  </tr>
  <tr>
    <td>GetOrderState</td>
    <td>GetOrderState</td>
  </tr>
  <tr>
    <td rowspan="3">내가 시킨 일 (Employed)</td>
    <td>GetMyProducts</td>
    <td>GetMyProducts</td>
  </tr>
  <tr>
    <td>GetProductDetail</td>
    <td>GetOrderState</td>
  </tr>
  <tr>
    <td>GetOrderState</td>
    <td></td>
  </tr>
</tbody>
</table>

<img src="https://github.com/user-attachments/assets/4edc6e2c-9c82-4211-94f5-efcda2a9965d" width="600px" />

> EmployedItem에서 하나의 axios 요청을 제거했지만, 이것은 EmployedItem의 개수가 많을수록 따라서 증가하므로 실제로는 리팩토링의 효과가 더 클 것이다.

### 느낀 점

- 백엔드의 데이터 구조와 프론트엔드에서 서버 요청을 보내는 방법에 따라 효율성이 크게 달라질 수 있다는 것을 알게 되었다.

- EmployedItem과 같이 데이터 배열을 map하기 위해 사용되는 컴포넌트에서는 axios 요청의 비용이 높다는 것을 깨달았다.

- axios 요청 로직은 최대한 단순하게 구성해야 하고, 이를 지키지 못할 시 예상하지 못한 에러(요청으로 cache된 데이터의 refetch가 동작하지 않는 등)가 발생할 수 있다는 점을 알게 되었다. 