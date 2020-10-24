## Code 관리

- `배열` => ~Arr
- `객체` => ~Obj
- `Event function` => handle~, Allow-Function

  ```js
  function Component() { 
   function handleName() {}  // 🔴
  }

  function Component() {
    const handleName() => {} // ✅ 
  } 
  ```

- `Currying function` => Allow function 활용

  ```js
  function Component() { 
   return function () { }  // 🔴
  }

  () => () => { } // ✅ 
  ```
- `API` => ~request
- `저장된 값 불러오기` => get~
- `저장된 값 수정` => set~
- `JSX` => function Name() {}


  ```js
  const ComponentParent = () => { // 🔴
   return <Component/>  
  }

  function ComponentParent () { // ✅
    return <Component/>
  }  
  ```