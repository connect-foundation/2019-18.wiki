### 배경 
- 리덕스상태와 디스패치를 자식에서 사용하는 다양한 방법들이 있다. 
- 부모에서 connect를 통해 자식의 prop로 매핑해주는 방법이 자주 보인다.   
  - 상태를 활용할 컴포넌트의 부모에서 매핑 함수를 만들고, connect함수를 쓰는 등의 조금 귀찮은 작업이 많이 필요하다.
  - 로그인된 사용자의 정보를 가져오는 간단한 작업에 비해 코드의 변경량이 너무 많은 것 같다. 
- 간단한 방법은 훅을 쓰는 것 

### useSelector

```typescript
  const currentUserState = useSelector((state:RootState)=>state.login, []);
```

### useDispatch  

```typescript
  const dispatch = useDispatch()
  dispatch(setuser(userState))
  /// setuser ( Action 생성자 함수 ) 
  ///
```

##### 출처 : [react-redux 에서 Hooks 사용하기](https://velog.io/@velopert/react-redux-hooks)