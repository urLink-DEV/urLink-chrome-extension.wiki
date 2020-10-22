## Code 관리

- `배열` => ~Arr
- `객체` => ~Obj
- `Event function` => handle~
- `Currying function` => Allow function 활용

  ```js
  function a() { 
   return function () { }  // 🔴
  }

  () => () => { } // ✅ 
  ```
- `API` => ~request
- `저장된 값 불러오기` => get~
- `저장된 값 수정` => set~
- `JSX` => function Name() {}

  ```js
  const Name = () => { // 🔴
   return <Component/>  
  }

  function Name() { // ✅
    return <Component/>
  }  
  ```