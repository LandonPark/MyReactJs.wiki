# React Redux DOCUMENTATION 변역 및 STUDY.md

---
이 Gist Page 를 통해 [React Reduxt DOCUMENTATION](http://redux.js.org/) 을 번역하고, 공부하려고 합니다.

번역과정은 모든 문서 내용을 그대로 번역한다기 보다는 개인적인 공부에 필요한 내용을 정리하는 방식으로 진행 할 것 입니다. 

또한, 각 페이지의 끝부분에는 개인적으로 정리한 내용을 덧붙이도록 하겠습니다. FeedBack 을 주면 감사..^^

저와 같이 Redux 의 어려움을 느낀 사람들에게 도움이 될 수 있다면 좋겠습니다. 

---

**_[Redux Page - 1. Read Me](http://redux.js.org/)_**

*	Redux 는 예측이 가능한 Javascript App 을 위해 만들어진 state container 이다. 
*	Redux 는 당신이 끊임없이 동작하는 App 을 작성할 수 있도록 해준다.
*	Redux 는 다양한 환경(client, server, native) 에서 동작하고 쉽게 Test 할 수 있다.
*	Redux 는 Time Traveling Debugger(ex. [redux-devtools](https://github.com/gaearon/redux-devtools)) 와 결합된 Live Code Editing 과 같은 훌륭한 개발경험을 제공한다.
*	App 의 전체 state는 단일 store 내부에 object tree 안에 저장된다.
*	그 state tree 를 변경시키는 유일한 방법은 무슨 일이 벌어질지를 설명해주는 객체인 ‘action’을 불러오는 것이다.

* 아래 코드를 보자.

```javascript

import { createStore } from ‘redux’;

// reducer 라는 건 (state, action) => state signature. 로 설명되는 pure function 이다.
// reducer 는 어떻게 action 이 state 를 next state 로 변경시키는지를 설명해준다.

// 그 state 의 형태는 너한테 달려있다. 즉, state 는 primitive, array, object, 또는 심지어
// Immutable.js 데이터구조 가 될 수도 있다. 중요한 것은 당신은 state object 를 변경하면 안되고, 
// 만일 state 가 변경되었다면, 그저 새로운 object를 리턴해야 한다는 것이다. 

// 이번 예시에서, 우리는 switch 문과 string 을 사용하였지만, 만일 너의 프로젝트에 적합하다면, // 너는 다양한 변경을 만들어내는 function maps 와 같은 helper 를 사용할 수 있다. 

function counter(state=0, action) {
	switch (action.type) {
		case ‘INCREMENT’:
			return state+1;
		case ‘DECREMENT’:
			return state-1;
		default:
			return state;
}
}

// 당신의 앱의 state 를 담고있는 Redux store 를 만들어라.
// 그것의 API 는 { subscribe, dispatch, getState } 이다.

let store = createStore(counter);

// 당신은 state 변화에 따라서 UI 를 업데이트 시키는 subscribe() 를 사용할 수 있다.
// 보통, 당신은 subscribe() 와 같은 함수를 곧바로 사용하기보다는 view binding library (React 
// Redux) 를 사용한다. 그러나 localStorage 에 현재의 state 를 저장시키는게 손쉬울 수 있다.

store.subscribe( () => 
	console.log(store.getState());
)
// 내부 state를 변경시키는 유일한 방법은 action 을 dispatch 하는 것 이다.
// 그 action 들은 직렬화되고, 기록되고, 또는 저장되거나 나중에는 다시 사용될 수 있다. 

store.dispatch({ type: ‘INCREMENT’ })

// 1

store.dispatch({ type: ‘INCREMENT’ })

// 2

store.dispatch({ type: ‘DECREMENT’ })

// 1

```


* state 를 직접적으로 변경시키는 것 대신에, 당신은 action 이라고 불려지는 plain object 를 사용함으로써 mutation 을 지정할 수 있다.
* 그렇게하면 당신은 모든 action이 전체의 앱의 state 를 변경시키는 방법을 결정하는 reducer라고 불려지는 특별한 function 을 작성할 수 있다.
* 만일 당신이 Flux 를 사용했었다면, Flux 와 Recux 는 한가지 중요한 차이점이 있다.
* Redux 는 Dispatcher 를 가지지 않고, 많은 store 들을 지원하지 않는다. 단지 하나의 root reducing function을 가지는 하나의 store 만을 가질 뿐이다.
* 당신의 app 이 커짐에 따라서, store 들을 추가시키는 것 대신에, 당신은 root reducer 를 state tree의 다양한 부분에 따라 독립적으로 작동하는 더 작은 reducer들로 나눌수있다. 
* 이것은 리액트 앱 안에 하나의 root component가 있고, 그것이 많은 작은 component 들로부터 만들어졌다는 것과 정확히 똑같은 것 이다. 
* 이러한 아키텍쳐는 counter app 에는 잔인한 것처럼 보일 수 있다. 그러나 이 패턴의 아름다움은 얼마나 redux 가 거대하고 복잡한 앱을 잘 컨트롤 하는지에 있다. 
* Redux 는 action 이 변화하도록 야기시키는 모든 event 들을 추적할 수 있기 때문에, 강력한 개발자 도구를 제공한다.
* 당신은 user session 을 기록할 수 있고, 단지 모든 action 에다가 재사용함으로써 user session 들을 재생산 할 수 있다. 















