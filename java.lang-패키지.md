# java.lang 패키지

***

 1. java.lang 패키지의 클래스 계층 구조를 이해하고, Object클래스 및 Wrapper 클래스의 특징과 메소드들을 설명할 수 있다.
 2. String 클래스와 StringBuffer 클래스의 특징을 이해하여 각 특성에 맞게 메서드를 활용할 수 있다.

## java.lang 패키지
#### java.lang 패키지 개요
-> 가장 기본이 되는 필수 클래스들과 인터페이스들이 포함된 패키지

클래스 구현 시 다른 패키지에 있는 클래스를 이용할 경우, 반드시 import 구문을 사용해서 포함시켜야 함

java.lang 패키지의 클래스나 인터페이스들을 import 구문 없이 사용할 수 있도록 함

1. Object : java.lang 패키지 내의 최상위 클래스
-->
2. String : 변하지 않는 문자열을 다룰 때 사용
2. StringBuffer : 내용이 계속 변하는 문자열을 다룰 때 사용
2. Boolean
2. Character

2. Number
-->
3. Byte
3. Short
3. Integer
3. Long
3. Float
3. Double

### Object 클래스 소개
 - java.lang.Object 클래스
자바 API의 모든 클래스와 사용자가 정의한 모든 클래스의 최상위 클래스
모든 자바 클래스들은 Object 클래스로부터 상속받는다는 의미임
Object 클래스의 상속은 소스 상에 명시하지 않아도 자동으로 이루어짐

```
public class HelloWorld {
  main{
     sysout("Hello, Java");
  }
}
```
--도스 창에서 HelloWorld.java 파일을 컴파일 한 후 javap 명령어 실행-->
```
$>javac HelloWorld.java
Compiled from "HelloWorld.java"
public class HelloWorld extends java.lang.Object {
  public HelloWorld();
  public static void main(java.lang.String[]);
}
```
Object 클래스는 클래스 정의 시 클래스 선언부에 명시적으로 extends java.lang.Object를 지정하지 않아도 자동으로 상속받게 됨.
-> 자바의 모든 클래스는 부모인 Object 클래스의 모든 변수와 메서드를 상속 받아 사용 가능함

### Object 클래스 소개
 - boolean equals(Object obj) : 두 개의 객체가 같은지 비교하여 같으면 true를, 같지 않으면 false를 반환함
 - String toString() : 현재 객체의 문자열을 반환함
 - protected Object clone() : 객체를 복사함
 - protected void finalize() : 가비지 컬렉션 직전에 객체의 리소스를 정리할 때 호출함
 - Class getClass() : 객체의 클래스형을 반환함
 - int hashCode() : 객체의 코드 값을 반환함
 - void notify() : wait된 Thread 실행을 제개할 때 호출함
 - void notifyAll() : wait된 모든 Thread 실행을 재개할 때 호출함
 - void wait() : Thread를 일시적으로 중지할 때 호출함
 - void wait(long timeout) : 주어진 시간만큼 Thread를 일시적으로 중지할 때 호출함
 - void wait(long timeout, int nanos) : 주어진 시간만큼 Thread를 일시적으로 중지할 때 호출함

### equals() 메서드
== 연산자는 자바에서 값을 비교하기 위해서 사용하는 연산자

 - 기본형
변수가 값 자체를 가지기 때문에 값을 비교할 수 있음

 - 참조형
메모리의 다른 위치에 생성된 객체의 주소 값이 객체 참조 변수에 저장됨
객체의 내용을 비교하는 것이 아니라 주소 값이 같은지 여부를 비교함

Object 클래스가 제공하는 equals() 메서드는 비교 대상이 되는 두 개의 주소 값을 비교하는 것이 아니라 객체의 내용을 비교할 때 사용함

== : 객체의 주소값 비교
equals : 객체의 내용 비교

Object 클래스가 제공하는 equals() 메서드는 객체의 주소 값을 비교하는 '=='연산자와 동일하게 동작함

```
public boolean equals(Object obj){
return (this == obj);
}
```
Object 클래스를 상속한 모든 자식 클래스에서 equals() 메서드를 Overriding 하지 않으면 Object로부터 상속된 메서드를 사용함

특정 클래스로부터 생성된 객체들의 내용을 비교하는 로직을 개발하기 위해서는 모든 클래스에 equals() 메서드를 적절하게 Overriding 해야 함

### toString() 메서드
수시로 변하는 객체의 변수 값들을 화면에 간단하게 출력하고자 할 때 사용함
객체의 클래스 타입 이름과 이 객체의 코드 값을 16진수 문자열로 리턴하도록 구현함
```
public String toString(){
return getClass().getName() + "@"+Integer.toHexString(hashCode());
}
```
Object 클래스로부터 상속받은 메서드를 그대로 이용하면 의도했던 객체의 상태를 확인할 수 없음
-> toString() 메서드는 Object를 상속한 자식 클래스에서 적절하게 Overriding 하여 사용해야 함

sysout 메서드 호출 시 자동으로 호출되기 때문에 생략 가능함



