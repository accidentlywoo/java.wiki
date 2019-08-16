# java.io

1. java.io 패키지의 구조와 바이트 스트립의 특징을 이해하고 설명할 수 있다.
2. 표준 입출력과 파일 입출력의 개념을 이애하고 구현할 수 있다.

***

## 입출력 개요 및 입출력 API
### 입출력 스트림의 개념
입출력 프로그래밍

필요 정보 --입력--> 자바 프로그램
수행 결과 --출력--> 출력 장치

입출력 기능 (I/O) 구현

입축력 스트림 : 다양한 경로의 입출력을 구현하는 일관된 방식 제공
다양한 입출력 장치들 : 메모리, 파일, 네티워크 등

Stream : 순서가 있는 일련의 데이터

Source : 키보드, 파일, 네트워크 등의 데이터의 근원지
--data(input Stream)--> : 근원지에서 흘러 들어오는 데이터
Read) Program
Write)--data(Output Stream)--> : 목적지로 흘러가는 데이터
Destination : 모니터, 파일, 네티워크 등의 데이터의 목적지

### 입출력 스트립의 특징
 1. 순차적인 데이터의 흐름으로 데이터의 무작위적인 접근이 불가능함
 2. 단방향의 흐름으로 입력 스트림과 출력 스트림이 따로 존재함
 3. 모든 데이터의 입출력이 근원지, 목적지의 형태와 관계없이 일정한 형태로 전송됨
-> 동일한 방법으로 프로그램이 작성될 수 있는 유연한 구조의 API를 가짐

자바는 입출력을 위해 스트림을 생성하고 다루는 클래스들을 java.io패키지를 통해 제공하고 있음

### java.io패키지
자바로 입출력 기능을 구현하는 프로그램을 개발하는 데 필요한 다양한 클래스를 포함함

File 클래스 : 파일이나 폴더를 다루는데 이용됨

RandomAccessFile 클래스 : 파일에 무작위적인 접근을 가능하게 함

스트림 클래스 : 입출력 스트림을 가능하게 함

### 스트림 클래스의 계층 구조
1. Input Stream
2. FileInputStream
2. PipedInputStream

2. FilterInputStream
3. LineNumberInputStream
3. DataInputStream
3. BufferedInputStream
3. PushbackInputStream

2. ByteArrayInputStream
2. SequenceInputStream
2. StringBufferInputStream
2. ObjectInputStream

***

1. Output Stream
2. FilOutputStream
2. PipOutputStream

2. FilterOutputStream
3. DataOutputStream
3. BufferedOutputStream
3. PushbackOutputStream

2. ByteArrayOutputStream
2. ObjectOutputStream

***

1. Reader

2. BufferReader
3. LineNumberReader

2.CharArrayReader

2. InputStreamReader
3. FileReader

2. FilterReader
3. PushbackReader

2. PipedReader
2. StringReader

***

1. Writer
2. BufferWriter
2.CharArrayWriter

2. OutputStreamWriter
3. FileWriter

2. FilterWriter
2. PipedWriter
2. StringWriter
2. PrintWriter

### 스트림 클래스의 분류
 - 입출력 단위에 의한 분류
바이트 단위의 입출력 클래스
캐릭터 단위의 입출력 클래스

 - 데이터 이동 통로에 의한 분류
1차 스트림 클래스 : 데이터가 이동하는 통로를 직접 만드는 클래스
2차 스트림 클래스 : 이미 만들어져 있는 통로에 새로운 기능을 더하는 클래스

바이트 단위와 캐릭터 단위는 서로 호환하지 않는 것을 원칙으로 함

 - 바이트 단위의 입출력
Data Source/Dest(byte stream)
--InputStream-->
<--OutputStream--
Java Internal(byte, byte[])

 - 캐릭터 단위의 입출력
Data Source/Dest(byte stream)
--Reader-->
<--Writer--
Java Internal(char, char[],String)

### java.io
 - 바이트 입출력
