# useEffect Race Condition

### useEffect 내에서 비동기 함수 사용의 문제

`useEffect` 는 React 컴포넌트의 렌더링 이후 실행되며, 의존성 배열 값이 변경될 때마다 재실행된다.

`useEffect` 내부에서 비동기 함수를 호출할 경우, 이전 호출이 완료되기 전에 새로운 호출이 시작될 수 있다. 만약, 이전 호출의 응답이 더 늦게 도착해 최신 호출의 응답을 덮어쓰게 되면, UI에 과거 상태를 표시하는 문제가 발생한다. 이러한 문제를 **Race Condition**(경쟁 상태)이라고 하며 React는 이를 방지해주지 않는다.

- **Race Condition**
    
    1️⃣ 전통적인 의미
    
    > 여러 실행 단위(쓰레드, 프로세스)가 동시에 공유 자원에 접근하거나 변경할 때, 실행 순서에 따라 결과가 달라지는 문제
    > 
    
    2️⃣ useEffect의 Race Condition
    
    React가 effect를 여러 번 실행하는 구조로 인해 이전 effect가 끝나기도 전에 새로운 effect가 실행될 수 있고, 나중에 시작한 effect보다 먼저 끝난 effect가 state를 덮어씌우는 문제를 말한다.
    
    즉, 비동기 작업들이 예상한 순서와 다르게 완료되면서, 오래된 작업이 최신 작업을 덮어쓰는 등의 충돌이나 비정상적인 상태변화가 일어나는 상황
    

<br/>

# 대표적인 예시: fetch

사용자가 검색어를 빠르게 변경할 때마다 API를 호출하여 데이터를 가져오는 상황을 가정해보자.

```tsx
useEffect(() => {
  async function fetchData() {
    const res = await fetch(`/api/search?q=${keyword}`);
    const result = await res.json();

    // 🚨 늦게 도착한 응답이 최신 state를 덮어쓸 수 있음
    setData(result);
  }

  fetchData();
}, [keyword]);
```

**문제 상황 시나리오:**

1.  사용자가 `keyword`를 `"rea"`로 입력 → API 호출 A 시작
2. 사용자가 곧바로 `keyword`를 `"react"`로 변경 → API 호출 B 시작
3. 네트워크 지연으로 인해 호출 A의 응답이 호출 B의 응답보다 늦게 도착
4. 결과적으로, 최신 `keyword`는 `"react"`이지만, state에는 `"rea"`에 대한 데이터가 `setData`로 반영되어 UI가 이전 상태로 되돌아가는 현상 발생

React는 이런 경쟁 상태를 방지해주지 않기 때문에,  `취소 플래그` 또는 `AbortController` 사용해 처리해야 한다.

<aside>

➀ 플래그 사용

```jsx
useEffect(() => {
  let isCurrent = true

  async function fetchData() {
    const res = await fetch(`/api/search?q=${keyword}`);
    const data = await res.json()
    if (isCurrent) setData(data) // 최신 요청만 반영
  }

  fetchData()

  return () => {
    isCurrent = false // effect 재실행 시 이전 요청 무시
  }
}, [keyword])

```

➁ AbortController 사용

fetch 옵션에 signal 전달하여 controller를 연결

```jsx
useEffect(() => {
  const controller = new AbortController()

  async function fetchData() {
        const res = await fetch(`/api/search?q=${keyword}`, { signal: controller.signal })
    const data = await res.json()
    setData(data)
  }

  fetchData()

  return () => controller.abort() // 이전 fetch 취소
}, [keyword])
```

<br/>

# TanStack Query는 어떻게 해결할까?

TanStack Query는 서버 상태 관리 라이브러리로, useEffect의 이러한 Race Condition을 방지하기 위해 사용할 수 있다.

**핵심 매커니즘**

> **오래된 요청의 응답은 UI 업데이트에서 무시**
> 
1. 요청마다 고유한 promise(요청 식별자)를 생성
    
    TanStack Query는 `queryFn`이 호출될 때마다 고유한 요청 인스턴스를 생성한다.
    
2. 응답이 도착하면 “최신 요청”인지 검사
    - 최신 요청이 아니면 → stale로 간주하고 무시
    - 최신 요청이면 → 정상적으로 데이터 갱신
3. Abort는 optional
    
    TanStack Query는 필요할 경우 `signal`을 넘겨 abort를 지원하지만, 기본적인 전략은 “취소”가 아닌 “오래된 응답을 무시하는 것”이다.
    

