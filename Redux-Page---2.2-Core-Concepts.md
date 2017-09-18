**[2.2 Core Concepts](http://redux.js.org/docs/introduction/CoreConcepts.html)**

* Redux 는 그자체로, 아주 심플하다.
* 당신의 앱의 state 가 plain object 로 이루어져 있다고 상상해보자. 예를 들어서, todo app 의 state 는 다음과 같은 모습일 것 이다.

```javascripts
{
  todos: [{
    text: 'Eat food',
    completed: true
  }, {
    text: 'Exercise',
    completed: false
  }],
  visibilityFilter: 'SHOW_COMPLETED'
}
```

* 이 object 는 setter 가 없다는 것을 제외하면 "model" 과 같다. 
* setter 가 없다 라는 것은, code 의 어떤 다른 부분이 어려운 버그를 만들어내면서 제멋대로 state 를 변화시키지 않도록 하기 위함이다. 
* state 안에 무엇인가를 변화시키기 위해서, 당신은 action 을 dispatch 할 필요가 있다. 
* action 은 어떤일이 벌어질지를 설명해주는 plain JavaScript object(어떤 다른 코드가 첨부된 것이 아니라 순수한 JS) 로 구성되어있다.
* 여기 action 의 몇가지 예시가 있다.

```javascripts
