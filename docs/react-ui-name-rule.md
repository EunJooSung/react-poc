# React UI 개발 표준 가이드

---

## 목차

1. [개요](#1-개요)
2. [프로젝트 구조 및 파일 생성 규칙](#2-프로젝트-구조-및-파일-생성-규칙)
3. [UI 컴포넌트 코딩 표준](#3-ui-컴포넌트-코딩-표준)
4. [TypeScript / JavaScript 작성 표준](#4-typescript--javascript-작성-표준)
5. [컴포넌트 구조 표준](#5-컴포넌트-구조-표준)
6. [화면 개발 패턴 가이드](#6-화면-개발-패턴-가이드)
7. [금지 규칙](#7-금지-규칙)
8. [기술 스택 표준](#8-기술-스택-표준)
9. [MFE 설계 가이드](#9-mfe-설계-가이드)
10. [개발자 경험 (DX)](#10-개발자-경험-dx)
11. [참고자료](#11-참고자료)

---

## 1. 개요

### 1.1 목적

본 가이드는 NOVA 시스템 React UI 개발 시 컴포넌트 작성 기준과 코딩 규칙을 표준화하여, 개발 생산성 향상과 코드 품질의 일관성 확보, 유지보수성 향상을 목적으로 한다.

또한 개발자 간 구현 방식의 편차를 최소화하고, SDD(Spec-Driven Development) 기반 자동 코드 생성이 가능한 구조를 제공하여 MFE(Micro Frontend) 환경에서 안정적인 UI 개발 환경을 지원한다.

### 1.2 적용 범위

본 가이드는 다음 대상에 적용한다.

- React + TypeScript 기반 UI 화면(.tsx) 개발
- 컴포넌트 파일명 및 변수/함수 명명
- 화면 스크립트(TypeScript) 작성
- 이벤트 처리 및 화면 로직 구현

### 1.3 적용 원칙

- 본 가이드는 신규 개발 화면에 우선 적용한다.
- 기존 화면 수정 시에도 가능한 범위 내에서 준수한다.
- 표준 예외가 필요한 경우 사유를 명확히 기록한다.

---

## 2. 프로젝트 구조 및 파일 생성 규칙

### A. NOVA 시스템 프로젝트 구성

| Name | Description |
|------|-------------|
| `(시스템)-(도메인)-frontend` | 도메인 단위 배포 프로젝트 |
| `src/app/` | 라우터, 전역 스토어, Provider 등 앱 진입점 구성 |
| `src/domains/` | 도메인별 업무 화면 구성 (pages, components, hooks, services, types, constants) |
| `src/shared/` | 도메인 공통 컴포넌트, 훅, 유틸, 상수, 레이아웃 |
| `src/widgets/` | 서버드리븐 / MFE 대응 위젯 단위 컴포넌트 |
| `src/features/` | 단위 기능 묶음 (도메인 경계를 넘지 않는 기능 단위) |
| `src/assets/` | 이미지, 폰트, 공통 CSS 등 정적 리소스 |

### B. 도메인 내부 구조

```
src/domains/(도메인명)/
├── pages/          # 라우트 단위 페이지 컴포넌트 (메인/팝업 구분)
├── components/     # 해당 도메인 전용 UI 컴포넌트
├── hooks/          # 커스텀 훅 (데이터 조회, 이벤트 처리 등)
├── services/       # API 호출 함수
├── types/          # TypeScript 타입 정의
└── constants/      # 도메인 전용 상수
```

### C. 명명 규칙

#### 프로젝트 및 폴더

| 구분 | 규칙 | 예시 |
|------|------|------|
| **프로젝트** | `(system)-(domain)-frontend` (케밥 케이스) | `nova-billing-frontend`<br>`nova-common-frontend` |
| **도메인 폴더** | 영문 소문자, 케밥 케이스 | `interaction-management`<br>`billing` |
| **공통 폴더** | 영문 소문자 단수형 | `shared` / `assets` |

#### 파일

| 구분 | 규칙 | 예시 |
|------|------|------|
| **페이지 컴포넌트** | `(도메인약어)(업무명)(화면구분).tsx`<br>- `Page` : 메인 화면<br>- `Popup` : 팝업 화면 | `PtyCouncelWirelessPage.tsx`<br>`PtyCouncelWirelessPopup.tsx` |
| **UI 컴포넌트** | PascalCase | `UserSearchForm.tsx`<br>`BillDetailTable.tsx` |
| **커스텀 훅** | `use` + PascalCase | `useUserSearch.ts`<br>`useBillDetail.ts` |
| **서비스(API)** | camelCase + `Service` | `userService.ts`<br>`billService.ts` |
| **타입 정의** | PascalCase | `UserType.ts`<br>`BillMstType.ts` |
| **상수** | UPPER_SNAKE_CASE 파일명 | `USER_STATUS.ts`<br>`BILL_CODE.ts` |
| **스타일 모듈** | 케밥 케이스 + `.module.scss` | `user-list.module.scss` |

---

## 3. UI 컴포넌트 코딩 표준

### 3.1 컴포넌트 명명 규칙

#### 3.1.1 컴포넌트 식별 패턴

React에서는 WebSquare 컴포넌트 식별자(prefix) 대신, **역할 기반 접미사(suffix)** 패턴을 사용한다.

| 역할 | 접미사 / 패턴 | 예시 |
|------|--------------|------|
| 페이지 (메인 화면) | `Page` | `UserMgmtPage` |
| 팝업 화면 | `Popup` | `UserDetailPopup` |
| 조회 폼 (검색 조건) | `SearchForm` | `UserSearchForm` |
| 데이터 테이블 | `Table` | `BillSectionTable` |
| 상세 폼 (등록/수정) | `DetailForm` | `BillMstDetailForm` |
| 모달 | `Modal` | `FileGroupModal` |
| 공통 레이아웃 | `Layout` | `PageLayout` |
| 탭 컨텐츠 | `Tab` | `PersonInfoTab` |
| 트리 | `Tree` | `OrgInfoTree` |
| 차트 | `Chart` | `AplyStatChart` |
| 파일 업로드 | `Uploader` | `AttachFileUploader` |

#### 3.1.2 Props 타입 명명

- Props 타입명은 `컴포넌트명 + Props` 형식으로 한다.

```typescript
// good
interface UserSearchFormProps {
  onSearch: (params: UserSearchParam) => void;
  initialValues?: UserSearchParam;
}

function UserSearchForm({ onSearch, initialValues }: UserSearchFormProps) { ... }
```

---

## 4. TypeScript / JavaScript 작성 표준

### 4.1 네이밍 규칙

#### 4.1.1 함수 / 이벤트 핸들러 명명 규칙

- **기본 규칙:** 동사 + 명사형, camelCase
- **이벤트 핸들러:** `handle` + 이벤트 대상 + 동작

```typescript
// 업무 처리 함수
searchUserList()
getUserDetail()
saveAuthority()
deleteAuthority()

// 이벤트 핸들러
handleSearchClick()
handleRowSelect(rowIndex: number)
handleSaveSubmit()
handleModalClose()
```

#### 4.1.2 변수 명명 규칙

- **기본 규칙:** camelCase, 저장 데이터를 추측할 수 있는 이름 사용

```typescript
// good
const codeGrpCd = "...";
const billAplySt = "...";
const searchParam: UserSearchParam = { ... };
const customerName = "...";
const selectedRowIndex = 0;
const isValid = true;

// bad - 금지
const a = {};
const temp = {};
const obj = {};
const list1 = [];
```

#### 4.1.3 상수 명명 규칙

- **기본 규칙:** 대문자 + 언더스코어(UPPER_SNAKE_CASE)

```typescript
export const DEFAULT_PAGE_SIZE = 20;
export const MAX_ROW_COUNT = 1000;
export const MESSAGE_SAVE_SUCCESS = "저장되었습니다.";
```

#### 4.1.4 커스텀 훅 명명 규칙

- `use` 접두사 + 도메인/기능명 (camelCase)
- 반환값은 명확한 이름으로 구조 분해

```typescript
// good
const { userList, isLoading, refetch } = useUserSearch(searchParam);
const { billDetail, updateBill } = useBillDetail(billId);
```

### 4.2 선언 규칙

#### 4.2.1 컴포넌트 선언

- 화면 컴포넌트는 **`function` 선언식** 또는 **화살표 함수 + export**를 일관되게 사용한다.
- 하나의 컴포넌트는 하나의 역할만 수행한다. (로직이 복잡해질 경우 하위 컴포넌트 또는 훅으로 분리)

```typescript
// 페이지 컴포넌트 (function 선언식 권장)
export default function UserMgmtPage() {
  // ...
}

// 공유 컴포넌트 (화살표 함수 + named export 권장)
export const UserSearchForm = ({ onSearch }: UserSearchFormProps) => {
  // ...
};
```

#### 4.2.2 상태(State) 선언

- 상태는 컴포넌트 최상단에 선언한다.
- 연관된 상태는 하나의 객체로 묶거나, 커스텀 훅으로 분리한다.

```typescript
// 단순 상태
const [selectedRowIndex, setSelectedRowIndex] = useState<number>(-1);
const [isDetailVisible, setIsDetailVisible] = useState(false);
const [popupMode, setPopupMode] = useState<"create" | "update" | "">("");

// 연관된 검색 조건은 객체로 묶어 관리
const [searchParam, setSearchParam] = useState<UserSearchParam>({
  userName: "",
  status: "",
});
```

#### 4.2.3 로컬 변수 선언

- 함수 내에서 사용하는 변수는 `const` 또는 `let`을 선언해야 한다.
- `const` 우선 사용, 재할당 시 `let` 사용. (**`var` 사용 금지**)
- 변수는 사용 직전에 선언한다.

```typescript
const handleModifyClick = () => {
  const selectedData = userList[selectedRowIndex];
  const popupOptions = {
    mode: "update" as const,
    width: 600,
    height: 344,
  };
  openModal("UserDetailPopup", popupOptions, selectedData);
};
```

#### 4.2.4 상수 선언

- 모듈 레벨 상수는 파일 상단 또는 별도 `constants` 파일에 선언한다.
- 컴포넌트 내 렌더링과 무관한 고정값은 컴포넌트 외부에 선언한다.

```typescript
// constants/USER_STATUS.ts
export const MAX_REGISTER_COUNT = 30;
export const USER_STATUS_OPTIONS = [
  { label: "활성", value: "Y" },
  { label: "비활성", value: "N" },
];
```

### 4.3 코드 작성 규칙

#### 4.3.1 코드 스타일

- 한 줄에 하나의 문장을 작성한다.
- 불필요한 코드 제거 → 사용하지 않는 변수, 함수, 주석 처리된 코드는 삭제한다.
- 문자열 구성 시 **템플릿 리터럴**을 사용한다.

```typescript
// bad
const message = "안녕하세요, " + userName + "님";

// good
const message = `안녕하세요, ${userName}님`;
```

#### 4.3.2 타입 변환

**String 형변환**

```typescript
// bad
const totalScore = new String(reviewScore);
const totalScore = reviewScore + "";

// good
const totalScore = String(reviewScore);
```

**Number 형변환**

```typescript
// bad
const val = new Number(inputValue);
const val = +inputValue;
const val = parseInt(inputValue); // radix 생략 금지

// good
const val = Number(inputValue);
const val = parseInt(inputValue, 10);
```

**Boolean 형변환**

```typescript
// bad
const hasAge = new Boolean(age);

// good
const hasAge = Boolean(age);
const hasAge = !!age; // best
```

#### 4.3.3 배열

```typescript
// 배열 생성: 리터럴 사용 (new Array() 금지)
const items: string[] = [];

// 항목 추가: push 사용 (직접 인덱스 할당 금지)
items.push("new item");

// 배열 복사: 스프레드 연산자
const itemsCopy = [...items];

// 배열 변환
const nodes = [...foo];           // best
const nodes = Array.from(foo);    // good
```

#### 4.3.4 제어문 작성

**조건문**

- 비교 연산은 `===`, `!==`를 사용한다. (`==`, `!=` 사용 금지)
- 중첩된 조건문을 최소화한다.
- Early return으로 중첩 depth를 줄인다.

```typescript
// bad
const handleSave = () => {
  if (isValid) {
    if (data) {
      save(data);
    }
  }
};

// good
const handleSave = () => {
  if (!isValid) return;
  if (!data) return;
  save(data);
};
```

**반복문**

- 배열 처리 시 `forEach`, `map`, `filter`, `reduce`를 사용한다.
- 단순 인덱스 반복이 필요한 경우 `for`문을 사용한다.

```typescript
userList.forEach((user) => {
  processUser(user);
});

const activeUsers = userList.filter((user) => user.status === "Y");
```

#### 4.3.5 예외 처리

- `try/catch`는 예외 발생 가능성이 있는 처리에만 사용한다.
- 일반적인 조건 분기나 입력값 검증에는 사용하지 않는다.
- `catch` 블록은 비워두지 않는다.

```typescript
// good
try {
  const data = JSON.parse(responseText);
} catch (e) {
  console.error(e);
  showAlert("데이터 처리 중 오류가 발생했습니다.");
}

// bad - 일반 검증에 try/catch 금지
try {
  if (userName === "") {
    showAlert("사용자명을 입력하세요.");
  }
} catch (e) {}
```

#### 4.3.6 주석 작성

**함수/훅 주석** (복잡한 로직에만 작성)

```typescript
/**
 * @description 사용자 권한 조회 후 그리드에 바인딩한다.
 * @param searchParam - 조회 조건 (사용자명, 상태)
 * @returns void
 */
const searchUserAuthority = async (searchParam: UserSearchParam) => { ... };
```

**이벤트 핸들러 주석** (비직관적인 처리에만 작성)

```typescript
/**
 * @description 행 선택 변경 시 상세 영역을 갱신한다.
 * @param rowIndex - 선택된 행 인덱스
 */
const handleRowSelect = (rowIndex: number) => { ... };
```

---

## 5. 컴포넌트 구조 표준

화면 컴포넌트의 작성 순서와 역할 구분을 표준화하여, 개발자별 코드 배치 편차를 줄이고 화면별 구조를 일관되게 유지한다.

### 5.1 기본 원칙

- 컴포넌트는 역할별로 영역을 구분하여 작성한다.
- 동일한 성격의 코드는 동일한 영역에 배치한다.
- 이벤트 핸들러와 업무 처리 로직은 구분하되, 단순 로직은 핸들러 내부 작성도 허용한다.
- 컴포넌트 파일은 위에서 아래로 읽을 때 구조가 예측 가능해야 한다.

### 5.2 영역 구성

컴포넌트는 아래 순서로 작성하는 것을 원칙으로 한다.

1. import 영역
2. 타입 / 상수 선언부 (컴포넌트 외부)
3. 상태(State) / 훅(Hook) 선언부
4. 이벤트 핸들러 영역
5. API 호출 영역 (또는 커스텀 훅으로 분리)
6. 함수 영역
7. 렌더링 영역 (return)

#### 5.2.1 import 영역

```typescript
// 1. React 및 외부 라이브러리
import { useState, useEffect, useCallback } from "react";

// 2. 내부 공통 컴포넌트 / 훅
import { useModal } from "@/shared/hooks/useModal";
import { PageLayout } from "@/shared/layouts/PageLayout";

// 3. 도메인 내부 컴포넌트 / 훅
import { UserSearchForm } from "../components/UserSearchForm";
import { UserTable } from "../components/UserTable";
import { useUserSearch } from "../hooks/useUserSearch";

// 4. 타입 / 상수
import type { UserSearchParam } from "../types/UserType";
import { DEFAULT_PAGE_SIZE } from "../constants/USER_STATUS";
```

#### 5.2.2 상태(State) / 훅(Hook) 선언부

화면 전역 상태와 데이터 조회 훅을 선언한다.

```typescript
export default function UserMgmtPage() {
  // 상태 선언
  const [selectedRowIndex, setSelectedRowIndex] = useState(-1);
  const [isInitialized, setIsInitialized] = useState(false);
  const [searchParam, setSearchParam] = useState<UserSearchParam>({
    userName: "",
    status: "",
  });

  // 커스텀 훅
  const { userList, isLoading, refetch } = useUserSearch(searchParam);
  const { openModal, closeModal } = useModal();

  // 초기화 (화면 진입 시 최초 실행)
  useEffect(() => {
    refetch();
    setIsInitialized(true);
  }, []);
```

#### 5.2.3 이벤트 핸들러 영역

화면 컴포넌트에서 발생하는 이벤트에 대한 처리를 작성한다.

- 처리 흐름이 한눈에 파악되도록 작성하고, 로직이 복잡한 경우 함수 영역에 별도 함수를 작성하여 호출한다.
- 핸들러명은 `handle` + 대상 + 동작 형식으로 작성한다.

포함 내용: 조회/등록/삭제/저장/닫기 버튼 클릭 및 기타 컴포넌트 이벤트 처리

```typescript
  const handleSearchClick = () => {
    if (!validateSearchCondition()) return;
    setSearchParam(buildSearchParam());
  };

  const handleSaveClick = async () => {
    if (!validateSaveData()) return;
    await executeSave(buildSaveParam());
  };

  const handleRowSelect = (rowIndex: number) => {
    setSelectedRowIndex(rowIndex);
  };

  const handleModifyClick = () => {
    const selectedUser = userList[selectedRowIndex];
    openModal("UserDetailPopup", { mode: "update", width: 600 }, selectedUser);
  };
```

#### 5.2.4 API 호출 영역

화면에서 조회, 저장 등 백엔드 API를 직접 호출하는 함수를 작성한다.  
단, API 호출 로직이 많거나 재사용 가능한 경우 **커스텀 훅으로 분리**한다.

- API 호출 전 검증 및 파라미터 구성은 이벤트 핸들러 또는 함수 영역에서 수행한다.

```typescript
  const executeSave = async (param: UserSaveParam) => {
    try {
      await userService.saveUser(param);
      showAlert("저장되었습니다.");
      refetch();
    } catch (e) {
      console.error(e);
      showAlert("저장 중 오류가 발생했습니다.");
    }
  };
```

#### 5.2.5 함수 영역

이벤트 처리 및 API 호출에서 공통으로 사용하는 내부 함수를 작성한다.

- 이벤트 핸들러 주변에 관련 함수를 흩어 배치하지 않는다.
- **검증 → 데이터 처리 → 화면 제어 → 보조 함수** 순으로 정리한다.

포함 내용:
- **검증 함수:** 조회 조건 검증, 저장 데이터 검증 등
- **데이터 처리 함수:** 파라미터 구성, 데이터 변환, formatter 등
- **화면 제어 함수:** 영역 표시/숨김, 버튼 활성/비활성 등
- **보조 함수:** 해당 화면 전용 유틸 함수

```typescript
  const validateSearchCondition = (): boolean => {
    if (!searchParam.userName) {
      showAlert("사용자명을 입력하세요.");
      return false;
    }
    return true;
  };

  const buildSearchParam = (): UserSearchParam => ({
    userName: searchParam.userName.trim(),
    status: searchParam.status,
  });

  const toggleDetailArea = (isVisible: boolean) => {
    setIsDetailVisible(isVisible);
  };
```

#### 5.2.6 렌더링 영역 (return)

```typescript
  return (
    <PageLayout title="사용자 관리">
      <UserSearchForm onSearch={handleSearchClick} />
      <UserTable
        data={userList}
        selectedRowIndex={selectedRowIndex}
        onRowSelect={handleRowSelect}
      />
    </PageLayout>
  );
}
```

---

## 6. 화면 개발 패턴 가이드

화면 유형별 공통 개발 패턴을 정의하여, 화면 구조와 처리 흐름을 표준화하고 개발자별 구현 방식 차이를 최소화한다.

### 6.1 조회 화면 패턴

조회 전용 화면의 기본 구조는 다음과 같다.

```
[SearchForm] → 검색 조건 입력 → handleSearchClick
      ↓
[useXxxSearch hook] → API 호출 → 결과 반환
      ↓
[XxxTable] → 결과 렌더링 → handleRowSelect
      ↓
[XxxDetailForm] → 선택 행 상세 표시 (선택적)
```

- 검색 조건은 `useState`로 관리하고, 훅에 파라미터로 전달한다.
- 페이지네이션은 `DEFAULT_PAGE_SIZE` 상수를 사용하고 PageControl 컴포넌트로 처리한다.

### 6.2 등록/수정 화면 패턴

등록·수정 겸용 화면은 `mode` prop으로 동작을 구분한다.

```typescript
type FormMode = "create" | "update" | "view";

interface DetailFormProps {
  mode: FormMode;
  initialData?: UserDetail;
  onSubmit: (data: UserSaveParam) => void;
  onCancel: () => void;
}
```

- `mode === "view"` 일 때는 입력 필드를 읽기 전용으로 처리한다.
- 저장 전 `validate` 함수로 필수값 및 형식 검증을 수행한다.

### 6.3 팝업/모달 화면 패턴

- 팝업 컴포넌트는 `Modal` 접미사를 사용하고 `onClose` / `onConfirm` props를 표준으로 제공한다.
- 팝업 내 데이터는 props로 전달하고, 처리 결과는 `onConfirm` 콜백으로 부모에게 전달한다.

```typescript
interface UserDetailPopupProps {
  isOpen: boolean;
  mode: "create" | "update";
  initialData?: UserDetail;
  onConfirm: (data: UserSaveParam) => void;
  onClose: () => void;
}
```

### 6.4 파일 업/다운로드 패턴

- 파일 업로드는 `Uploader` 접미사 컴포넌트를 사용한다.
- 업로드 결과(파일 ID 등)는 콜백으로 부모 컴포넌트에 전달하여 저장 파라미터에 포함한다.
- 다운로드는 `downloadFile(fileId)` 서비스 함수를 통해 처리한다.

---

## 7. 금지 규칙

화면 개발 시 품질 저하, 가독성 저하, 유지보수성 저하를 유발하는 코드 작성 방식을 제한하여 React 화면 코드의 일관성과 안정성을 확보한다.

### 7.1 기본 원칙

- 금지 규칙에 해당하는 코드는 신규 개발 시 작성하지 않는다.
- 기존 화면 수정 시에도 가능한 범위 내에서 개선한다.

### 7.2 허용하지 않는 코드 패턴

#### 7.2.1 `var` 사용

```typescript
// 금지
var userName = "";

// 권장
const userName = searchParam.userName;
let rowIndex = selectedRowIndex;
```

#### 7.2.2 느슨한 비교 연산 사용

```typescript
// 금지
if (status == "Y") { }

// 권장
if (status === "Y") { }
```

#### 7.2.3 의미 없는 식별자 사용

```typescript
// 금지
let temp = {};
let obj = {};
let data1 = [];

// 권장
const searchParam = {};
const selectedUser = {};
const userList: User[] = [];
```

#### 7.2.4 빈 `catch` 블록 사용

```typescript
// 금지
try { JSON.parse(response); } catch (e) { }

// 권장
try {
  JSON.parse(response);
} catch (e) {
  console.error(e);
  showAlert("데이터 처리 중 오류가 발생했습니다.");
}
```

#### 7.2.5 일반 로직에 `try/catch` 사용

```typescript
// 금지
try {
  if (userName === "") {
    showAlert("사용자명을 입력하세요.");
  }
} catch (e) { }
```

#### 7.2.6 이벤트 핸들러 내 과도한 로직 집중

```typescript
// 금지: 검증 + 파라미터 구성 + API 호출 + 결과 처리 + UI 제어 모두 집중
const handleSaveClick = async () => {
  if (!userName) { showAlert("..."); return; }
  const param = { userName, status, ... }; // 파라미터 직접 구성
  const result = await userService.save(param); // API 직접 호출
  showAlert("저장되었습니다."); // 후처리
  refetch(); // UI 갱신
  closeModal(); // 모달 닫기
};

// 권장: 역할 분리
const handleSaveClick = async () => {
  if (!validateSaveData()) return;
  await executeSave(buildSaveParam());
};
```

#### 7.2.7 하나의 컴포넌트/함수에 과도한 책임 집중

```
// 금지 예시
- 하나의 컴포넌트에서 조회 + 저장 + 팝업 제어 + 파일 업로드 모두 처리
- 하나의 함수에서 검증 + 저장 + 재조회 + 메시지 처리 동시 수행

// 권장 예시
validateSaveData()
buildSaveParam()
executeSave()
handleSaveResult()
```

#### 7.2.8 주석 처리된 죽은 코드 방치

```typescript
// 금지
// const oldSearchUser = () => { ... };

// 권장: 불필요한 코드는 제거. 불가피한 경우 유지 사유 명시
```

#### 7.2.9 사용하지 않는 변수 및 함수 방치

```typescript
// 금지
const tempValue = "";
const unusedHandler = () => {};
```

#### 7.2.10 `any` 타입 남용

TypeScript의 타입 안전성을 해치는 `any` 사용을 금지한다.

```typescript
// 금지
const handleData = (data: any) => { ... };

// 권장
const handleData = (data: UserDetail) => { ... };
// 불가피한 경우 unknown 사용 후 타입 가드 적용
const handleData = (data: unknown) => {
  if (isUserDetail(data)) { ... }
};
```

#### 7.2.11 인라인 스타일 직접 작성

레이아웃 외 스타일은 CSS Module 또는 디자인 시스템 클래스를 사용한다.

```typescript
// 금지
<div style={{ color: "red", fontSize: "14px" }}>...</div>

// 권장
<div className={styles.errorText}>...</div>
```

---

## 8. 기술 스택 표준

React 19 기준 NOVA 시스템의 기술 스택 선택 기준을 정의한다.

### 8.1 빌드 / 프레임워크

- **CRA(Create React App)는 2025.02 공식 deprecated → 신규/리뉴얼 프로젝트에서 사용 금지**

| 상황 | 선택 |
|------|------|
| SSR/SEO/데이터 페칭 필요 | **Next.js (App Router)** — RSC, Server Actions, 라우팅, 캐싱 통합 |
| 웹 표준 중심, 폼/로더 모델 | **Remix / React Router v7** |
| 순수 SPA | **Vite + React** |

### 8.2 상태 관리 전략

상태 유형에 따라 관리 도구를 분리한다.

| 상태 유형 | 권장 도구 | 설명 |
|----------|----------|------|
| **서버 상태** (조회/캐시) | TanStack Query / SWR | 캐시·재검증·낙관적 업데이트 자동화 |
| **클라이언트 전역 상태** | Zustand / Jotai | 가볍고 RSC 친화적 |
| **URL 상태** (검색 조건 등) | router search params (`nuqs`) | 북마크·공유 가능한 상태는 URL로 관리 |
| **로컬 UI 상태** | `useState` / `useReducer` | 컴포넌트 내부 상태 |

> **Redux는 복잡한 도메인 상태 머신이 있을 때만 사용** (RTK + RTK Query)

```typescript
// 서버 상태 — TanStack Query
const { data: userList, isLoading, refetch } = useQuery({
  queryKey: ["userList", searchParam],
  queryFn: () => userService.searchUser(searchParam),
});

// 클라이언트 전역 상태 — Zustand
const { theme, setTheme } = useAppStore();

// URL 상태 — nuqs
const [status, setStatus] = useQueryState("status");
```

### 8.3 데이터 페칭

- **Server Components + `fetch`** — 서버 사이드 데이터 페칭의 1차 수단 (캐싱·중복 제거 자동화)
- **Client 측** — TanStack Query / SWR 사용. **커스텀 `useFetch` 훅을 직접 만들지 않는다.**
- React 19 `use()` 훅으로 Promise / Context를 직접 소비할 수 있다.

```typescript
// Server Component (Next.js App Router)
async function UserListPage() {
  const users = await userService.getList(); // 서버에서 직접 페칭
  return <UserTable data={users} />;
}

// Client Component — TanStack Query
"use client";
function UserSearchPage() {
  const { data, isLoading } = useQuery({ ... });
}
```

### 8.4 폼 처리

Next.js App Router 기준 폼 처리 표준이다.

- **Server Actions (`"use server"`) + `useActionState`** 로 폼 제출/변형 통합
- **`useFormStatus`** 로 제출 상태를 자식 컴포넌트에서 구독
- **`useOptimistic`** 으로 낙관적 업데이트를 선언적으로 처리

```typescript
// Server Action 정의
"use server";
export async function saveUserAction(prevState: FormState, formData: FormData) {
  const result = saveUserSchema.safeParse(Object.fromEntries(formData));
  if (!result.success) return { errors: result.error.flatten() };
  await userService.save(result.data);
  return { success: true };
}

// 클라이언트 폼
"use client";
function UserForm() {
  const [state, formAction, isPending] = useActionState(saveUserAction, null);
  return (
    <form action={formAction}>
      {/* ... */}
      <SubmitButton />
    </form>
  );
}

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>저장</button>;
}
```

### 8.5 로딩 / 에러 처리

- **Suspense + ErrorBoundary** 가 기본 패턴
- `isLoading` boolean을 직접 배선하는 방식은 지양한다.
- 라우트 단위 `loading.tsx`, `error.tsx` (Next.js App Router) 로 처리한다.
- 공통 `<Skeleton>`, `<ErrorFallback>` 컴포넌트를 디자인 시스템에서 제공한다.

```typescript
// 라우트 단위 로딩 (Next.js)
// app/users/loading.tsx
export default function Loading() {
  return <UserListSkeleton />;
}

// 컴포넌트 단위 Suspense
<Suspense fallback={<Skeleton />}>
  <UserDetailPanel userId={selectedId} />
</Suspense>

// 에러 경계
<ErrorBoundary fallback={<ErrorFallback />}>
  <UserMgmtPage />
</ErrorBoundary>
```

### 8.6 스타일링

RSC(React Server Components) 호환성을 고려하여 스타일링 도구를 선택한다.

| 구분 | 권장 | 사유 |
|------|------|------|
| **권장** | Tailwind CSS | RSC 완전 호환, 빌드 타임 처리 |
| **권장** | CSS Modules (`.module.scss`) | RSC 완전 호환, 범위 격리 |
| **권장** | vanilla-extract | 타입 안전 정적 CSS |
| **지양** | Emotion / styled-components | Runtime CSS-in-JS → RSC와 마찰 큼 |

```typescript
// 권장 — CSS Modules
import styles from "./user-list.module.scss";
<div className={styles.container}>...</div>

// 권장 — Tailwind
<div className="flex items-center gap-2 p-4">...</div>

// 금지 — Runtime CSS-in-JS (RSC 환경에서 동작 보장 불가)
// import styled from "styled-components";
```

> **Headless UI 패턴**: Radix UI / Ark / React Aria 등 동작만 제공하는 헤드리스 컴포넌트 위에 스타일 어댑터를 씌우는 방식을 권장한다.

### 8.7 타입 & 경계 검증

- TypeScript 사용을 기본 전제로 한다.
- **시스템 경계(API 응답, 폼 입력, URL 파라미터)** 에서는 런타임 스키마 검증을 수행한다.
- **Zod** 를 표준 검증 라이브러리로 사용한다.

```typescript
// 스키마 정의 — 타입과 검증을 함께
import { z } from "zod";

export const userSearchSchema = z.object({
  userName: z.string().min(1, "사용자명을 입력하세요."),
  status: z.enum(["Y", "N", ""]),
  pageSize: z.number().default(20),
});

export type UserSearchParam = z.infer<typeof userSearchSchema>;

// API 응답 검증
const result = userSearchSchema.safeParse(rawInput);
if (!result.success) {
  console.error(result.error.flatten());
  return;
}
const validInput = result.data;
```

### 8.8 React 19 주요 변경사항

React 19 도입 시 아래 변경사항을 숙지하고 적용한다.

| 항목 | 변경 내용 |
|------|----------|
| **`forwardRef` 불필요** | React 19부터 `ref`가 일반 prop으로 전달됨 — `forwardRef` 래핑 제거 가능 |
| **React Compiler** | 도입 시 `useMemo` / `useCallback` / `React.memo` 수동 최적화 거의 불필요 |
| **문서 메타데이터** | `<title>`, `<meta>`, `<link>` React 19 내장 지원 — `react-helmet` 제거 가능 |
| **리소스 힌트** | `preload`, `preinit`, `prefetchDNS` 등 리소스 힌트 API 내장 활용 |

```typescript
// React 19 이전
const Input = forwardRef<HTMLInputElement, InputProps>((props, ref) => (
  <input ref={ref} {...props} />
));

// React 19 이후 — forwardRef 불필요
function Input({ ref, ...props }: InputProps & { ref?: React.Ref<HTMLInputElement> }) {
  return <input ref={ref} {...props} />;
}

// React 19 문서 메타데이터 내장
function UserMgmtPage() {
  return (
    <>
      <title>사용자 관리</title>
      <meta name="description" content="사용자 권한 관리 화면" />
      {/* 페이지 내용 */}
    </>
  );
}
```

---

## 9. MFE 설계 가이드

NOVA 시스템 MFE(Micro Frontend) 구조에서의 설계 원칙과 규칙을 정의한다.

### 9.1 경계 설계

- **도메인 기반 분할** (Conway's Law — 팀 구조와 시스템 구조를 일치시킴)
- 1개 MFE = 1팀 독립 배포 단위
- **공유 디자인 시스템** vs **도메인 코드** 를 명확히 분리한다.

```
nova-shell (Shell 앱)
├── nova-common-frontend       # 공유 디자인 시스템, 공통 컴포넌트
├── nova-billing-frontend      # 빌링 도메인 MFE
├── nova-user-frontend         # 사용자 도메인 MFE
└── nova-interaction-frontend  # 인터랙션 도메인 MFE
```

### 9.2 통합 전략

| 방식 | 기술 | 적합 상황 |
|------|------|----------|
| **Run-time 통합** | Module Federation 2.0 (Webpack) | 생태계 성숙, 타입 지원 |
| **Run-time 통합** | Native Federation (Vite) | ESM 네이티브 환경 |
| **Server 조합** | Next.js Multi-Zones | SSR/RSC 친화, App Router |
| **표준 기반** | Web Components + Import Maps | 프레임워크 중립 |

> RSC를 사용하는 MFE는 "서버 경계"가 추가 관심사 → **Next.js Multi-Zones** 또는 독립 배포 후 Gateway 조합을 권장한다.

### 9.3 상태 관리 규칙

**원칙: 상태는 MFE 내부에 격리한다.**

| 계층 | 소유자 | 방식 |
|------|--------|------|
| **전역 공유** (인증/테마/권한) | Shell | Context 또는 Observable로 배포 |
| **도메인 간 동기화** | 이벤트 버스 | 상태 공유 ≠ 상태 복제 — 이벤트로 전달 |
| **MFE 로컬 상태** | 각 MFE | Zustand / Jotai 자유 선택 |

- **스토어 공유는 안티패턴** — MFE 간 직접 스토어 공유 금지 (결합도 폭증)

### 9.4 이벤트 버스 (MFE 간 통신)

- MFE 간 직접 함수 호출 금지 → **Pub/Sub 비동기 통신** 사용
- 구현: `CustomEvent` + `BroadcastChannel`, RxJS Subject, 전용 EventBus

**이벤트 명명 규약:** `도메인.대상.동작` 형식

```typescript
// 이벤트 발행
window.dispatchEvent(new CustomEvent("cart.item.added", {
  detail: { itemId: "12345" }
}));

// 이벤트 구독
window.addEventListener("cart.item.added", (e: CustomEvent) => {
  const { itemId } = e.detail;
  // itemId로 필요한 데이터 조회
});
```

**이벤트 설계 규칙:**

- **이벤트 스키마 버전 관리** — Zod / TypeScript로 Contract as Code
- **페이로드 최소화** — ID만 전달, 수신 측에서 필요 데이터 조회
- **Observability 필수** — 이벤트 로그 / 트레이싱 연동

```typescript
// Zod로 이벤트 스키마 정의 (Contract as Code)
export const cartItemAddedSchema = z.object({
  itemId: z.string(),
  timestamp: z.number(),
});
export type CartItemAddedPayload = z.infer<typeof cartItemAddedSchema>;
```

### 9.5 MFE 공통 플랫폼

| 영역 | 책임 | 제공 방식 |
|------|------|----------|
| **디자인 시스템** | Shell / 공통팀 | npm 패키지, 버전 고정, RSC 호환 스타일링 |
| **인증/권한** | Shell 주입 | MFE는 소비만 (Context / prop으로 전달) |
| **에러 경계** | MFE 단위 격리 | 각 MFE에 `<ErrorBoundary>` 적용 |
| **로깅/모니터링** | 공통 SDK | correlation ID로 MFE 간 추적 |
| **i18n / 피처 플래그** | 플랫폼 레벨 | 공통 훅으로 제공 |

### 9.6 런타임 성능

- **React 단일 인스턴스 필수** — RSC/Hooks 상태 공유 일관성을 위해 React는 반드시 단일 인스턴스로 유지
- Module Federation `shared` 옵션으로 React / 디자인 시스템 중복 로딩 방지

```javascript
// webpack.config.js — Module Federation shared 설정 예시
shared: {
  react: { singleton: true, requiredVersion: "^19.0.0" },
  "react-dom": { singleton: true, requiredVersion: "^19.0.0" },
}
```

---

## 10. 개발자 경험 (DX)

개발 생산성과 코드 품질을 높이기 위한 개발 환경 표준을 정의한다.

### 10.1 절대 경로 import

`tsconfig.json`의 `paths` 설정으로 절대 경로 import를 사용한다.

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@shared/*": ["./src/shared/*"],
      "@domains/*": ["./src/domains/*"]
    }
  }
}
```

```typescript
// bad — 상대 경로 (depth가 깊어질수록 관리 어려움)
import { useModal } from "../../../shared/hooks/useModal";

// good — 절대 경로
import { useModal } from "@shared/hooks/useModal";
```

### 10.2 API 모킹 (MSW)

개발/테스트 환경에서 **Mock Service Worker(MSW)** 로 API를 모킹한다.

```typescript
// src/mocks/handlers/userHandlers.ts
import { http, HttpResponse } from "msw";

export const userHandlers = [
  http.get("/api/users", ({ request }) => {
    const url = new URL(request.url);
    const status = url.searchParams.get("status");
    return HttpResponse.json({
      data: mockUserList.filter((u) => !status || u.status === status),
    });
  }),

  http.post("/api/users", async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: crypto.randomUUID(), ...body }, { status: 201 });
  }),
];
```

### 10.3 테스트 전략

| 계층 | 도구 | 범위 |
|------|------|------|
| **단위 테스트** | Vitest | 유틸 함수, 커스텀 훅, 순수 로직 |
| **컴포넌트 테스트** | Vitest + React Testing Library | 컴포넌트 렌더링, 인터랙션 |
| **E2E 테스트** | Playwright | 주요 사용자 플로우 |
| **시각적 테스트** | Storybook (Chromatic) | 컴포넌트 UI 회귀 감지 |

```typescript
// 컴포넌트 테스트 예시 (Vitest + RTL)
import { render, screen, fireEvent } from "@testing-library/react";
import { renderWithProviders } from "@/test/utils";

describe("UserSearchForm", () => {
  it("사용자명 미입력 시 검색 버튼 비활성화", () => {
    renderWithProviders(<UserSearchForm onSearch={vi.fn()} />);
    expect(screen.getByRole("button", { name: "조회" })).toBeDisabled();
  });

  it("사용자명 입력 후 조회 버튼 클릭 시 onSearch 호출", async () => {
    const onSearch = vi.fn();
    renderWithProviders(<UserSearchForm onSearch={onSearch} />);
    await userEvent.type(screen.getByLabelText("사용자명"), "홍길동");
    await userEvent.click(screen.getByRole("button", { name: "조회" }));
    expect(onSearch).toHaveBeenCalledWith({ userName: "홍길동", status: "" });
  });
});
```

**테스트 공통 유틸 제공:**

```typescript
// src/test/utils.tsx
export function renderWithProviders(ui: ReactElement, options?: RenderOptions) {
  const queryClient = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={queryClient}>
      {ui}
    </QueryClientProvider>,
    options
  );
}
```

### 10.4 Storybook

- **Storybook 8+** (CSF3 형식, Vitest 통합)으로 컴포넌트를 독립 개발하고 문서화한다.
- 공유 컴포넌트(`shared/components`)는 반드시 Storybook story를 작성한다.

```typescript
// UserSearchForm.stories.tsx
import type { Meta, StoryObj } from "@storybook/react";
import { UserSearchForm } from "./UserSearchForm";

const meta: Meta<typeof UserSearchForm> = {
  component: UserSearchForm,
  title: "Domains/User/UserSearchForm",
};
export default meta;

type Story = StoryObj<typeof UserSearchForm>;

export const Default: Story = {
  args: { onSearch: () => {} },
};

export const WithInitialValues: Story = {
  args: {
    onSearch: () => {},
    initialValues: { userName: "홍길동", status: "Y" },
  },
};
```

---

## 11. 참고자료

### 8.1 WebSquare → React 컴포넌트 대응표

| WebSquare 컴포넌트 | 식별자 | React 대응 |
|-------------------|--------|-----------|
| Button / Trigger / Anchor | `btn` | `<Button>` (디자인 시스템) |
| InputBox | `ibx` | `<Input>` / `<TextField>` |
| SelectBox | `sbx` | `<Select>` / `<Dropdown>` |
| CheckBox | `cbx` | `<Checkbox>` |
| Radio | `rad` | `<RadioGroup>` |
| Textarea | `txa` | `<Textarea>` |
| InputCalendar | `ica` | `<DatePicker>` |
| GridView | `grd` | `<DataGrid>` / `<Table>` |
| DataList | `dlt` | `useState` + 배열 상태 |
| DataMap | `dma` | `useState` + 객체 상태 |
| Submission | `sbm` | `useQuery` / `useMutation` (React Query) |
| WFrame / PageFrame | `wfm` | 하위 컴포넌트 / MFE Remote Component |
| FloatingLayer | `flt` | `<Modal>` / `<Dialog>` |
| TabControl | `tac` | `<Tabs>` |
| TreeView | `trv` | `<TreeView>` |
| PageControl | `pgc` | `<Pagination>` |
| Output / span | `opt` / `spn` | `<span>` / `<Typography>` |

### 8.2 관련 문서

- [WebSquare UI 개발 표준 가이드](./wsq-ui-name-rule.md)
- NOVA React 공통 컴포넌트 라이브러리 문서 (내부)
- React 공식 문서: https://react.dev
