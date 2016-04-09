## 21.1 암시적 변환
#### Swing 예제
```java
new JButton().addActionListener(new ActionListener() {
	@Override
	public void actionPerformed(ActionEvent e) {
		System.out.println("pressed!");
	}
});
```
Java 에서는 단일 메소드를 가지는 interface를 inner class로 구현했다.

```scala
val button = new JButton 

button.addActionListener(
	new ActionListener {
		def actionPerformed(event: ActionEvent) {
			println("pressed!")
		}
	}
)
```

명확한 부분을 제외하고, 변하는 부분만 남기면 아래와 같이 변경 가능. 함수를 인자로 받도록 변경

```scala	
button.addActionListener(
	(_: ActionEvent) => println("pressed!")
)
```

오류발생 : type mismatch; error: not found: type ActionEvent

해결 : implicit를 이용한 암시적 변환 제공

```scala
implicit def function2ActionListener(f: ActionEvent => Unit) =
	new ActionListener {
		def actionPerformed(event: ActionEvent) = f(event)
	}

button.addActionListener(
	(_: ActionEvent) => println("pressed!")
)	
```

Java 1.8부터는 함수형 사용이 가능

```java
new JButton().addActionListener(listener -> {
	System.out.println("pressed!");
});
```

#### implicit conversion 이란 ... 

The way this code works is that the compiler first tries to compile it as is, but it sees a type error.
Before giving up, it looks for an implicit conversion that can repair the problem.

( type 오류가 발생하면, 암시적 변환을 통해 문제를 해결할 수 있는지 확인 후 시도해보고 작동하면 다음 단계를 진행한다. )



## 21.2 암시 규칙 
#### Implicit conversion 규칙
* 표시규칙 : implicit로 표시한 정의만 검토 대상이다.
 *  implicit은 변수, 함수, 객체 정의 등에도 사용가능하다.

* 스코프 규칙 : 삽입할 implicit 변환은 스코프 내에 단일 식별자로만 존재하거나, 변환의 결과나 원래 타입과 연관이 있어야 한다.
 * 스칼라 컴파일러는 스코프 안에 있는 암시적 변환만을 고려한다.

 * Companion object: import 과정이 필요하지 않음
```scala
object Dollar {
  implicit def dollarToEuro(x: Dollar):Euro = new Euro
}

class Dollar { 
  
}
```
```scala
class Euro {  
  def show = println("euro!")
}
```
```scala
	val dollar = new Dollar                   
		//> dollar  : pis.chapter21.Dollar = pis.chapter21.Dollar@b684286
	dollar.show                               
		//> euro!
	
	val euro: Euro = new Dollar
		//> euro  : pis.chapter21.Euro = pis.chapter21.Euro@880ec60
	euro.show
		//> euro!
```
* 한 번에 하나만 규칙 : 오직 하나의 암시적 선언만 사용한다.
 * x + y는 convert1(convert2(x)) + y로 변환되지 않는다.
 * 컴파일러는 이미 다른 implicit을 적용하고 있는 도중에 추가적으로 implicit conversion을 추가하지 않는다.

* 명시성 우선 규칙 : 코드가 그 상태 그대로 타입 검사를 통과한다면 암시를 통한 변환을 시도하지 않는다.


## 21.3 예상 타입으로의 암시적 변환
스칼라에서는 type 시스템이 이를 처리하는 것이 아니다. 그냥 암시적 변환으로 처리한다

scala.Predef : '더 작은' 수 타입을 '터 큰' 것으로 변환하는 암시적 변환이 있음

```scala
implicit def int2double(x: Int): Double = x.toDouble
```

## 21.4 호출 대상 객체 변환
#### 새 타입과 함께 통합하기
<a href="https://gist.github.com/enosent/05082d8002ce8fa512ac4fcf2a78694f" type="_blank">Listing 6.5</a>

```scala
val oneHalf = new Rational(1, 2)
	//> oneHalf  : chapter21.Rational = 1/2
oneHalf + oneHalf
	//> res1: chapter21.Rational = 1/1
oneHalf + 1
	//> res2: chapter21.Rational = 3/2
```	

1 + oneHalf 실행하면 + 메소드가 Rational 타입을 지원하지 않으므로 오류가 발생

error: overloaded method value + with alternatives:   (x: Double)Double <and> ...  cannot be applied to (chapter21.Rational)

```scala
implicit def intToRational(x: Int) = new Rational(x, 1)

1 + oneHalf
	//> res3: chapter21.Rational = 3/2
```
#### 새로운 문법 흉내 내기
```scala
Map(1 -> "one", 2 -> "two", 3 -> "three")
```
-> 는 문법이 아니라 Predef에 정의된 implicit ArrowAssoc이라는 클래스의 메소드

Predef.scala
```scala
implicit final class ArrowAssoc[A](private val self: A) extends AnyVal {
 @inline def -> [B](y: B): Tuple2[A, B] = Tuple2(self, y)
 def →[B](y: B): Tuple2[A, B] = ->(y)
}
```

## 21.5 암시적 파라미터 
컴파일러는 때때로 someCall(a)를 somCall(a)(b), new SomeClass(a)를 new SomeClass(a)(b)로 변환한다.

이렇게 함으로써 빠진 parameter list를 채워서 정상적으로 함수를 호출한다.

