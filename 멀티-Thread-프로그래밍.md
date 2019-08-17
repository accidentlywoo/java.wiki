# 멀티 Thread 프로그래밍

***

1. 멀티 Tread의 개념을 이해하고, 멀티 Thread 프로그램을 구현할 수 있다.
2. Thread 객체의 라이프 사이클을 이해하고, 동기화를 통해 Thread의 수행을 제어할 수 있다.

## Thread

 멀티태스킹(Multitasking)이란?
하나의 컴퓨터로 동시에 여러가지 일을 수행하는 것을 말함

우리가 사용하는 대부분의 운영체제는 멀티 프로세스를 토애서 멀티태스킹을 지원함
-> 하나의 CPU를 가지고 있는 시스템에서 실행 시간을 나누어 각 프로세스들이 CPU를 점유함

### 멀티 Thread의 개념
하나의 Thread를 이용하는 프로그램 -> 단일 Thread
여러 개의 Thread를 이용하는 프로그램 -> 멀티 Thread

여러 개의 Thread가 하나의 프로세스 안에서 동시에 수행되는 구조를 가짐

Thread는 프로게스가 점유한 메모리 공간에서 다른 Thread와 병렬적으로 수행됨
-> 여러 개의 프로세스로 수행되는 것에 비해 시스템 자원을 좀더 효율적으로 이용할 수 있음

```
public class SingleThreadTest {
	public static void main(String[] args) {
		System.out.println("싱글 Thread 프로그램 수행...");
		for(int i = 0; i < 10; i++) {
			String threadName = Thread.currentThread().getName();
			System.out.println(threadName + " : " + i);
		}
	}
}
```
싱글 Thread 프로그램은 프로그램이 종료될 때까지 하나의 Thread만 수행되는 프로그램임

### Thread 구성 요소
가상 CPU / 수행 코드 / 처리 데이터

가상 CPU : 1개의 Thread를 수행시키기 위하여 자바 인터프리터에 의해 내부적으로 처리되는 가상 코드를 말함
수행 코드 : Thread가 구현한 기능. 즉 Thread 클래스의 run() 메서드의 코드를 말함
처리 데이터 : Thread가 처리하는 데이터를 말함

### Thread 클래스
java.lang 패키지에는 Thread 기능을 구현하는데 이용되는 Thread라는 클래스가 제공됨

 - Thread 클래스의 생성자
Thread() : 기본 Thread 객체를 생성함
Thread(String name) : 특정 이름을 가진 Thread를 생성함
Thread(Runnable r) : Runnable 인터페이스를 구현한 객체를 이용하여 Thread를 생성함

 - Thread 클래스의 메서드
static void sleep(long msec) throws InterruptedException : msec에 지정된 millisecond 동안 Thread를 대기함
void start() : Thread를 시작하게 함
void join() throws InterruptedException : Thread가 끝날 때까지 대기함
void run() : Thread기능을 실행함
static void yield() : 현재 실행중인 Thread를 잠시 멈추어 다른 Thread가 실행될 여지를 줌

java.lang.Thread
-> Thread가 가질 수 있는 변수와 많은 메서드가 포함되어 있음

Thread 클래스
-> 필요한 기능을 추가해서 간단하게 Thread를 생성할 수 있음

Thread 클래스를 활용해서 Thread프로그램을 작성하는 절차
1. 특정기능을 수행하는 Thread 클래스를 작성함
```
class MyThread extends Thread {
  // Thread의 변수들을 선언한다.
  // run() 메서드를 Overriding 한다.
  public void run(){
    // Thread 기능을 구현한다.
  }
}
```

2. Thread 클래스로부터 객체를 생성하고 생성된 Thread객체를 실행함
```
// Thread 클래스에 대한 객체를 생성한다.
MyThread thread = new MyThread();

// Thread를 실행한다.
thread.start();
```





