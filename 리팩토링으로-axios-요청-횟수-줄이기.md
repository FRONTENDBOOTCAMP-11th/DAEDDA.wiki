## 문제 상황

<table>
<tr>
<td>
<img src="https://github.com/user-attachments/assets/c4f32184-0262-422a-8af3-fe5dbad3f1fd" width="300px" />
</td>
<td>
<img src="https://github.com/user-attachments/assets/bbe61d0d-8aa2-41fd-9a66-ba6bec0a5712" />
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

### 해결 방안

**1. GetMyProducts에서도 order과 관련된 정보를 불러올 수 있게 한다.**

 