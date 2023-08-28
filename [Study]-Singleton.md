싱글턴 패턴이란?

싱글턴 패턴은 해당 클래스의 인스턴스가 하나만 만들어지고,
어디서든지 그 인스턴스에 접근할 수 있도록 하기 위한 패턴

의문..

### 그냥 전역변수를 사용하면 되지않나?

### 전역변수가 싱글턴보다 나쁜 이유?



자바의 전역변수는 기본적으로 객체에 대한 정적 레퍼런스.
전역 변수를 이런 식으로 사용하는 데는 몇 가지 단점이 존재

1. **게으른 인스턴스를 생성할 수 없음**
2. **처음부터 끝까지 인스턴스를 가지고 있어야 함**



위의 2가지 외 못지 않게 중요한 이유

싱글턴 패턴을 사용하는 이유
1. **클래스의 인스턴스가 하나만 있을 수 있도록 함.**
2. **전역적인 접근을 제공하기 위해서 사용**

전역 변수를 사용하면 두 번째 목표는 달성 가능하지만, 첫 번째 목표는 달성 불가능



```
💡 전역 변수를 사용하다 보면 간단한 객체에 대한 전역 레퍼런스를 자꾸 만들게 되면서   
네임스페이스를 지저분하게 만드는 경항이 생기게 됨.  
물론 싱글턴도 남용될 수 있긴 하지만,   
네임스페이스가 지저분해지게 되는 것을 부추기는 정도까지는 아니다.
```


## 싱글턴 패턴의 기본적인 3가지 방식
```Kotlin
public class Singleton1 {
    private final String TAG = "Singleton1";
    private static Singleton1 singletonInstance;

    private Singleton1(){}

    public static Singleton1 getInstance(){
        if(singletonInstance == null){
            singletonInstance = new Singleton1();
        }
        return singletonInstance;
    }

    public void fill(){
        Log.d(TAG, "fill");
    }

} 
```
멀티 스레딩으로 해당 getInstance 를 호출했을경우 2가지의 인스턴스가 생성될 수 있음.

## 2. 멀티 스레딩 문제를 해결하는 첫번째 방법
```kotlin
public class Singleton2 {
    private final String TAG = "Singleton2";
    private static Singleton2 singletonInstance;

    private Singleton2(){}

    public static synchronized Singleton2 getInstance(){
        if(singletonInstance == null){
            singletonInstance = new Singleton2();
        }
        return singletonInstance;
    }

    public void fill(){
        Log.d(TAG, "fill");
    }

}
```
장점 : synchronized 를 사용하였기에 하나의 스레드에서 해당 메소드 사용을 끝내기 전까지 다른 스레드는 기다려 함.   
**즉, 두 스레드가 이 메소드를 동시에 실행시키는 일을 방지**

단점 : 처음 호출되서 인스턴스를 생성할 때를 제외하고는 동기화가 필요하지 않음.   
인스턴스 대입 이후에도 메소드를 동기화 상태로 유지한다면 불필요한 오버헤드만 증가


## 3. 멀티 스레딩 문제를 해결하는 두번째 방법
```kotlin
public class Singleton4 {
    private final String TAG = "Singleton4";
    private static Singleton4 singletonInstance = new Singleton4();

    private Singleton4(){}

    public static Singleton4 getInstance(){
        return singletonInstance;
    }

    public void fill(){
        Log.d(TAG, "fill");
    }

}
```
해당 인스턴스를 반드시 생성하고 사용할 것 이라는것을 안다는 가정하에,   
애플리케이션 시작 시 인스턴스를 처음부터 생성해버리는 방식


## 4. 멀티 스레딩 문제를 해결하는 세번째 방법
```kotlin
public class Singleton3 {
    private final String TAG = "Singleton3";
    private volatile static Singleton3 singletonInstance;

    private Singleton3(){}

    public static Singleton3 getInstance(){
        if(singletonInstance == null){ // 처음에만 동기화 진행
            synchronized (Singleton3.class){
                if(singletonInstance == null){
                    singletonInstance = new Singleton3();
                }
            }
        }
        return singletonInstance;
    }

    public void fill(){
        Log.d(TAG, "fill");
    }

}
```
DCL(Double-checking Locking) 을 사용하여  getInstance에서 동기화되는 부분을 줄이는 방식   
일단 인스턴스가 생성되어 있는지 확인한 다음, 생성되어 있지 않았을 때만 동기화를 할 수 있다.

```
💡 Java volatile이란?
- `volatile` keyword는 Java 변수를 Main Memory에 저장하겠다라는 것을 명시
- 매번 변수의 값을 Read할 때마다 CPU cache에 저장된 값이 아닌 Main Memory에서 읽는 것
- 또한 변수의 값을 Write할 때마다 Main Memory에 까지 작성

```

### 왜(Why) 필요?
![Why](https://nesoy.github.io/assets/posts/20180609/1.png)

- `volatile` 변수를 사용하고 있지 않는 MultiThread 어플리케이션에서는 Task를 수행하는 동안 `성능 향상`을 위해 Main Memory에서 읽은 변수 값을 CPU Cache에 저장
- 만약에 Multi Thread환경에서 `Thread가 변수 값을 읽어올 때` 각각의 CPU Cache에 저장된 값이 다르기 때문에 `변수 값 불일치 문제`가 발생