내부 동작 방식을 다음과 같이 단순화하여 나타낼 수 있다.

```tsx
class Query {
  constructor(queryFn) {
    this.queryFn = queryFn;
    this.currentPromise = null;
  }

  async fetch() {
    const promise = this.queryFn(); // 새로운 요청 생성
    this.currentPromise = promise;

    try {
      const data = await promise;

      // 가장 최신 요청만 반영
      if (this.currentPromise === promise) {
        this.setData(data);
      }

    } catch (err) {
      if (this.currentPromise === promise) {
        this.setError(err);
      }
    }
  }

  setData(data) {
    console.log("SET DATA:", data);
  }

  setError(error) {
    console.log("SET ERROR:", error);
  }
}

```
<br/>

# fetch 외의 케이스와 해결 방법

Race Condition 문제는 네트워크 요청뿐만 아니라, 시간이나 외부 리소스를 다루는 **모든 비동기 작업**에서 발생할 수 있다. 핵심은 **새로운 effect가 실행되기 전에 이전 effect를 정리(cleanup)하는 것**이다.

### 1. WebSocket

**🔍 문제 상황**

- 사용자가 방(roomId)을 바꾸는 순간 새 WebSocket을 생성
- 이전 소켓은 아직 메시지를 보내고 있음
- 오래된 메시지가 UI에 들어와 최신 메시지를 덮어씀

```tsx
useEffect(() => {
  const ws = new WebSocket(`/ws/${roomId}`);
  ws.onmessage = (event) => setMessages(prev => [...prev, event.data]);
}, [roomId]);

```

**✅ 해결 방법**

1. cleanup에서 소켓 닫기

```tsx
return () => ws.close();
```

2. 추가 안전 장치: Connection ID / 플래그

```tsx
const connIdRef = useRef(0);
useEffect(() => {
  connIdRef.current += 1; // 새로운 effect에 새로운 ID 부여
  const myConnId = connIdRef.current;
  const ws = new WebSocket(`/ws/${roomId}`);

  ws.onmessage = (event) => {
	  // 현재 ID와 메시지가 도착했을 때의 ID를 비교하고 다르면 이전 소켓 무시
    if (myConnId !== connIdRef.current) return; 
    setMessages(prev => [...prev, event.data]);
  };

  return () => ws.close();
}, [roomId]);

```

### 2. Timer (setTimeout / setInterval)

**🔍 문제 상황**

- 이전 타이머가 남아 있으면, setInterval이 여러 개가 동시에 실행되고 오래된 콜백이 최신 상태를 덮어쓰기 시작

```tsx
useEffect(() => {
  const timerId = setInterval(() => {
    console.log('Polling data...');
  }, 1000);

}, [config]);
```

**✅ 해결 방법**

- cleanup에서 이전 타이머 해제

```tsx
return () => clearInterval(timerId)
```

### 3. File Upload / Stream Upload

**🔍 문제 상황**

- 사용자가 다른 파일을 선택하는 순간(file이 바뀔 때마다) effect 재실행
- 이전 요청의 응답이 나중에 도착하면 Race Condition 발생

```tsx
useEffect(() => {
  async function upload() {
    const res = await uploadToServer(file); 
    setUploadResult(res);
  }

  if (file) upload();
}, [file]);
```

- 이전 업로드는 이미 서버로 데이터를 전송 중이고, 오래된 업로드 응답이 나중에 도착하면

**✅ 해결 방법**

- fetch 케이스와 마찬가지로 cleanup뿐만 아니라 이미 서버로 전송 중인 요청 자체를 취소(abort)해야 함 → 플래그, AbortController 등 사용

```tsx
useEffect(() => {
  if (!file) return;

  const controller = new AbortController();

  async function upload() {
    try {
      const res = await uploadToServer(file, {
        signal: controller.signal,
      });
      setUploadResult(res); // 최신 업로드만 UI에 반영
    } catch (e) {
      if (e.name === "AbortError") {
        console.log("이전 업로드 취소됨");
      }
    }
  }

  upload();

  // 이전 업로드 취소
  return () => controller.abort();
}, [file]);

```

<br/>

# Effect Collision

Race Condition의 핵심은 순서(Timing)에 따라 결과가 달라지는 것이다.

따라서 다음과 같이 하나의 자원(DOM, 메모리 등)에 여러 effect가 동시에 접근하면서 발생하는 문제는 Race Condition이라기보다 Effect Collision으로 분류하는 것이 더 적합하다.

### 예시