예를 들어 만약에 someCall이 마지막 파라미터 리스트를 세개 가지는 데 이를 안쓴다면..컴파일러가 someCall(a)를 someCall(a)(b,c,d)로 변환한다.

(마지막 파라미터 리스트(b,c,d)에 impilcit이 정의되어 있어야 한다.)

```scala
class PreferredPrompt(val preference: String)

object Greeter {
  def greet(name: String)(implicit prompt: PreferredPrompt) {
    println("Welcome, "+ name +". The system is ready.")
    println(prompt.preference)
  }
}

val bobsPrompt = new PreferredPrompt("relax> ") 

Greeter.greet("Bob")(bobsPrompt)                
//> Welcome, Bob. The system is ready.
//| relax>
```
```scala
object JoesPrefs {
  implicit val prompt = new PreferredPrompt("Yes, master> ")
}

import JoesPrefs._
Greeter.greet("Joe")                      
//> Welcome, Joe. The system is ready.
//| Yes, master> 
```

implicit 키워드는 개별 파라미터가 아니라 전체 파라미터 목록을 범위로 한다.

```scala
class PreferredPrompt(val prefernece: String)
class PreferredDrink(val preference: String)
	
object Greeter {
	def greet(name: String)(implicit prompt: PreferredPrompt, drink: PreferredDrink) {
		println("Welcome, " + name + ". The system is ready.")
			
		print("But while you work, ")
		println("why not enjoy a cup of " + drink.preference + "?")
		println(prompt.prefernece)
	}
}
```

```scala
Greeter.greet("Joe")

/*
- could not find implicit value for parameter prompt: pis.chapter21.workspace2.PreferredPrompt
*/
```

```scala
object JoesPrefs {
	implicit val prompt = new PreferredPrompt("Yes, master> ")
	implicit val drink = new PreferredDrink("tea")
}
	
import JoesPrefs._
	
Greeter.greet("Joe")(prompt, drink)
	
Greeter.greet("Joe")    //> Welcome, Joe. The system is ready.
                        //| But while you work, why not enjoy a cup of tea?
                        //| Yes, master>
```

* 파라미터 목록에서 언급한 타입에 대한 추가 정보를 제공하기 위해 암시적 파라미터를 사용하는 예
 * T => Ordered[T] 타입의 암시적 파라미터인 ordered는 T에 대한 추가 정보 제공 

   ( T의 순서를 어떻게 정할 수 있는가 )

```scala
def maxListImpParm[T](elements: List[T])(implicit ordered: T => Ordered[T]): T =
	elements match {
		case List() => throw new IllegalArgumentException("empty list!")
		case List(x) => x
		case x :: rest =>
			val maxRest = maxListImpParm(rest)(ordered)
			if(ordered(x) > maxRest) x
			else maxRest
	}
	//> maxListImpParm: [T](elements: List[T])(implicit ordered: T => Ordered[T])T
```	

#### 암시 파리미터에 대한 스타일 규칙
* 암시적 파라미터의 타입 안에는 역할을 알려주는 이름을 최소한 하나 이상 사용

## 21.6 뷰 바운드

``` scala

case x :: rest =>
	val maxRest = maxListImpParm(rest)(ordered) 
	// maxListImpParm(rest) >> ordered 를 암시적으로 사용
	if(ordered(x) > maxRest) x
	// if(x > maxRest) x >> ordered(x) 를 암시적으로 사용
	else maxRest
```

파라미터 이름을 명시적으로 사용하지 않기 때문에 아무 이름이나 붙일 수 있다.

```scala
def maxListImpParm[T](elements: List[T])(implicit converter: T => Ordered[T]): T = ..

def maxListImpParm[T](elements: List[T])(implicit iceCream: T => Ordered[T]): T = ..
```

이런 패턴이 흔하기 때문에, 스칼라에서는 파라미터 이름을 없애고, 메소드 헤더를 뷰바운드를 사용해 짧게 쓸 수 있도록 허용한다.

```scala
def maxList[T <% Ordered[T]](elements: List[T]): T =
	elements match {
		case List() => throw new IllegalArgumentException("empty list!")
		case List(x) => x
		case x :: rest =>
			val maxRest = maxList(rest)
			if(x > maxRest) x
			else maxRest
	}

	//> maxList: [T](elements: List[T])(implicit evidence$1: T => Ordered[T])T
```
T <% Ordered[T]는 'T를 Ordered[T]로 다룰 수 있는 모든 T 타입을 사용할 수 있다'는 뜻이다.
 * Int는 Ordered[Int]의 서브타입은 아님 ( T <: Ordered[T] 상위 바운드와는 다름 )
 * Int에서 Ordered[Int]로 변환하는 암시적 값이 있는 한, List[Int]를 maxList 에 넘수 있다.

## 21.7 여러 변환을 사용하는 경우
 * 2.7 이전: implicit conversion 적용 대상이 여러 개일 경우 ambiguity 예외 발생
 * 2.8 이후: 보다 가까운/구체적인 변환을 선택하여 적용

## 결론
 * 암시를 너무 자주 사용하면 코드가 이해하기 어려워질 수 있다.
 * 상속, 믹스인, 메소드 오버로드 등 다른 방식으로 시도를 먼저 해보고 해결이 안되고 중복이 많다면 사용을 고려해볼 것