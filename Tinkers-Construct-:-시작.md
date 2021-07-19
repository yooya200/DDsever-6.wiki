# 목차

[[1. 도구 제작 관련 아이템 블럭 소개|Tinkers Construct : 시작#1 도구 제작 관련 아이템 블럭 소개]]

[[2. 첫 도구 만들기|Tinkers Construct : 시작#2 첫 도구 만들기]]

[[3. 도구 수리하기|Tinkers Construct : 시작#3 도구 수리하기]]


# 1. 도구 제작 관련 아이템 블럭 소개

## 1. Crafting Station

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/CratingStation.png)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/CratingStation2.png)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/CratingStation3.png)

* Crafting Station 은 기존 제작대에 여러 기능이 추가된 블럭이다

1. 창을 닫아도 아이템이 남아있음
2. 옆에 연결된 상자의 내용물을 표시한다 (Iron Chest 지원)<br>
바로 제작에 사용할 수 있다

3. 옆에 연결된 도구 제작 관련 블럭이 있다면, GUI 위쪽에 탭으로 표시한다<br>
창을 닫지않고 다른 블럭의 작업을 할 수 있다

## 2. Part Builder

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/PartBuilder.png)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/PartBuilder2.png)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/PartBuilder3.png)

* Part Builder 는 도구를 만들기 위한 부품을 만들 수 있다
* 비금속류 재료만 사용할 수 있다
* 금속류 재료는 나중에 설명할 멜터/용광로를 사용해야 부품으로 만들 수 있다

1. Pattern 을 올려놓는 칸이다
2. 부품의 재료를 올려 놓는 칸이다
3. 만드려는 부품의 종류를 선택할 수 있다<br>
도구마다 요구하는 부품의 종류가 다르다
4. 부품을 가져갈 수 있다<br>
패턴에서 요구하는 개수만큼 재료를 사용한다
5. 재료의 특성, 소모 재료 개수를 표시한다<br>
Pattern Cost : 소모 재료 개수<br>
Material Value : 올린 재료 개수<br>
그 아래로 해당 재료의 특성을 표시한다

## 3. Tinker Station

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/TinkerStation.png)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/TinkerStation2.png)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/TinkerStation3.png)

* Tinker Station 은 1티어 도구를 제작/수리/변경할 수 있다

1. 작업을 선택할 수 있다<br>
수리/변경 및 만드려는 도구를 선택한다

1. 도구 및 부품, 재료를 올릴 수 있다
1. 작업된 도구를 가져갈 수 있다
1. 도구의 설명 및 특성을 표시한다

# 2. 첫 도구 만들기

* 도구 제작 순서는 대략 아래와 같다

1. 도구에 필요한 부품을 확인한다
2. 부품을 만든다
3. 도구를 만든다

## 1. 부품 확인

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/MyFirstTool0.png)

1. Tinker Station 에서 만들고 싶은 부품을 선택한다
2. 필요한 부품을 확인한다

## 2. 부품 만들기

### 1. 머리

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/MyFirstTool1.png)

* 곡괭이는 머리, 손잡이, 조임쇠가 필요하다
* 머리는 모든 도구에서 가장 주요한 부품이다
<br>기본 내구도, 채광 레벨, 채광 속도를 결정한다

* 조약돌을 사용하여 곡괭이 머리를 만든다면 아래 능력을 갖는다
* 내구도 : 130
* 채광 레벨 : 돌
* 채광 속도 : 4


### 2. 손잡이

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/MyFirstTool2.png)

* 손잡이는 계수에 영향을 준다
<br>주로 내구도 계수를 선호하는 편이다

* 나무를 사용하여 손잡이를 만든다면 아래 계수를 갖는다
* 내구도 x1
* 채광 속도 x1

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/MyFirstTool3.png)

* 조약돌을 사용하여 손잡이를 만들면, 내구도가 x0.8 이 된다
* 조약돌 곡괭이 머리 내구도가 130 이니 0.8 을 곱한 104 가 최종 내구도가 된다
* 하지만 채광 속도가 x1.1 이된다
* 부품 제작시 이러한 방식으로 능력, 계수를 비교하며 재료를 선정하면 된다


### 3. 조임쇠

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/MyFirstTool4.png)

* 조임쇠는 도구 성능에 영향을 주지 않는다
<br>때문에 원하는 능력을 가지는 재료를 사용하거나,
<br>남는 재료를 사용하기도 한다

* 나무 조임쇠는 Cultivated 1 능력을 얻는다

## 3. 도구 만들기

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/MyFirstTool5.png)

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/MyFirstTool6.png)

* 다시 Tinker Station 에서 곡괭이를 선택하고, 부품을 올리면 도구를 제작할 수 있다
* 우측 에서 도구의 최종 성능을 확인할 수 있다
* 돌 손잡이에 내구도 x0.8 으로 최종 내구도가 104 이 된것을 확인할 수 있다

![](https://raw.githubusercontent.com/yooya200/DDsever-6/main/Tinkers%20Construct/%EC%8B%9C%EC%9E%91/MyFirstTool7.png)

* 우측 하단 Modifiers 에는 도구가 가진 특수 능력을 확인할 수 있다
* 사용한 각 부품의 모든 능력를 합한다
* 각 능력에 마우스를 올리면 설명을 볼 수 있다


# 3. 도구 수리하기
