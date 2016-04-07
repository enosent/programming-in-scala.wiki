## 21.1 암시적 변환
#### Swing 예제

[ Java ]
```
new JButton().addActionListener(new ActionListener() {
	@Override
	public void actionPerformed(ActionEvent e) {
		System.out.println("pressed!");
	}
});
```
Java 에서는 단일 메소드를 가지는 interface를 inner class로 구현했다.

[ Scala ]
```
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

```	
button.addActionListener(
	(_: ActionEvent) => println("pressed!")
)
```

오류발생 : type mismatch; error: not found: type ActionEvent

해결 :

```
implicit def function2ActionListener(f: ActionEvent => Unit) =
	new ActionListener {
		def actionPerformed(event: ActionEvent) = f(event)
	}

button.addActionListener(
	(_: ActionEvent) => println("pressed!")
)	
```

Java 1.8부터는 함수형 사용이 가능

```
new JButton().addActionListener(listener -> {
	System.out.println("pressed!");
});
```

변환 메소드를 추가로 구현해야하므로 Scala 가 오히려 더 불편해보임. 

#### implicit conversion 이란 ... 

The way this code works is that the compiler first tries to compile it as is, but it sees a type error.
Before giving up, it looks for an implicit conversion that can repair the problem.

( type 오류가 발생하면, 암시적 변환이 존재하는지 확인 후 수행 )



## 21.2 암시 규칙 
#### Implicit conversion 규칙
1. 표시규칙 : implicit로 표시한 정의만 검토 대상이다.

2. 스코프 규칙 : 삽입할 implicit 변환은 스코프 내에 단일 식별자로만 존재하거나, 변환의 결과나 원래 타입과 연관이 있어야 한다.

3. 한 번에 하나만 규칙 : 오직 하나의 암시적 선언만 사용한다.

4. 명시성 우선 규칙 : 코드가 그 상태 그대로 타입 검사를 통과한다면 암시를 통한 변환을 시도하지 않는다.