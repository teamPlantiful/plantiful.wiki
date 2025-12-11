## 📄 목차

- [React Hook Form 개요](#react-hook-form)
- [useForm](#useform)
- [useController / Controller](#usecontroller--controller)
- [useFormContext / createFormControl](#useformcontext--createformcontrol)
- [useWatch](#usewatch)
- [useFormState](#useformstate)
- [useFieldArray](#usefieldarray)

---

## react-hook-form

> **v7 기준**
> 

React 애플리케이션에서 폼 상태 관리, 유효성 검사, 제출 처리 등을 간결하고 효율적으로 처리할 수 있도록 도와주는 라이브러리 <br/>
훅 기반으로 설계되었으며, 기본적으로 Uncontrolled 방식을 사용해 불필요한 리렌더링을 줄이고 성능을 최적화하며 필요할 경우 Controlled 컴포넌트와도 연동하여 사용할 수 있다.

> [!NOTE]
> Uncontrolled 방식은 폼 데이터 상태를 내부 `state`가 아닌 `ref`를 통해 직접 DOM에서 관리한다. 따라서 데이터가 필요한 시점(제출 시)에만 DOM에서 값을 가져와 불필요한 리렌더링을 최소화한다.

--- 

### Controlled vs Uncontrolled

**✅ Controlled**

폼 요소의 값(value)을 React state로 관리하는 방식이다. 모든 입력 변화를 감지하고 state를 업데이트하며 UI를 다시 렌더링한다.

- onChange가 발생할 때마다 setState하여 리렌더링
- UI 라이브러리 대부분이 Controlled 방식

**✅ Uncontrolled**

폼 요소의 값을 state가 아닌 ref를 통해 DOM에서 직접 관리하는 방식이다. 입력값을 실시간으로 추적하지 않고, 필요한 시점에 DOM에서 값을 가져온다.

- 값이 바뀌어도 React 컴포넌트가 리렌더링되지 않음
- 성능이 매우 우수함

--- 

### 사용하는 이유

**1️⃣ 성능최적화:** Uncontrolled 기반, 필요한 필드만 업데이트하여 불필요한 리렌더링 최소화

2️⃣ **유연성**: 기본 HTML input뿐만 아니라, UI 라이브러리의 Controlled 컴포넌트와도 쉽게 연동 가능

3️⃣ **복잡한 폼 구조 지원**: 중첩된 구조, 배열 필드, 동적 폼 등 다양한 형태의 폼을 표현 가능

---

### 패키지 설치

```bash
npm install react-hook-form
```
---

### 기본 사용법

useForm 훅을 호출하고, `register()`를 통해 폼 요소를 등록

**공식문서 인용**
> [!NOTE]
> Each field is required to have a name as a key for the registration process. <br/>
각 필드는 등록을 위해 key로 사용되는 name 속성이 필수다.

> 
> 

```tsx
import { useForm } from "react-hook-form";

function App() {
  const { register, handleSubmit } = useForm();
  const onSubmit = data => console.log(data);

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("name")} />
      <input type="number" {...register("age")} />
      <button type="submit">Submit</button>
    </form>
  );
}

```

- `register()`를 통해 폼 요소를 등록
- `handleSubmit()`으로 제출 이벤트 처리

---

## useForm

폼을 초기화하고 관리하기 위한 훅

### 주요 props

**🔹 defaultValues**

- 초기 폼 값을 설정
- 동기적인 값뿐만 아니라 비동기 fetch 데이터도 설정 가능
- 외부 데이터 변경 시 reset()으로 갱신

```tsx
useForm({
  defaultValues: {
    name: '',
    email: '',
  }
});
```

**🔹 values**

- defaultValues와 달리 항상 최신 값으로 폼을 동기화할 때 사용
- 서버 상태 관리 라이브러리(TanStack Query 등)와 함께 사용할 때 유용

**🔹 mode**

- 유효성 검사가 언제 실행될지 결정
- 기본값: onSubmit (onSubmit, onBlur, onChange, onTouched, all)
- onChange 또는 all 사용 시 “validation cost”가 높아질 수 있으니 주의

**🔹 reValidateMode**

- 제출 이후 validation 실패 시, 입력이 변경되면 validation을 재실행하는 시점을 결정
- 기본값: onChange

**🔹 shouldUnregister**

- 컴포넌트가 언마운트될 때 해당 필드가 폼 데이터에서 제거될지 여부
- 동적 폼 UI를 만들 때 중요한 옵션
- true: 언마운트 시 필드를 unregister
- false: 값 유지 (기본값)

**🔹 shouldUseNativeValidation**

- 브라우저 기본 HTML validation UI를 사용할지 여부
- 기본값: false

**🔹 resolver**

- Zod, Yup 같은 스키마 기반 유효성 검사를 연동할 때 사용

```tsx
useForm({
  resolver: zodResolver(schema)
});
```

### 주요 반환값

**🔸 register**

- input을 form에 등록하는 함수

```tsx
<input {...register("email", { required: true })} />
```

**🔸 handleSubmit**

- 폼 제출 처리 함수

```tsx
<form onSubmit={handleSubmit(onSubmit)} /> // 성공 콜백만
<form onSubmit={handleSubmit(onSubmit, onError)}/> // 성공/실패 콜백 모두 전달
```

**🔸 formState**

- 현재 폼 상태가 담긴 객체
- isDirty, isValid, isSubmitting, isSubmitSuccessful, errors, disabled 등

```tsx
const {
		...
    formState: { errors, isDirty, isSubmitting, touchedFields },
  } = useForm();
```

**🔸 watch**

- watch(names, defaultValue?)
- 특정 필드 또는 전체 값 변화를 구독하고 읽을 때 사용

```tsx
const name = watch("name"); // 특정 필드
const [name, name1] = watch(["name", "name1"]); // 특정 필드, 초기값
const formValues = watch()  // 전체 값
```

**🔸 reset**

- 폼 값을 초기 상태로 되돌리거나, 새로운 값으로 재설정할 때 사용하는 함수
- `reset()`을 호출하면 `defaultValues` 기준으로 폼을 초기화하거나, 새 값을 전달하면 해당 값으로 갱신할 수 있음
- Controlled 컴포넌트(`Controller`)를 사용할 경우 정확한 초기화를 위해 `defaultValues` 설정이 필수
- `reset()`에 값을 전달하지 않으면 브라우저의 기본 reset 동작이 실행될 수 있어 Controlled 필드는 원하는 대로 초기화되지 않을 수 있음
- 제출 후에는 `useEffect` 내부에서 `reset`을 호출하는 것이 권장됨 (제출 성공 상태 업데이트 후 안전하게 초기화)

```tsx
// defaultValues로 전체 폼을 초기화
reset();

// 전달한 값을 새 defaultValues로 설정하고, 폼 값도 함께 갱신
reset({ test: "test" }); 

// defaultValues와 현재 값은 유지하고, touched, errors 등 다른 formState만 초기화
reset(undefined, { keepDirtyValues: true }); 

// useEffect 내부에서 안전하게 초기화
useEffect(() => {
  reset({ data: "test" });
}, [isSubmitSuccessful]);
```

**🔸 control**

- Controller, useController, useFieldArray 등 Controlled 컴포넌트를 제어하기 위해 필요한 핵심 객체
- onChange, value를 반드시 전달해야 하는 컴포넌트는 register로 제어할 수 없어, control을 전달해 컴포넌트 내부 state와 폼 상태를 연결해야 함
1. Controller
    
    ```tsx
    import { Controller } from "react-hook-form";
    
    <Controller
      name="username"
      control={control}
      render={({ field }) => (
        <Input
          {...field}
          placeholder="Enter your name"
        />
      )}
    />
    ```
    
2. useController
    
    ```tsx
    const {
      field,
      fieldState,
      formState
    } = useController({
      name: "email",
      control,
    });
    
    <input {...field} placeholder="Email" />
    {fieldState.error && <p>{fieldState.error.message}</p>}
    ```
    
3. useFieldArray에서 필드 배열 제어
    
    ```tsx
    const { fields, append, remove } = useFieldArray({
      name: "items",
      control,
    });
    ```

---  

## useController / Controller

HTML 폼 요소 대신 UI 라이브러리의 Controlled 컴포넌트를 사용해야 할 경우 useController 훅 또는 Controller 컴포넌트를 사용할 수 있다.

### **🔹 useController**

- 특정 필드를 React Hook Form과 직접 연결하는 저수준 훅
- Controlled 컴포넌트에 필요한 props를 개별적으로 제공
- UI를 어떻게 렌더링할지 “직접” 제어하고 싶은 경우 사용
- 폼 제어 로직을 모두 개발자가 작성

**🔸 props**

- **name**(필수): 필드의 고유 이름
- **control**: useForm에서 제공하는 control 객체
- **rules**: register와 동일한 유효성 검사 규칙 설정
- **shouldUnregister** (boolean, 기본값: false)
    - true일 경우 컴포넌트 언마운트 시 필드를 unregister하고 defaultValues도 제거
    - useFieldArray와 함께 사용할 때는 비추천
- **disabled** (boolean, 기본값: false): true이면 disabled 상태가 되고 제출 데이터에서 제외
- **defaultValue 🌟**
    - 절대 undefined를 넣을 수 없음!
    - Controlled 컴포넌트는 초기값이 반드시 필요
    - defaultValue를 설정하지 않으면 useForm의 defaultValues를 초기값으로 찾는다.
    - 따라서 필드 단위에서 defaultValue를 설정하거나, useForm의 defaultValues에 초기값을 설정할 것 → 둘 다 없으면 에러 발생하거나 제대로 렌더링 되지 않음
    - defaultValues에서 설정했다면 생략해도 됨
    - reset에서 default 값을 사용하려면 defaultValues 사용 권장
- **exact** (boolean, 기본값: false): 필드 구독 시 name의 정확한 매칭 여부 결정

**🔸 반환값**
- field: value, onChange, onBlur, ref, disabled, name
- fieldState: error, invalid, isTouched, isDirty 
- formState: isDirty (폼 전체 상태)


```tsx
const { field, fieldState } = useController({
  name: "email",
  control,
});

<Input
  value={field.value}
  onChange={field.onChange}
  onBlur={field.onBlur}
/>
```

### **🔹 Controller 컴포넌트**

- 내부적으로 useController 사용
- UI 컴포넌트와 폼 상태를 render prop을 통해 한 번에 연결할 수 있도록 추상화한 컴포넌트
- 폼 제어 로직과 UI 연결을 한 곳에서 처리 → 로직을 세부적으로 직접 다루지 않아도 됨

```tsx
<Controller
  name="email"
  control={control}
  render={({ field }) => (
    <Input {...field} />
  )}
/>

```
---

## useFormContext / createFormControl

폼이 여러개의 중첩된 컴포넌트로 이루어질 경우, props로 form 관련 값들을 전달하는 것은 비효율적이다. 이러한 경우 FormProvider로 폼 메서드를 Context에 주입하고, 하위 컴포넌트에서 useFormContext()를 호출해 동일한 폼 인스턴스에 접근할 수 있다.

```tsx
// Form wrapper
const methods = useForm();

<FormProvider {...methods}>
  <ChildComponent />
</FormProvider>

// Any nested component
function ChildComponent() {
  const { register } = useFormContext();

  return <input {...register("name")} />;
}
```

**🚨 주의: methods를 useEffect 의존성 배열에 넣지 않을 것!**

```tsx
const methods = useForm()
const { register, reset } = methods

useEffect(() => {
  reset({
    name: "data",
  })
}, [reset]) // ❌ never put `methods` as the deps
```

- methods 객체는 매 렌더마다 새로운 객체로 생성됨
- React는 객체의 참조가 변경되면 다른 값이라고 판단해 불필요하게 useEffect가 재실행됨
- 필요한 메서드만 의존성 배열에 추가

### createFormControl

`v7.55.0`에 도입된 기능으로 React 렌더를 거치지 않고 formState를 구독하거나, **Context 없이** form 기능을 공유할 수 있다.

```tsx
createFormControl(props?: UseFormProps): {
  formControl: any;
  control: Control;
  subscribe: (callback: (formState: any) => void) => () => void;
  ...useForm return values
}
```

```tsx
const props = createFormControl()

<FormProvider {...props} /> // ❌ You don't need provider

<input {...props.register('name')} /> // ✅
```

**🔸 반환값**

- **formControl**: useForm에 주입하는 전체 제어 객체
- **control**: useController, useWatch, useFormState 등에서 사용하는 control
- **subscribe**: React 렌더 없이 formState를 구독하는 함수
- **…useForm methods:** register, handleSubmit 등 useform의 모든 메서드

---

## useWatch

특정 필드나 폼 전체 값을 구독하고, 값의 변화를 감지할 때 사용

watch와 비슷하지만 컴포넌트 전체를 리렌더링하지 않고, 해당 훅을 사용하는 부분만 리렌더링하도록 최적화된 방식으로 성능적으로 유리

```tsx
useWatch({
  control?: Control;
  name?: string | string[]; 
  defaultValue?: unknown;
  disabled?: boolean;
  compute?: (data: any) => any;
  exact?: boolean;
});
```

**🔸 props**

- name, control, defaultValue, disabled, exact: 앞서 작성한 것과 동일
- compute: 특정 조건에 따라 계산된 값만 반환하도록 구독하는 옵션
    - 성능 최적화용으로 watch에는 없는, useWatch만 가지는 기능
    - 컴포넌트 단위 렌더링 최적화에 특화된 옵션

**🔸 반환값**

- useWatch({ name: 'inputName' }): unknown
- useWatch({ name: ['inputName1'] }): unknown[]
- useWatch(): {[key:string]: unknown}

---

## useFormState

폼 전체가 아닌 formState의 필요한 부분만 선택적으로 구독할 수 있다. 특히 errors, isDirty, isSubmitting처럼 상태 변화가 잦은 값만 구독하려는 경우 유용하다. 이 훅을 사용하면 해당 값이 변경될 때 사용하고 있는 컴포넌트만 리렌더링되어 복잡하고 규모가 큰 폼에서도 높은 성능을 유지할 수 있다.

```tsx
useFormState({
  control?: Control;
  name?: string | string[];
  disabled?: boolean;
  exact?: boolean;
});
```

**🔸 반환값**

- formState의 모든 속성을 반환
- isDirty, defaultValues, isSubmitting, isValid, errors, disabled 등

### 중요한 규칙

반환된 formState는 반드시 구조 분해 할당해야 한다.

```tsx
const { isDirty } = useFormState() // ✅
const formState = useFormState() // ❌ should deconstruct the formState
```

**🤔 useForm에서 formState를 주는데, 왜 useFormState를 써야하지?**

1. useForm().formState는 form 전체가 리렌더링됨
    
    formState를 자식 컴포넌트에게 props로 전달하면, 어떤 값이 바뀌는 부모가 전체 리렌더링됨 → 복잡한 폼에서는 성능 이슈
    
2. useFormState는 필요한 부분만 구독
- Child A: errors만 구독
- Child B: isDirty만 구독
- 각 Child는 자신이 구독한 값이 바뀔 때만 리렌더링! → useFormState의 핵심 가치

---

## useFieldArray

동적인 필드 배열(예: todo 리스트, 설문 항목 등)이 필요할 경우 사용

```tsx
useFieldArray({
  name: string;              // 필수
  control?: Control;         // 선택 (FormProvider 사용하면 생략 가능)
  shouldUnregister?: boolean;
  keyName?: string;          // 기본값: "id"
  rules?: {
    required?;
    minLength?;
    maxLength?;
    validate?;
  };
});
```

**🔸 반환값**

항목 | 타입/반환 | 설명
-- | -- | --
fields | object[] & { id: string } | 각 아이템의 defaultValue와 **고유 키(id)**를 포함한 배열입니다. (리스트 렌더링 시 key로 사용)
append | (obj, options?) → void | 배열 끝에 새 아이템을 추가합니다.
prepend | (obj, options?) → void | 배열 앞에 새 아이템을 추가합니다.
insert | (index, value, options?) → void | 지정된 index에 아이템을 삽입합니다.
swap | (from, to) → void | from 인덱스의 아이템과 to 인덱스의 아이템 위치를 교환합니다.
move | (from, to) → void | 아이템을 from 인덱스에서 to 인덱스로 이동시킵니다.
update | (index, obj) → void | 특정 인덱스의 아이템 전체를 새로운 객체로 업데이트합니다. (리렌더링 발생)
replace | (obj[]) → void | 필드 배열 전체를 새로운 배열로 교체합니다.
remove | (index?) → void | 특정 index의 아이템을 삭제합니다. index가 없으면 전체를 삭제합니다.

### 중요한 규칙

**1) 항상 `field.id`를 key로 사용해야 함**

React의 리스트 렌더링 구조 때문에 index를 key 로 사용하면 필드 상태가 깨짐

```tsx
// 권장
{fields.map((field, index) => (
  <input key={field.id} {...register(`test.${index}.value`)} />
))}
```

**2) append / insert / update 시 “부분 object”는 허용되지 않음**

반드시 모든 defaultValues를 포함한 객체를 전달해야 함

```tsx
append();           // ❌
append({});         // ❌
append({ firstName: "bill", lastName: "luo" }); // ✅
```

**3) 여러 액션을 한 번에 실행하지 말 것**

상태 업데이트가 꼬이기 때문에 렌더링 이후에 처리하도록 분리하는 것이 안전함

```tsx
// ❌ 비권장
onClick={() => {
  append({ test: "test" });
  remove(0);
}}

// ✅ 권장
onClick={() => append({ test: "test" })}

useEffect(() => {
  remove(0);
}, [remove]);
```

**4) 동일한 `name`으로 useFieldArray를 두 번 선언하지 말 것**

각 useFieldArray는 내부 상태를 가지므로 name은 유일해야 함

**5) checkbox / radio처럼 동일한 name을 써야 하는 경우 → useController/Controller 사용**

useFieldArray 내부에서는 모든 input name이 고유해야 함

**6) flat field array는 지원하지 않음**

중첩 필드 배열을 쓰려면 name을 명시적으로 cast 해야 함(Typescript)

```tsx
useFieldArray({ name: `test.${index}.keyValue` as 'test.0.keyValue' });
```

---

## 참고자료
- https://react-hook-form.com/
- https://react-hook-form.com/docs