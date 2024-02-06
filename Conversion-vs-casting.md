Go언어에선 명시적 형변환 만을 허용합니다.

예를들어

```golang
var a float64 
var b float32
a = b
```
위와 같은 암시적 형변환의 코드는 동작하지 않습니다. 이 코드를 정상화하려면 아래와 같이 명시적 형변환기법을 사용해야만 합니다.

```golang
var a float64 
var b float32
a = float64(b)
```

Go 언어의 철학으로 개발자가 모든것을 명시적으로 작성하도록 하였습니다. 이러한 철학은 특정 변수를 할당할 때(var, const를 통해할당) 변수의 타입을 지정해야만한다는 특성을 가지게 됩니
다.
Go언어는 이를 통해 코드를 더 안전하고 예측 가능하며, 유지보수가 쉽도록 돕게 됩니다.

이러한 예를 통해서 Conversion과 Casting의 차이점을 생각해보면,

Go 언어에서는 타입 변환(type conversion)이라는 용어를 사용하며, 이는 개발자가 명시적으로 타입을 변환해야 한다는 것을 강조합니다. 
이는 다른 언어에서 볼 수 있는 타입 캐스팅(type casting)과 구별됩니다. 타입 캐스팅과 타입 변환 사이의 주된 차이점은 변환의 명시성과 안전성에 있습니다.

## 타입 변환(Type Conversion)
### 명시적 변환
- Go에서 타입 변환은 개발자가 명시적으로 수행해야 합니다. 이는 개발자가 타입 사이의 변환을 의도했음을 분명히 하며, 이로 인해 코드의 명확성과 안전성이 향상됩니다.
### 안전성
- 타입 변환은 코드의 안전성을 높입니다. 컴파일러가 타입 오류를 쉽게 감지할 수 있게 하며, 잠재적인 런타임 오류를 줄입니다.

## 타입 캐스팅(Type Casting)
### 암시적 변환
- 일부 언어에서 타입 캐스팅은 암시적으로 발생할 수 있습니다. 즉, 컴파일러가 자동으로 한 타입에서 다른 타입으로 변환을 시도합니다.
### 위험성
- 암시적 타입 캐스팅은 코드의 가독성을 저하시킬 수 있으며, 예기치 않은 런타임 오류의 원인이 될 수 있습니다.

타입 캐스팅의 대표적인 예로 , JavaScript 코드를 볼 수 있습니다.
```js
let a = "10";
let b = 5;
console.log(a + b); // "105"
```
위 코드의 a와. b 변수는 서로다른 타입을 가집니다.
- a : string
- b : int

그러나 a와 b는 + 연산자로 합쳐서 출력이 가능하며, 이것이 암시적 변환, 타입 캐스팅의 대표적인 예라 볼 수 있으며, Go 언어는 이러한 상황을 미연에 방지하여 명시적 형 변환 , 타입 변환으로 유지보수 및 가독성을 높히게 됩니다.


### Conversion vs casting 관련 웃긴 글
Casting is a way of telling the compiler "Object X is really Type Y, go ahead and treat it as such."

Conversion is saying "I know Object X isn't Type Y, but there exists a way of creating a new Object from X of Type Y, go ahead and do it."
- by stackoverflow
  - https://stackoverflow.com/questions/3166840/what-is-the-difference-between-casting-and-conversion

