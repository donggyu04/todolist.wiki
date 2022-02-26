# 1. switch 문

switch 문은 일반적으로 특정 값에 대한 조건을 case 별로 분기 처리하기 위해서 많이들 사용함. `if ~ else if ~ else if ~ else` 등으로도 대체하여 사용할 수 있지만, 분기 case가 많아 질수록 코드 가독성도 낮아지고 코드 자체도 깔끔하지 못한 느낌이 많이남.

### 1. 기본적인 switch 문

address 변수 값에 따라  분기 처리된다.

```go
address := "서울"
switch address {
	case "서울":
		fmt.Println("서울")
	case "경기":
		fmt.Println("경기")
	default:
		fmt.Println("수도권 외")
}

// 실행 결과: 서울
```
같은 결과를 가지는 코드를 if 문으로 작성하면 아래와 같다.
```go
if (address == "서울") {
	fmt.Println("서울")
} else if (address == "경기") {
	fmt.Println("경기")
} else {
	fmt.Println("수도권 외")
}

```

### 2. 조건문을 사용한 case 문

조건문(boolean) 을 case에 지정할 수 있다. 표현식 없이 사용하면, if 문을 대체할 수 있음

```go
number := 100
switch {
case number < 0:
	fmt.Println("음수 입니다")
case number > 0:
	fmt.Println("양수 입니다")
default:
	fmt.Println("0 입니다")
}

// 실행 결과: 양수 입니다

```

### 3. Type에 따른 분기

타입에 따라 분기할 수 있도록 처리 가능

```go
var name interface{} = "Jone"
switch name.(type) {
case bool:
	fmt.Println("bool 타입 입니다")
case int:
	fmt.Println("int 타입 입니다")
case string:
	fmt.Println("string 타입 입니다")
default:
	fmt.Println("기타 타입 입니다")
}

// 실행 결과: string 타입 입니다
```

### 4. 마무리

프로그래밍 언어를 1개이상 익힌 분들은 익숙한 구문이라 기본적인 쓰임새 및 동작에 대해선 쉽게 이해가 될 것 같다. go lang의 switch문을 사용하면서 자바의 switch 문과 비교를 하면 아래의 차이가 있는 것 같아 이 부분에 대한 차이를 인식하고 사용하면 될듯?

1. `break` 구문이 필요없다.
    - 자바의 경우 `break` 해주지 않으면 해당 조건 아래에 있는 `case` 구문도 실행이 되는데 go 는 `break` 없이도 해당하는 조건의 로직 블록만 실행됨.
    - [자바도 14에 추가된 개선된 switch](https://docs.oracle.com/en/java/javase/15/language/switch-expressions.html) 부터는 break 문 생략 가능
2. boolean 값을 case에 사용할 수 있다
    -  자바는 값에 대한 case 만 처리할 수 있는 반면 go는 조건(boolean)에 따라 분기가 가능하기 때문에 if문을 완전 대체할 수도 있을듯?
    - 조건에 정규표현식 등 사용 가능
3. 타입에 따른 분기 가능
4.  콤마 `,`로 multi case 를 표현가능. (자바 14의 개선된 switch 에서는 가능)
