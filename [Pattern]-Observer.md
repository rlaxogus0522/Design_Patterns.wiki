**Observer (옵저버) 는 '관측자' 혹은 '감시자'** 라는 뜻.

말 그대로 **무언가를 감시하는 역할**을 한다는 뜻이다.

프로그래밍에서 **Observer 패턴**이라고 한다면 

**어떤 '이벤트' 가 일어나는 것을 감시하는 패턴**을 의미한다.

### **안드로이드**를 예로 들어 설명하자면 아래와 같은 것들이 **이벤트가 발생한 순간**이라고 할 수 있다.

1. 사용자가 **키보드를 눌렀을 때**
2. 사용자가 **어떤 버튼을 터치했을 때**
3. 호출한 **API의 응답 데이터가 수신**됐을 때


Kotlin Interface를 통한 **옵저버 패턴 구현**

1) 리스너 인터페이스 만들기
```kotlin
interface EventListener {
   fun onEvent(data : String)
}
```

2) 이벤트 발생 만들기
```kotlin
class ApiReceiver(var listener : EventListener) {
  fun receiver(data : String) {
        listener.onEvent(data)
  } 
}
```

3) 이벤트를 수신 만들기
```kotlin
private fun start() {
  val api = ApiReceiver(object : EventListener{
     override fun onEvent(data : String) {
       Toast.makeText(this@MainActivity, data, Toast.LENGTH_SHORT).show()
     }
   })
   api.receiver("Test")
}
```