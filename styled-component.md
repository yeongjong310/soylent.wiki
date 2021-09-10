사용하면서 느낀점:

1. js 에서 css 문법을 사용하기 때 문에 얻는 이득
  - 디자인 상으로 조건 처리가 필요할 때 분리된 styled.js(css 처리 공간)에서 css를 처리하면 관심사의 분리가 가능하다. 이는 코드의 가독성 및 로직을 분할 할 수 있기 때문에 매우 큰 장점이라는 생각이 들었다.
  - 예시 
```ts
.product-shipping-frequencies {
    background-color: ${({theme}) => theme.colors.black};
    color: ${({theme}) => theme.colors.white};
  :hover {
    background-color: ${({theme}) => theme.colors.white};
    color: ${({theme}) => theme.colors.black};
  }
}
```
     
