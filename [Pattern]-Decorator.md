데코레이터 패턴은 객체에 추가적인 사항을 동적으로 첨가하고,   
자식 클래스를 생성하는 것을 통해서 기능을 유연하게 확장할 수 있는 방법을 제공한다.

### **특징 :**

- 데코레이터의 수퍼 클래스는 자신이 장식하고 있는 객체의 수퍼 클래스와 같다.

- 한 객체를 여러 개의 데코레이터로 감쌀 수 있다.

- 데코레이터는 자신이 장식하고 있는 객체에게 어떤 행동을 위임하는 것 외에 원하는 추가적인 작업을 수행할 수 있다.

- 언제든지 객체를 감쌀 수 있기 때문에 실행 중에 필요한 데코레이터를 마음대로 적용할 수 있다.


### 주의사항 :

데코레이터 패턴을 사용하면 자잘한 객체들이 무분별하게 추가될 수 있고, 필요 이상으로 복잡해질 가능성이 있다.

<img src="https://i.imgur.com/AF5ixHx.png" width="500" height="500"/>

### 커피 전문점 예시)

1. 주문 추상 클래스 작성

```java
public abstract class Beverage{
	String description = "제목 없음";

	public String getDescription(){
			return description;
	}

	public abstract double cost();
}
```

2. 첨가물 추상클래스(데코레이터 클래스) 작성
```java
public abstract class CondimentDecorator extends Beverage {
    public abstract String getDescription();
}
```

-- 베이스 코드 작성 완료


3. 실제 음료 구현
```java
public class Espresso extends Beverage {

    public Espresso(){
        description = "에스프레소";
    }

    @Override
    public double cost() {
        return 1.99;
    }
}
//-----

public class Decaf extends Beverage {

    public Decaf(){
        description = "디카페인";
    }

    @Override
    public double cost() {
        return  1.05;
    }
}
//-----

public class DarkRoast extends Beverage {

    public DarkRoast(){
        description = "다크 로스트";
    }

    @Override
    public double cost() {
        return .99;
    }
}
//-----

public class HouseBlend extends Beverage {

    public HouseBlend(){
        description = "하우스 블랜드";
    }

    @Override
    public double cost() {
        return .89;
    }
}
```

4. 구상 데코레이터 구현 (첨가물 구현)
```java
public class Mocha extends CondimentDecorator{
    Beverage beverage; //감싸고자 하는 음료를 저장하기 위한 인스턴스 변수

    public Mocha (Beverage beverage){
        this.beverage = beverage; //객체 생성자
    }

    @Override
    public String getDescription() {
        return beverage.getDescription() + ", 모카";
    }

    @Override
    public double cost() {
        return .20 + beverage.cost();
    }
}
//-----

public class Soy extends CondimentDecorator{
    Beverage beverage;

    public Soy(Beverage beverage){
        this.beverage = beverage;
    }

    @Override
    public String getDescription() {
        return beverage.getDescription() + ", 두유";
    }

    @Override
    public double cost() {
        return .15 + beverage.cost();
    }
}
//-----

public class SteamMilk extends CondimentDecorator{
    Beverage beverage;

    public SteamMilk(Beverage beverage){
        this.beverage = beverage;
    }

    @Override
    public String getDescription() {
        return beverage.getDescription() + ", 스팀 밀크";
    }

    @Override
    public double cost() {
        return .10 + beverage.cost();
    }
}
//-----

public class Whip extends CondimentDecorator{
    Beverage beverage;

    public Whip(Beverage beverage){
        this.beverage = beverage;
    }

    @Override
    public String getDescription() {
        return beverage.getDescription() + ", 휘핑 크림";
    }

    @Override
    public double cost() {
        return .10 + beverage.cost();
    }
}
```


5. 주문 진행
```java
    // 에스프레소 1잔에 모카 2번, 휘핑 1번 추가
        Beverage beverage1 = new Espresso();
        beverage1 = new Mocha(beverage1);
        beverage1 = new Mocha(beverage1);
        beverage1 = new Whip(beverage1);

        Log.d("메뉴 확인", beverage1.getDescription());
        Log.d("가격 확인", "$" + beverage1.cost());


    // 하우스블랜드 1잔에 두유 1번, 모카 1번, 휘핑 1번 추가
        Beverage beverage2 = new HouseBlend();
        beverage2 = new Soy(beverage2);
        beverage2 = new Mocha(beverage2);
        beverage2 = new Whip(beverage2);

        Log.d("메뉴 확인", beverage2.getDescription());
        Log.d("가격 확인", "$" + beverage2.cost());
```


6. 결과 확인
```java
2022-11-25 15:43:48.165 9318-9318/ 메뉴 확인: 에스프레소, 모카, 모카, 휘핑 크림
2022-11-25 15:43:48.165 9318-9318/ 가격 확인: $2.49

2022-11-25 15:43:48.166 9318-9318/ 메뉴 확인: 하우스 블랜드, 두유, 모카, 휘핑 크림
2022-11-25 15:43:48.166 9318-9318/ 가격 확인: $1.34
```