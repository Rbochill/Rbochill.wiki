한 일(✅), 진행 중 이슈 사항(🚨)

<br/>

❗️**잠깐**❗️모두 완료 하셨나요?😉
- **프로젝트 백로그** 작성 
- 이슈 **close**


### 공통🤝
- Merge 이슈 해결
- 배포
- 리드미 작성
- 발표 자료 준비

<br/>

### 신승민🐧
-  할 일
- ✅ 한 일
- 🚨 왜 작동을 안할까..
- 🎤 프로젝트를 마치며.. <br/>
- 🧑🏻‍💻 코드 리뷰
<br>
⭐️ 구현한 기능<br>
<br/>

### 김다인🐻‍❄️
- 리드미 작성
🎤 프로젝트를 마치며.. <br/>
어려웠지만 함께했기에 무사히 완주할 수 있었습니다. 기능 구현에 좌절 할때마다 다 왔다고 할 수 있다고 독려해준 동료들 덕분에 포기하지 않고 무사히 마쳤습니다. 제한 시간 내에 원하던 기능을 모두 구현할 수는 없었지만 후회없이 마무리 할 수 있었습니다. 한 달 같은 일주일을 함께 해준 조원들에게 감사합니다.<br/>
- 👩🏻‍💻 코드 리뷰
<br>
⭐️ 구현한 기능
<br>

### 신동혁🐳
-  할 일
- ✅ 한 일
- 🚨 왜 작동을 안할까..
🎤 프로젝트를 마치며.. <br/>
- 🧑🏻‍💻 코드 리뷰
<br>
⭐️ 구현한 기능
<br/>

### 정소희🐼
-  할 일
- ✅ 한 일
- 🚨 왜 작동을 안할까..
🎤 프로젝트를 마치며.. <br/>
완전한 기능을 구현한건 아니지만 html,css 프로젝트 때와는 달리 동적인 웹 페이지를 만들 수 있어서 프론트엔드 개발에 한걸음 더 다가가는 계기가 되었다고 생각합니다. 많이 부족하지만 경험을 쌓아 한 몫을 제대로 해내고 싶습니다. 팀원들 덕분에 힘을 내서 무사히 마칠 수 있었습니다. 감사합니다.
- 👩🏻‍💻 코드 리뷰 <br><br>
[로그인] <br>
1. async, await을 이용하여 유저의 정보를 서버로부터 수신<br>
2. 사용자가 입력한 데이터와 서버에서 가져온 id, password를 1차 비교<br>
3. 로컬 스토리지의 unique id와 서버의 unique id를 2차로 비교하고 로그인<br>
```js
async function handleLogin(e) {
	const {localStorage: storage} = globalThis;
	e.preventDefault();

	let response = await fetch('http://localhost:3000/users');
	let users = await response.json();

	const usersInform = users.find((item) => {
		return item.userId === inputId.value;
	});

// ...
		if (id === getUserId && pw === getUserPw) {
			const localUniqueId = storage.getItem('uniqueId');
			if (usersInform.uniqueId === localUniqueId) {
				window.location.href = '/index.html';

```
<br>



[회원가입]<br>
회원가입 기능<br>
1. 아이디, 비밀번호, 이메일 : 정규식으로 입력 양식을 구성함<br>
2. 휴대폰, 생년월일 : replace, slice 메서드로 숫자만 입력 되도록 하고 글자 수를 제한함<br>
``` js
function handlePhone(event) {
	this.value = this.value.replace(/[^0-9.]/g, '');
	const maxLength = 11;
	const input = event.target;
	const value = input.value;

	if (value.length > maxLength) {
		input.value = value.slice(0, maxLength);
	}
}
```
가입하기<br>
1. 비교 연산자로 필수 항목이 모두 입력되었는지 확인
2. 랜덤 함수로 unique id를 생성
3. setItem 메서드로 로컬 스토리지에 저장
4. async, await을 이용하여 유저의 정보를 서버에 전송
```js
const uniqueId = Math.random().toString(36).substring(2, 11);

		storage.setItem('userId', inputIdValue);
		storage.setItem('password', inputPw1Value);
		storage.setItem('uniqueId', uniqueId);


		tiger.post('http://localhost:3000/users', {
			userId: inputIdValue,
			password: inputPw1Value,
			uniqueId: uniqueId,
		});
```
<br>
⭐️ 구현한 기능<br>
[회원가입 페이지]<br>
1. 아이디 : 잘못된 양식으로 입력 후 중복확인 누르면 거절 당함<br>
2. 비밀번호 : 정해진 양식으로만 입력해야 회원가입이 가능함<br>
3. 이메일 : 잘못된 양식으로 입력 후 중복확인 누르면 거절 당함<br>
4. 휴대폰 : 숫자만 입력 가능, 01 로 시작하지않거나 짧은 숫자를 입력하면 인증번호 받기가 안됨<br>
5. 아이디, 비밀번호, 이름, 이메일, 휴대폰 제대로 입력해야 가입이 됨<br>

[로그인 페이지]<br>
1. 아이디 이상하게 입력하면 거절 당함<br>
2. 이메일 형식으로 입력했어도 정보가 없으면 로그인 안됨<br>