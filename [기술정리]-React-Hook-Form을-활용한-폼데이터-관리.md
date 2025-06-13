> 작성자: 고민지(20210579)
> <br/>딸깍의 다양한 입력 필드에 대응하는 유연하고 재사용 가능한 폼 컴포넌트 구조 설계에 관한 글입니다.

<br/>

## ✅ 개요

`React Hook Form`을 기반으로 사용자의 이력서 데이터를 관리하기 위해 `start` 페이지의 폼을 구성했습니다.  
**복잡한 폼 구조와 재사용성을 고려해** 각 필드를 분리하고 컴포넌트화하였으며, UI/UX의 일관성을 유지하고 관리 효율성을 높였습니다.

<br/>

## 🧱 구조 설계

- `components/fields` 디렉토리에 **`TextField`, `TextareaField`, `Section`, `FieldSet`** 등을 컴포넌트로 분리
- 공통 입력 요소를 추상화하여, 다양한 폼 필드에서 재사용 가능하도록 설계
- `ResumeForm.tsx`는 `useForm()`으로 리액트 훅 폼을 초기화하고, 각 필드 컴포넌트를 등록하여 관리

![image](https://github.com/user-attachments/assets/de6ecc77-1ba4-4046-995f-896882795d55)


<br/>

## ✨ 주요 코드 스니펫

```tsx
// ResumeForm.tsx

const { register, handleSubmit, formState: { errors } } = useForm<FormValues>()

return (
  <form onSubmit={handleSubmit(onSubmit)}>
    <TextField
      label="이름"
      {...register("name", { required: "이름은 필수입니다" })}
    />
    <TextareaField
      label="자기소개"
      {...register("introduction")}
    />
    {/* 기타 섹션 필드 */}
  </form>
)
```

```tsx
// TextField.tsx

const TextField = ({ label, ...props }: TextFieldProps) => (
  <div>
    <label>{label}</label>
    <input type="text" {...props} />
  </div>
)
```

<br/>

## 🧩 정리

- 리액트 훅 폼 기반으로 복잡한 이력서 입력값을 **효율적으로 제어**
- 폼 요소를 분리하여 **유지보수성과 확장성** 확보
- 추후 **다양한 폼 구성에도 재사용 가능**한 구조로 설계 완료