1️⃣ 지도/차트 초기화가 중복 실행되어 인스턴스가 2개 생성됨

```tsx
useEffect(() => {
  const chart = ChartJS.init(chartRef.current);
  chart.setOption(option);
}, [option]); // option이 바뀔 때마다 새로운 차트 생성 → 이전 차트가 DOM에 남아있음
```

2️⃣ requestAnimationFrame 루프가 중복 실행됨

```tsx
useEffect(() => {
  function tick() {
    setX(prev => prev + 1);
    requestAnimationFrame(tick);
  }

  requestAnimationFrame(tick);
}, [speed]); // speed가 바뀔 때마다 새로운 effect 실행 → 이전 애니메이션 루프가 중복
```

3️⃣ 외부 플러그인 인스턴스 2개가 같은 DOM 노드를 조작

```tsx
import { useEffect, useRef } from "react";
import SomePlugin from "some-plugin";

function PluginComponent({ config }) {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    // 새 플러그인 인스턴스 생성
    const plugin = new SomePlugin(containerRef.current);
    plugin.init();

    // cleanup 없음 → 이전 플러그인 인스턴스는 계속 살아 있음
    // useEffect가 재실행되면 두 인스턴스가 동시에 DOM을 조작
  }, [config]);

  return <div ref={containerRef}></div>;
}
```

<br/>

### 해결 방법

cleanup에서 이전 인스턴스를 정리한다.

1️⃣ 지도/차트 초기화가 중복 실행

```tsx
return () => chart.dispose(); // 이전 차트 인스턴스 제거
```

2️⃣ requestAnimationFrame 루프 중복 실행

```tsx
return () => cancelAnimationFrame(frameId); // 이전 루프
```

3️⃣ 외부 플러그인 인스턴스 2개가 같은 DOM 노드를 조작

```tsx
return () => plugin.destroy(); // 이전 인스턴스 종료
```

<br/>

# 여러 개의 useEffect는 어떻게 동작할까?

React 컴폰너트 내에서 여러 개의 useEffect가 존재하거나, 여러 컴포넌트에서 같은 state/props를 공유할 때, effect의 실행 순서와 cleanup 타이밍을 이해하는 것이 중요하다.

### 같은 컴포넌트 내

- React 컴포넌트 내부의 useEffect는 Top-down 순서로 실행한다.
- cleanup 함수는 역순(Bottom-up)으로 실행된다.

```tsx
useEffect(() => {
  console.log("Effect A 실행");
  return () => console.log("Effect A cleanup");
}, [depA]);

useEffect(() => {
  console.log("Effect B 실행");
  return () => console.log("Effect B cleanup");
}, [depB]);
```

실행 순서:

1. 처음 렌더 → Effect A 실행 → Effect B 실행
2. depA와 depB 모두 변경
    - 먼저 B cleanup → A cleanup
    - 그 후 새로운 Effect A → Effect B 실행

<br/>

### **🤔 두 개의 useEffect의 공통 의존성이 변경된다면 어떤 순서로 실행될까?**

</aside>

```tsx
useEffect(() => {
  console.log("Effect A 실행");
  return () => console.log("Effect A cleanup");
}, [depA, depC]);

useEffect(() => {
  console.log("Effect B 실행");
  return () => console.log("Effect B cleanup");
}, [depB, depC]);
```

작성된 순서(Top-down)대로!

- EffectA 실행 → EffectB
- cleanup은 역순

<br/>

### 다른 컴포넌트에서 같은 state/props를 의존성으로 사용한 경우

```tsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <>
      <Child1 value={count} />
      <Child2 value={count} />
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
    </>
  );
}

function Child1({ value }: { value: number }) {
  useEffect(() => {
    console.log("Child1 effect 실행:", value);
    return () => console.log("Child1 cleanup:", value);
  }, [value]);
  return <div>Child1: {value}</div>;
}

function Child2({ value }: { value: number }) {
  useEffect(() => {
    console.log("Child2 effect 실행:", value);
    return () => console.log("Child2 cleanup:", value);
  }, [value]);
  return <div>Child2: {value}</div>;
}

```

**count가 변경될 때 Child1의 effect가 먼저 실행될까, Child2의 effect가 먼저 실행될까?**

→ React는 **렌더 트리 순서**대로 effect를 실행한다!

따라서 Parent → Child1 → Child2 순서로 렌더링되므로, Child1의 effect가 Child2보다 먼저 실행되며, cleanup은 역순으로 실행된다.