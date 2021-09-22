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

## 2. object에서 string을 프로퍼티 키로 사용하기

타입스크립트에서는 object의 프로퍼티 키가 string인 경우 오류를 발생시킨다.

```ts
Element implicitly has an 'any' type because expression of type 'string' can't be used to index type '{}'.
No index signature with a parameter of type 'string' was found on type '{}'.ts(7053)
```

위와 같은 오류가 발생했다면, narrowed type으로 설정하거나 index signature 방법을 사용해 보자.

1. narrowed type이란 우리가 알고있는 유니온을 사용하여 string의 범위를 좁히는 것이다.

2. index signature의 사용방법은 다음과 같다. index의 경우 임의로 어떤 값을 사용해도 된다.
```ts
interface objType {
  [index: string]: boolean;
}
```
## 3. event.target.id와 같이 element의 attribute를 eventListener에서 사용하는 방법

이슈: **Property 'id' does not exist on type 'EventTarget'.ts(2339)**

React.MouseEvent<HTMLAnchorElement, MouseEvent>타입의 target 객체에 개발자가 할당한 element attribute가 없는 문재가 발생한다.

target이 Element type이 아니기 때문에 발생한 이슈로, type assertion을 사용하여 문제를 해결할 수 있다.

ex: ```(e.target as Element).id```

#### reference

1. React.ComponentType: https://flow.org/en/docs/react/types/#toc-react-componenttype
2. React.ElementType: https://flow.org/en/docs/react/types/#toc-react-elementtype
3. Object의 string 프로퍼티 키: https://soopdop.github.io/2020/12/01/index-signatures-in-typescript/
4. event.target.id : https://www.designcise.com/web/tutorial/how-to-fix-property-does-not-exist-on-type-eventtarget-typescript-error