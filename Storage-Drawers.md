![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/0.png)

출처 : https://www.curseforge.com/minecraft/mc-mods/storage-drawers

# 주요 특징

* 서랍에 적은 종류의 아이템을 대량으로 보관
* 저장량 혹은 특수기능 업그레이드
* 컨트롤러를 통해 네트워크 내 서랍 관리

# 목차

[[1. 개요|Storage Drawers#1 개요]]

[[2. 업그레이드|Storage Drawers#2 업그레이드]]

[[3. 열쇠|Storage Drawers#3 열쇠]]

[[4. 압축 서랍|Storage Drawers#4 압축 서랍]]

[[5. 컨트롤러|Storage Drawers#5 컨트롤러]]

[[6. 번외 1 - 타 모드와 연동|Storage Drawers#6 번외 1 - 타 모드와 연동]]

# 1. 개요

* 서랍은 보관할 수 있는 아이템 종류가 적은 대신 많은 개수를 보관할 수 있다
* 아이템 종류에 따라 보관 갯수가 달라지고, 이름에 종류가 표시된다
* 보관하려는 갯수, 배치공간에 따라 필요한것을 선택하여 사용할 수 있다
* 조합시 반블럭을 사용하면 Half Drawers 가 된다 (보관가능한 개수가 절반)

1종류 : XXX Drawers 1x1 -> 각 종류 별 32 스택 (32x64 = 2,048개)<br>
2종류 : XXX Drawers 1x2 -> 각 종류 별 16 스택 (16x64 = 1,024개)<br>
4종류 : XXX Drawers 2x2 -> 각 종류 별 08 스택 (08x64 = 512개)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/1.png)

* 서랍에 아이템이 보관되어 있으면 각 칸에 아이템 아이콘이 표시된다
* 서랍을 바라보면 각 칸에 보관중인 아이템 개수가 표시된다

## 서랍 조작법

* 좌클릭 : 바라보고 있는 칸의 아이템을 1개 빼낸다
* Shift+좌클릭 : 아이템을 64개 빼낸다
* 우클릭 : 바라보고 있는 칸에 들고 있는 아이템을 넣는다
* 연속 우클릭 : 바라보고 있는 칸에, 해당 칸에 보관된 아이템과 같은 종류의 아이템을 일괄적으로 넣는다

> 아이템 빼기 : 빼낸 아이템은 인벤토리에 넣는다<br>인벤토리가 가득 찼다면, 땅에 떨어진다

> 아이템 넣기 : 아이템을 넣으려면 칸이 비어있거나<br>손에 들고 이있는 아이템이 칸에 보관된 아이템과 같은 종류여야 한다

# 2. 업그레이드

* 서랍에 업그레이드를 설치하면 보관 갯수 제한을 늘리거나, 특수 기능을 부여할 수 있다

## 업그레이드 종류

### 1. 갯수 제한 증가

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/2.png)

* 중복 설치 가능
* 서랍의 기본 보관 갯수에 비례하여 증가한다
* 여러개 설치되어 있으면 배수를 모두 합쳐서 최종 갯수 제한을 계산한다
* x32 가 3개 설치되어 있는 경우, x96 효과

### 2. 갯수 제한 감소

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/3.png)

* 중복 설치 불가
* 갯수 제한을 64개 (1스택) 로 변경한다
* 의도적으로 적은 양을 보관해야 하는 경우 사용한다
* e.g. 제작 중간 단계에 사용할 임시 재료를 미리 만들어 두는 경우
* e.g. 자주 사용하는 아이템을 미리 만들어 두는 경우 등

### 3. 공허

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/4.png)

* 중복 설치 불가
* 서랍이 가득차도 아이템을 계속 넣을 수 있다
* 초과된 아이템은 보관되지 않고 삭제된다
* 농장/자동화 설비에서 아이템이 넘치지 않게 하는 용도로 사용할 수 있다

### 4. 레드스톤

* 중복 설치 불가
* 기능에 따라 총 3종류 업그레이드가 존재한다
* 레드스톤 업그레이드는 하나만 설치할 수 있다

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/5.png)

* 보관 개수 제한 대비 현재 보과 개수에 비례하여 레드스톤을 출력한다
* 비교기와 같은 용도로 사용할 수 있다
* 1개 보관시 : 레드스톤 세기 1
* 최대 보관시 : 레드스톤 세기 15

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/6.png)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/7.png)

* 중복 설치 불가
* 레드스톤 업그레이드와 기능은 동일하다
* 출력을 결정할 칸을 선택하는 방법에 차이가 있다
* 칸을 선택하기 때문에 1x1 에서는 레드스톤 업그레이드와 기능이 동일함
* 1x2, 2x2 와 같이 칸이 나누어진 서랍에서 의미가 있다
* Min : 아이템이 가장 적은 칸을 기준으로 출력한다
* Max : 아이템이 가장 많은 칸을 기준으로 출력한다

### 5. 발광

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/8.png)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/9.png)

* 중복 설치 불가
* 아이템 아이콘이 밝기에 영향을 받지 않는다

### 업그레이드 설치/관리

* 업그레이드는 서랍 당 7개 까지 설치 할 수 있다
* 업그레이드 아이템을 들고 서랍에 우클릭하여 설치할 수 있다
* 맨손으로 상자를 Shift+우클릭하면 서랍 관리 GUI 가 표시된다
* Upgrades 칸에서 직접 업그레이드 아이템을 넣거나 빼서, 업그레이드를 관리할 수 있다

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/10.png)

# 3. 열쇠

* 서랍에 우클릭하여 사용할 수 있다
* 사용할 때 마다 기능을 활성화/비활성화 한다
* 한 서랍에 여러 열쇠를 사용할 수 있다

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/11.png)

* 서랍의 아이템을 잠글 수 있다
* 칸의 모든 아이템을 빼내도, 해당 아이템이 0 개로 표시된다
* 농장/자동화 설비에서 해당 칸에 다른 아이템이 섞이는 것을 막는 용도로 사용할 수 있다

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/12.png)

