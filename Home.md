Welcome to the this_is_java wiki!
# 1. 자바 시작하기

## 1.1 프로그래밍 언어란?

- 프로그래밍 언어

  - 고급 언어 : 사람이 쉽게 이해할 수 있는 언어, 컴파일(compile)과정을 통해 기계어로 변환

  - 저급 언어 : 기계어에 가까운 언어, 어셈블리어가 대표적

    > 기계어(machine language) : 0과 1로 이루어진 이진 코드

<img src="https://i.imgur.com/kaaJFs2.png" style="width: 70%">

- 소스(source) : 프로그래밍 언어로 작성된 내용
- 컴파일러(compiler) : 소스를 기계어로 변환해주는 소프트웨어
- 프로그램(program) : 컴퓨터에서 특정 목적을 수행하기 위해 프로그래밍 언어로 작성된 소스

## 1.2 자바란?

### 1.2.1 자바 소개

- 1995년 제임스 고슬링( James Gosling)에 의해서 탄생
- 썬 마이크로시스템즈(Sun Microsystems)에서 발표
- 오크(Oak)언어에서 시작해서 Java 언어로 발전
- 가전제품에 탑재할 수 있는 프로그램을 개발하기 위한 목적으로 탄생

### 1.2.2 자바의 특징

- 이식성이 높은 언어이다

  - 자바 실행 환경(JRE:Java Runtime Environment)이 설치되어 있는 모든 운영체제에서 실행 가능

  <img src="https://i.imgur.com/ntu9gER.png" style="width:70%">

- 객체 지향 언어이다 -> 유지보수 및 확장성이 뛰어나다

  > 객체 지향 프로그래밍(OOP:Object Oriented Programming) : 객체를 조립하여 전체 프로그램을 만드는 방식

- 함수적 스타일 코딩을 지원한다

- 메모리를 자동으로 관리한다

- 다양한 애플리케이션을 개발할 수 있다

  > Java SE(Standard Edition) - 기본 에디션
  >
  > - 자바 프로그램 개발에 필수적인 도구와 라이브러리 API를 정의

  > Java EE(Enterprise Edition) - 서버용 애플리케이션 개발 에디션
  >
  > -  분산환경(네트워크, 인터넷)에서 서버용 애플리케이션을 개발하기 위한 도구 및 라이브러리 API를 정의

- 멀티 스레드(Multi-Thread)를 쉽게 구현할 수 있다
- 동적 로딩(Dynamic Loading)을 지원한다
- 막강한 오픈소스 라이브러리가 풍부하다

### 1. 2. 3 자바 가상 기계(JVM)

- JVM(Java Virtual Machine)

  : 중간 단계의 바이트 코드인 자바 프로그램을 해석하고 실행할 수 있는 가상의 운영체제