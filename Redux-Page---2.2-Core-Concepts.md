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
{ type: 'ADD_TODO', text: 'Go to swimming pool' }
{ type: 'TOGGLE_TODO', index: 1 }
{ type: 'SET_VISIBILITY_FILTER', filter: 'SHOW_ALL' }
```

* app 내의 모든 state 의 변화를 action 으로 처리하는 것을 강요하는 것은 우리가 app 안에서 어떤일이 벌어지고 있는지를 명확히 이해할 수 있도록 해준다.
* 만일 무언가가 변화되었다면, 우리는 왜 그 변화가 일어났는지를 알 수 있다. 
* 마침내, state 와 action 을 함께 연결시킴으로써, 우리는 reducer 라고 불뤼는 function 을 작성 할 수 있다.
* 다시말해서, reducer 에 관한 어떤 마법과 같은 일은 없다. 그것은 단지 state 와 action 을 arguments 로 받고 다음 app 의 state 를 반환하는 function 일 뿐 이다.
* 커다란 app 을 위한 그런 함수(reducer)을 작성하는 것은 쉬운 일이 아니다.
* 그래서 우리는, state 의 부분을 다루는 작은 function 부터 작성한다. 

```javascripts
function visibilityFilter(state = 'SHOW_ALL', action) {
  if (action.type === 'SET_VISIBILITY_FILTER') {
    return action.filter
  } else {
    return state
  }
}

function todos(state = [], action) {
  switch (action.type) {
    case 'ADD_TODO':
      return state.concat([{ text: action.text, completed: false }])
    case 'TOGGLE_TODO':
      return state.map(
        (todo, index) =>
          action.index === index
            ? { text: todo.text, completed: !todo.completed }
            : todo
      )
    default:
      return state
  }
}
```

* 그리고 우리는 일치하는 state key 에 대한 두개의 reducer 들을 호출함으로써, 우리 app 의 완전한 state 를 관리하는 또다른 reducer 를 작성한다.

```javascripts
function todoApp(state = {}, action) {
  return {
    todos: todos(state.todos, action),
    visibilityFilter: visibilityFilter(state.visibilityFilter, action)
  }
}
```

* 이것이 기초적인 Redux 의 전체 개념이다.
* 우리가 어떤 Redux API 도 사용하지 않았다는 것에 주목해라.
* 그것은 이러한 패턴을 유용하게 만드는 몇가지 도구들과 함께 동작한다.
* 그러나 main idea 는 당신이 시간에 따라 변하는 action object 들에 반응하면서, 어떻게 당신의 state 가 업데이트 되었는지를 묘사하는 것이다. 
* 그리고 당신이 작성한 코드의 90% 는 Redux나 그것의 API, 또는 어떤 마법과 같은 일을 사용하지 않은, 단지 plain JavaScript 라는 것이 중요하다. 