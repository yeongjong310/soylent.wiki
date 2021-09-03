# Typescript

## 1. as 구현
soylent에서 IconButton 컴포넌트의 기능은 아래와 같다.

1. **링크**: 특정 페이지로 Route된다.
2. **버튼**: onClick에 의한 특정 기능을 수행한다.

### 구현 방안:
as를 컴포넌트를 호출할 때 prop으로 기입하면 IconButton 컴포넌트의 내부 요소를 변경할 수 있도록 작성한다.

### 예시
```ts
<IconButton as={Link} />
<IconButton as='button' />
```

### as 타입 지정
as의 타입을 string으로 지정하면, string은 Intrinsic Element가 되어 children이라는 property가 IntrinsicAttributes Type에 없다는 오류 메세지를 출력한다.

따라서 children을 사용할 수 있는 type을 지정해 주어야 한다.

#### 대안 타입

1. **React.ComponentType**: 

class Component와 stateless functional component의 union 이다. 이 타입은 React Component를 props로 받거나 혹은 반환하는 함수에서 사용할 수 있다. as는 React Component를 props로 받기 때문에 React.ComponentType을 사용하면 문제를 해결 할 수 있다.  

> Intrinsic Element : div, span 과 같은 기본 HTMLElement를 의미
 

```ts
// as 및 IconButton에 공통으로 사용되는 prop 정의
type commonProps = {
  className?: string; 
}

type IconButtonProps = commonProps & {
  as: React.ComponentType<commonProps & {to?: string}> // as에서 사용할 props를 제네릭으로 입력한다.
  href: string,
  children: ReactNode,
} 

export default function IconButton({as: Comp, className, href, children, ...restProps}: IconButtonProps): ReactElement {
  return (
    <Comp
      {...restProps}>
      {children}
   </Comp>

  )
}

IconButton.defaultProps = {
  as: Link
}
```

2. **React.ElementType**

그런데 as로 'div'와 같은 intrinsic string을 입력하면 오류가 발생한다. React.ElementType은 string 과 React.ComponentType의 union 타입이기 때문에 
ElementType을 사용하면 intrinsic string도 함께 사용할 수 있다. (as 타입을 string으로만 입력했을 때 intrinsicAttribute에 children이 존재하지 않는 다는 오류가 발생하지 않는다. 그 이유는 기술 부채로 남겨둔다.)


#### reference

1. React.ComponentType: https://flow.org/en/docs/react/types/#toc-react-componenttype
2. React.ElementType: https://flow.org/en/docs/react/types/#toc-react-elementtype