InputStream / OutputStream

 - 캐릭터 입출력
Reader / Writer

### File 클래스
입출력 프로그램의 기본인 파일과 관련된 데이터의 입출력
-> 파일을 제어하기 위한 File 클래스 제공

File클래스로 파일과 디렉토리를 모두 표현하고 관리할 수 있음
- 파일이 실제로 존재하는 지 알 수 있음
- 파일 복사 기능
- 파일의 이름 변경 가능
-> 파일에 관련된 작업을 처리할 수 있음

File 클래스 자체에서는 파일의 데이터를 입출력하기 위한 메서드는 제공하지 않음
-> 데이터의 입출력은 스트림 클래스를 기반으로 수행

File 클래스로부터 생성된 객체는 변경할 수 없음
-> File 객체에 의해 표현되는 추상 경로명은 절대로 변하지 않음

### File 클래스
 - File 클래스의 생성자
File(File parent, String child) : parent폴더의 child라는 파일에 대한 File객체를 생성함
File(String parent) : parent에 해당되는 파일의 File 객체를 생성함
File(String parent, String child) : parent 폴더의 child라는 파일에 대한 File 객체를 생성함

 - 파일 클래스로부터 객체를 생성하는 일반적인 방법

C:\Program Files 디렉토리에 해당하는 파일 객체 생성
- File file = new File("C:\Program Files");

현재 작업 디렉토리에 해당하는 파일 객체 생성. '.'은 현재 작업 디렉토리를 의미함
- File file = new File(".");

현재 작업 디렉토리 밑에 위치한 파일에 대한 파일 객체 생성
- File file = new File("/system.log");

 - File 클래스 메서드
boolean delete() : 파일이나 폴더를 삭제함(단, 폴더가 비어있지 않으면 삭제할 수 없음)
boolean exists() : 파일의 존재 여부를 리턴함
String getAbsolutePath() : 파일의 절대 경로를 문자열로 넘겨줌
String getName() : 파일이나 폴더의 이름을 넘겨줌
boolean isDirectory() : 폴더인지 여부를 리턴함

## 바이트 스트림
### 바이트 스트림 개요
1. 스트림 클래스 : 입출력하는 데이터의 기본 단위 기준
2. 바이트 스트림 : 8비트의 바이트를 읽고 쓰기 위한 스트림
2. 문자 스트림 : 16비트 문자나 문자열들을 읽고 쓰기 위한 스트림

모두 바이트 단위로 입출력을 수행한다는 공통적인 특징과 함께 각 클래스들만의 고유한 기능을 가짐

어떤 클래스는 입출력 장치를 대상으로 직접 입출력을 하는 반면, 다른 클래스를 대상으로 입출력을 하는 클래스도 존재함

Java : 두개 이상의 클래스를 연결한 입출력 스트림을 생성하서 입출력을 하는 경우가 매우 일반적임
```
try {
  FileOutputStream output = new FileOutputStream("message.txt");
  BufferedOutputStream buffOutput = new BufferedOutputStream(output);
  buffOutput("Message Output..");
}catch(IOException e) {
  e.printStackTrace();
}
```

### InputStream
바이트 단위 입력 스트림의 최상위 클래스로 추상 클래스로 정의되어 있기 떄문에 스스로 객체화 될 수 없음
->
InputStream을 상속한 자식 클래스는 InputStream 클래스에 존재하는 모든 추상 메서드를 적절하게 Overriding 해야함

InputStream 클래스를 상속한 자식 클래스의 객체를 생성하여 입력 관련 로직을 구현할 수 있음

 - InputStream 클래스의 주요 메서드
*void close() throws IOException : 입력 스트림을 닫음
*int read() throws IOException : 입력 스트림에서 한 바이트를 읽어서 int 값으로 반환함
*int read(byte buf[]) throws IOException : 입력 스트림에서 buff[] 크기만큼을 읽어 buf에 저장하고 읽은 바이트 수를 반환함




