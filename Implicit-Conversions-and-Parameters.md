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

명확한 부분을 제외하고, 변하는 부분만 남기면 아래와 같이 변경 가능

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

( type 오류가 발생하면, 암시적 변환이 존재하는지 확인 후 수행 )



## 21.2 암시 규칙 
#### Implicit conversion 규칙
1. 표시규칙 : implicit로 표시한 정의만 검토 대상이다.
 *  implicit은 변수, 함수, 객체 정의 등에도 사용가능하다.

2. 스코프 규칙 : 삽입할 implicit 변환은 스코프 내에 단일 식별자로만 존재하거나, 변환의 결과나 원래 타입과 연관이 있어야 한다.
 * 스칼라 컴파일러는 동일 scope안에 있는 implicit conversion만을 고려한다.

3. 한 번에 하나만 규칙 : 오직 하나의 암시적 선언만 사용한다.
 * x + y는 convert1(convert2(x)) + y로 변환되지 않는다.
 * 컴파일러는 이미 다른 implicit을 적용하고 있는 도중에 추가적으로 implicit conversion을 추가하지 않는다.

4. 명시성 우선 규칙 : 코드가 그 상태 그대로 타입 검사를 통과한다면 암시를 통한 변환을 시도하지 않는다.

## 21.3 예상 타입으로의 암시적 변환
스칼라에서는 type 시스템이 이를 처리하는 것이 아니다. 그냥 implicit conversion으로 처리한다

## 21.4 호출 대상 객체 변환

## 21.5 암시적 파라미터 

## 21.6 뷰 바운드

## 21.7 여러 변환을 사용하는 경우
 * 2.7 이전: implicit conversion 적용 대상이 여러 개일 경우 ambiguity 예외 발생
 * 2.8 이후: 보다 가까운/구체적인 변환을 선택하여 적용