* 칸에 보관된 개수를 표시한다
* 발광 업그레이드가 설치되어 있다면, 개수도 밝기에 영향을 받지 않는다

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/13.png)

* 기능이 활성화 되어 있다면 서랍에 아이콘/숫자가 표시된다

# 4. 압축 서랍

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/14.png)

* 블럭, 주괴, 조각 같이 여러 형태로 압축/분해하는 아이템을 보관할 때 유용하게 사용할 수 있다
* 형태 구분 없이 아이템을 넣을 수 있다
* 각 칸에 좌클릭시 해당 형태로 자동으로 변환되어 아이템을 꺼낸다
* 덕분에 조합으로 블럭/조각으로 만드는 과정이 생략된다
* 벽돌, 슬라임볼, 점토 등 아이템도 보관할 수 있다

# 5. 컨트롤러

## 개요

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/15.png)

* 컨트롤러와 인접/연결된 서랍은 모두 컨트롤러에 종속될 수 있다
* 컨트롤러와 서랍간 경로에 빈칸이 없어야 한다
* 경로는 서랍, 트림으로 연결되어 있어야 한다
* 컨트롤러와 서랍간 거리가 12블럭 이내에 있어야 종속된다

## 조작법

* 우클릭: 들고있는 아이템을 종속된 서랍에 아이템에 보관한다<br>해당 아이템을 보관중인 서랍이 있어야 한다

* Shift+우클릭: 인벤토리의 모든 아이템을 종속된 서랍에 보관한다<br>서랍에 보관중인 아이템만 보관된다

## 호퍼 연결 / 파이프

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Storage%20Drawers/16.png)

* 컨트롤러에 호퍼를 연결하면 호퍼의 아이템이 서랍에 보관된다 (혹은 파이프)
* 우클릭과 달리, 해당 아이템을 보관중인 서랍이 없어도 아이템이 보관된다
* 서랍이 가득차면 자동으로 다른 서랍에 보관된다

## 컨트롤러 보관 우선순위

* 순번이 낮을 수록 우선순위

1. 잠겨 있고 같은 아이템이 들어있는 아무 서랍
1. 잠겨 있고 공허 업그레이드가 되어 있으며 같은 아이템이 들어있는 아무 서랍
1. 잠겨있지 않고 같은 아이템이 들어있는 아무 서랍
1. 잠겨있지 않고 공허 업그레이드가 되어 있으며 같은 아이템이 들어있는 아무 서랍
1. 잠겨있지 않고 비어있는 아무 서랍

## 슬레이브

* 하나의 컨트롤러에 여러 슬레이브를 설치할 수 있다
* 컨트롤러에 인접/연결 되어야 한다
* 호퍼/파이프에 연결하여 아이템을 보관할 수 있다
* 우클릭으로 아이템을 보관할 수 **없다**

## 트림

* 장식용 블럭이다
* 컨트롤러와 서랍을 연결할 때 사용할 수 있다

# 6. 번외 1 - 타 모드와 연동