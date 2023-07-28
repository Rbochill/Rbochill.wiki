## 이름 규칙(Naming Rules) - 변수, 함수, 클래스, 메소드 등

### camelCase (카멜 케이스) - html/css/js
* 첫단어는 소문자로 표기하지만, 이어지는 단어의 첫글자는 대문자로 표기하는 방법
* 예) goodPerson, myKakaoCake, iAmDeveloper

## 변수명
* 값이 변하지 않는 변수는 const를, 값이 변하는 변수는 let을 사용하여 선언한다.
* const를 let 보다 위에 선언한다. 
* const는 모든 페이지의 상단에 작성한다.
* let은 사용 시점에 선언 및 할당을 한다.
* var는 절대로 사용하지 않도록 한다.

## 함수명
* 함수명을 작성할 때는 동사+명사 형태로 구성한다.
* ex) getUserInfomation()

## Boolean 타입의 변수명 (return 값)
is 라는 접두사(prefix) 를 사용
* isHuman = True    # 사람인지 아닌지
* isAnimal = False  # 동물인지 아닌지
* isExist = True    # 존재하는지 안하는지
* isFinalData = False  # 마지막 데이터인지 아닌지

## 배열과 객체
* 배열과 객체는 반드시 리터럴로 선언한다.
```js
// Bad
const emptyArr = new Array();
const arr = new Array(1, 2, 3, 4, 5);

// Bad - 객체 생성자 사용
const emptyObj = new Object();
const obj = new Object();

// Good
const emptyArr = [];
const arr = [1, 2, 3, 4, 5];

// Good
const emptyObj = {};
const obj = {
  pro1: 'val1', 
  pro2: 'val2'
};
```

* 배열 복사 시 순환문을 사용하지 않는다. <br>
복잡한 객체를 복사할 때 전개 연산자를 사용하면 좀 더 명확하게 정의할 수 있고 가독성이 좋아진다.
```js
const len = items.length;
let i;

// Bad
for (i = 0; i < len; i++) {
  itemsCopy[i] = items[i];
}

// Good
const itemsCopy = [...items];
```
* 배열의 시작 괄호 안에 요소가 줄 바꿈으로 시작되었다면 끝 괄호 이전에도 일관된 줄 바꿈 해야한다.
```js
// Bad
var a = [1
];

// Good
var c = [1];
var d = [
    1
];
```
* 객체의 프로퍼티가 1개인 경우에만 한 줄 정의를 허용하며, 2개 이상일 경우에는 개행을 강제한다.
* 객체 리터럴 정의 시 콜론 앞은 공백을 허용하지 않으며 콜론 뒤는 항상 공백을 강제한다.
```js
// Bad - 개행
const obj = {foo : 'a', bar : 'b'}

// Good
const obj = {
  foo: 'a',
  bar: 'b'
};
```
* 메서드 문법 사용 시 메서드 사이에 개행을 추가한다.
```js
// Bad
class MyClass {
  foo() {
    //...
  }
  bar() {
    //...
  }
}

// Good
class MyClass {
  foo() {
    //...
  }

  bar() {
    //...
  }
}
```

## 함수
* 화살표 함수의 파라미터가 하나여도 괄호를 표기한다.
* ~~암시적 반환을 최대한 활용한다.~~

## 템플릿 문자열
변수 등을 조합해서 문자열을 생성하는 경우 템플릿 문자열을 이용한다.
```js
// Bad - 일반적인 경우, 홑따옴표를 사용
function sayHi(name) {
  return `How are you name?`;
}

// Good
function sayHi(name) {
  return `How are you, ${name}?`;
}
```

## 블록 구문
* 한 줄짜리 블록일 경우라도 {}를 생략하지 않으며 명확히 줄 바꿈 하여 사용한다.
```js
// Bad
if(condition) doSomething();
// Good
if (condition) {
  ...
}
```
* 키워드와 조건문 사이에 빈칸을 사용한다.
```js
// Bad
if(condition) iterating += 1;

// Good
if (condition) {
  ...
}
```

## 반환하기
* return문 바로 위는 한 칸 비워 놓는다. <br>
다른 명령과 return문이 붙어있으면 가독성이 좋지 않으므로 return문 전에 한 줄 띄운다
```js
// Bad
function getResult() {
  ...
  return someDataInFalse;
}

// Good
function getResult() {
  ...

  return someDataInFalse;
}
```

## 들여쓰기 (indent)
공백 문자 2개
* tab 방식

## 주석 규칙
* 주석은 설명하려는 구문에 맞춰 들여쓰기 한다.
```js
// Bad
function someFunction() {
  ...

// statement에 관한 주석
  statements
}

// Good
function someFunction() {
  ...

  // statement에 관한 주석
  statements
}
```
* 문장 끝에 주석을 작성할 경우, 한 줄 주석을 사용하며 공백을 추가한다.
```js
// Bad
var someValue = data1;//주석 표시 전후 공백

// Bad
var someValue = data1; /* 여러 줄 주석 */

// Good
var someValue = data1; // 주석 표시 전후 공백
```
* 각 의미에 맞는 주석을 아래와 같이 작성한다.
```md
<span style="color: red"//! - help me
//# - 함수
//% - 변수
//  - 메모용도
```
* 여러 줄 주석을 작성할 때도 한 줄 주석을 사용한다.

## 공백
* 키워드, 연산자와 다른 코드 사이에 공백이 있어야 한다.
```js
// Bad
var value;
if(typeof str==='string') {
  value=(a+b);
}

// Good
var value;
if(typeof str === 'string') {
  value = (a + b);
}
```
* 시작 괄호 바로 다음과 끝 괄호 바로 이전에 공백이 있으면 안 된다.
* 콤마 다음에 값이 올 경우 공백이 있어야 한다.
```js
// Bad - 괄호 안에 공백
if ( typeof str === 'string' )

// Bad - 괄호 안 공백
var arr = [ 1, 2, 3, 4 ];

// Good
if (typeof str === 'string') {
  ...
}

// Good
var arr = [1, 2, 3, 4];
```



