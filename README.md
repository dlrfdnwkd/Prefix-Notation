<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="전위 표기법 변환. 스택을 직접 만들어 식을 바꾸기. Java" width="100%">
</picture>

# 전위 표기법 변환

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

`1+2` 같은 식을 연산자가 앞에 오는 전위 표기식 `+12`로 바꾸는 프로그램입니다. 2018년에 스택을 공부하며 스택부터 직접 만들었습니다.

## 실행

```bash
javac -encoding MS949 *.java
java Main
```

## 구조

| 파일 | 하는 일 |
|---|---|
| `Stack.java` | 연산자를 쌓는 스택 |
| `Prefix.java` | 연산자는 스택에, 숫자는 목록에 모아 다시 합치기 |
| `Main.java` | 식을 입력받아 결과 출력 |

## 알아 둘 점
**연산자의 우선순위와 괄호는 아직 다루지 못합니다.** 연산자가 하나인 식만 바르게 바뀝니다.

| 입력 | 지금 결과 | 맞는 결과 |
|---|---|---|
| `1+2` | `+12` | `+12` |
| `1+2*3` | `*+123` | `+1*23` |
| `(1+2)*3` | `*+123` | `*+123` (우연히 맞음) |

한 글자씩 읽으므로 두 자리 이상의 숫자도 구분하지 못합니다.
