# UI 개발 표준 가이드

---

## 목차

1. [개요](#1-개요)
2. [프로젝트 구조 및 파일 생성 규칙](#2-프로젝트-구조-및-파일-생성-규칙)
3. [UI 코딩 표준](#3-ui-코딩-표준)
4. [JavaScript 작성 표준](#4-javascript-작성-표준)
5. [스크립트 구조 표준](#5-스크립트-구조-표준)
6. [화면 개발 패턴 가이드](#6-화면-개발-패턴-가이드-작성중)
7. [금지 규칙](#7-금지-규칙)
8. [참고자료](#8-참고자료)

---

## 1. 개요

### 1.1 목적

본 가이드는 NOVA 시스템 UI 개발 시 화면 스크립트 작성 기준과 UI 코딩 규칙을 표준화하여, 개발 생산성 향상과 코드 품질의 일관성 확보, 유지보수성 향상을 목적으로 한다.

또한 개발자 간 구현 방식의 편차를 최소화하고, 공통된 개발 패턴을 기반으로 안정적인 UI 개발 환경을 제공한다.

### 1.2 적용 범위

본 가이드는 다음 대상에 적용한다.

- WebSquare 기반 UI 화면(XML) 개발
- 컴포넌트 ID 및 객체 명명
- 화면 스크립트(JavaScript) 작성
- 이벤트 처리 및 화면 로직 구현

### 1.3 적용 원칙

- 본 가이드는 신규 개발 화면에 우선 적용한다.
- 기존 화면 수정 시에도 가능한 범위 내에서 준수한다.
- 표준 예외가 필요한 경우 사유를 명확히 기록한다.

---

## 2. 프로젝트 구조 및 파일 생성 규칙

### A. NOVA 시스템 및 선행시스템

| Name | Description |
|------|-------------|
| `(시스템)-common-frontend` | 시스템 단위로 구성 · 배포 단위 |
| `common` | NOVA 공통 CSS, font, JavaScript 파일 저장 디렉터리의 상위 디렉터리. `common-frontend` 프로젝트의 폴더를 **링크**하여 사용 |
| `+ assets` | 공통에서 사용하는 리소스 파일 |
| `+ css` / `+ font` / `+ images` | CSS, font, 이미지 파일 저장. 사용 용도에 따라 하위 디렉터리 생성 |
| `+ gcc` | Global Common Component 파일. UI 공통 관련 파일 |
| `+ js` | JS 라이브러리 파일 |
| `+ pcc` | Page Common Component 파일. 페이지에서 사용하는 파일 |
| `+ sample` | 공통 샘플 파일 |
| `+ template` | 디자인킷 Template 파일 (Studio Design System에서만 사용) |
| `+ udc` | User-Defined Component (UDC) 파일 |
| `common_(시스템명)` | common 폴더의 공통 기능 외 **시스템별 전용 공통 기능** 정의 디렉터리 |
| `+ global` | 공통 데이터 관련 모음. 통신 및 공통 데이터 관련 폴더 |
| `+ layer` | 시스템 공통 Header, Footer 소스 파일 등 화면 구성 파일 모음 |
| `+ main` | Shell 및 로그인 화면 파일, 공통 메시지 창, 팝업 창 공통 소스 파일 |
| `_wpack_` | 빌드된 업무 화면 저장 폴더 (자동 생성). XML 파일만 빌드 |
| `WEB-INF` | WebSquare 엔진 및 관련 JAVA Library, Web & Spring Framework 설정 파일 |
| `websquare` | WebSquare 엔진에서 사용하는 리소스 및 설정 파일 |

### B. MFE 도메인별 프로젝트 구성 정보

| Name | Description |
|------|-------------|
| `(시스템)-(MFE 도메인명)-frontend` | 도메인 단위로 구성 · 배포 단위 |
| `common_(도메인명)` | **도메인별 전용 공통 기능** 정의. 도메인 공통 CSS, font, JS 파일 저장 상위 디렉터리 |
| `+ assets` | 도메인 공통에서 사용하는 리소스 파일 |
| `+ css` / `+ font` / `+ images` | 도메인 공통 CSS, font, 이미지 파일 저장 |
| `+ gcc` | 도메인 Global Common Component 파일. 확장자는 `.xml`로 생성 |
| `+ pcc` | 도메인 Page Common Component 파일 |
| `+ udc` | User-Defined Component (UDC) 파일. **타 도메인에서 작성된 UDC는 개발 시 스튜디오 서버를 통해 로딩** |
| `ui` | 화면 소스 파일(XML) 저장 |
| `_wpack_` | 빌드된 업무 화면 저장 폴더 (자동 생성). XML 파일만 빌드 |
| `WEB-INF` | WebSquare 엔진 및 관련 JAVA Library, 설정 파일 (로컬 개발의 경우만 존재) |
| `websquare` | WebSquare 엔진에서 사용하는 리소스 및 설정 파일 (로컬 개발의 경우만 존재) |

### C. 명명 규칙 (케밥 케이스)

| 구분 | 규칙 | 예제 |
|------|------|------|
| **프로젝트** | `(system)-(domain 또는 솔루션)-frontend` | `nova-common-frontend`<br>`nova-billing-frontend`<br>`nova-shared-bizservice-frontend`<br>`nova-shared-common-frontend`<br>`aieco-shared-common-frontend` |
| **하위 폴더** | SSF L2 Component명 (영문 소문자) | `ui` / `+ interaction-management` |
| **파일 - 업무화면** | `(도메인약어)-(업무명 또는 화면명)-(화면구분).xml`<br>- `m` : 메인 화면<br>- `p` : 팝업 화면<br>- `s` : 서브 화면 (WFrame) | `pty-councel-wireless-m.xml` |
| **파일 - MFE 공개 화면** | `(도메인약어)-(업무명 또는 화면명)-(화면구분)-public.xml` | `pty-councel-wireless-m-public.xml` |
| **파일 - FE API** | `(도메인약어)-(업무명 또는 화면명)-u.xml` | `pty-councel-wireless-u.xml` |
| **파일 - UDC** | `(도메인약어)-(컴포넌트명).xml` | `shr-page-list-area.xml` |

---

## 3. UI 코딩 표준

### 3.1 컴포넌트 명명 규칙

#### 3.1.1 컴포넌트 ID 명명 규칙 정의

- 컴포넌트 ID는 `<컴포넌트 식별자>_<컴포넌트명>` 형식으로 한다.
- 컴포넌트 식별자는 컴포넌트의 종류 식별을 위해 ID 맨 앞에 작성하며 **영문 소문자 3자리**로 한다.
- 컴포넌트명은 **영문 대소문자, 숫자만** 허용한다.
- 컴포넌트명의 첫 글자는 소문자로 시작하고, 2개 이상의 단어가 연결되는 경우 단어의 첫 글자를 대문자로 작성한다. (**camelCase**)
- 컴포넌트 ID에 사용되는 단어는 **표준 단어의 조합**으로 의미 있는 이름을 사용해야 한다.

> **참고:** WebSquare Studio에서 컴포넌트 생성 시 자동으로 ID(식별자 + `_` + 기본 ID + 일련번호, 예: `btn_input1`)를 생성한다.

#### 3.1.2 컴포넌트 식별자

| 컴포넌트명 | 식별자 | 설명 | 명명 예제 |
|-----------|--------|------|----------|
| AutoComplete | `acb` | 입력된 텍스트에 따라 자동 완성 기능을 제공하는 SelectBox 확장 컴포넌트 | `acb_searchKeyword` |
| AliasDataList | `adl` | 부모 WFrame의 DataList를 참조하여 사용할 수 있도록 하는 컴포넌트 | `adl_billSection` |
| AliasDataMap | `adm` | 부모 WFrame의 DataMap을 참조하여 사용할 수 있도록 하는 컴포넌트 | `adm_billMst` |
| Trigger, Anchor, Button | `btn` | 버튼 기능 용도로 사용하는 컴포넌트 | `btn_save`, `btn_insert` |
| InputCalendar | `ica` | InputBox 옆 버튼으로 달력 창을 표시하고 날짜를 선택하는 컴포넌트 | `ica_startDate` |
| Calendar | `cal` | 달력을 보여주고 날짜를 선택하는 컴포넌트 | `cal_applcDate` |
| CheckBox | `cbx` | 선택 대상 항목을 선택 박스와 함께 표시하고 선택하는 컴포넌트 | `cbx_abolYn` |
| CheckCombobox | `ccb` | CheckBox와 SelectBox를 혼합해 여러 항목을 선택하는 컴포넌트 | `ccb_acptTpCd` |
| FusionChart, FwBulletChart, FwFunnelChart 등 | `cht` | Fusion Chart에서 제공하는 다양한 유형의 차트 컴포넌트 | `cht_aplyStat1` |
| DataList | `dlt` | 다 건의 데이터를 리스트 형태로 관리하고 추가/수정/삭제하는 컴포넌트 | `dlt_billSection` |
| DataMap | `dma` | 단 건의 데이터를 Key & Value 형태로 관리하는 컴포넌트 | `dma_billMst` |
| DatePicker | `dpk` | 모바일 전용 달력 컴포넌트 (터치/드래그 이벤트로 날짜 선택) | `dpk_billYmd` |
| Editor | `edt` | 웹 에디터(CKEditor)로 다양한 텍스트 편집 기능을 제공하는 컴포넌트 | `edt_reqDetail` |
| FloatingLayer | `flt` | 팝업 형태로 새로운 창을 생성하며 이동 및 제어가 가능한 컴포넌트 | `flt_custMst` |
| Fliptoggle | `ftg` | 터치 드래그를 통해 on/off를 토글하는 모바일용 컴포넌트 | `ftg_selBillYn` |
| Generator | `gen` | 특정 컴포넌트를 반복해서 동적으로 추가/삭제하는 컴포넌트 | `gen_menuType` |
| GridView | `grd` | 다 건의 데이터를 테이블 형식으로 표시하고, 정렬/필터링/그룹핑하는 컴포넌트 | `grd_billSection` |
| GridLayout | `gdl` | UI 컴포넌트를 그리드 형태로 배치하는 컴포넌트 | `gdl_sectionInfo` |
| Group | `grp` | UI 컴포넌트를 그룹화하여 표시하는 컴포넌트 | `grp_custMst` |
| Iframe | `ifm` | 다른 웹 페이지를 현재 페이지에 로딩하는 컴포넌트 | `ifm_billDetail1` |
| Image | `img` | 이미지를 표시하는 컴포넌트 | `img_subTitle` |
| InputBox | `ibx` | 사용자로부터 데이터를 입력받는 컴포넌트 | `ibx_custNo` |
| LinkedDataList | `ldt` | DataList의 데이터를 필터링하거나 정렬하여 표시하는 컴포넌트 | `ldt_acptTypeCd` |
| Multiupload | `mpd` | 여러 파일을 한 번에 업로드하는 컴포넌트 | `mpd_attachFile` |
| MultiSelect | `msb` | 여러 항목을 선택할 수 있는 드롭다운 형태의 컴포넌트 | `msb_selBillCd` |
| Output | `opt` | 문자열을 출력하는 컴포넌트 | `opt_aplySeq` |
| PageControl | `pgc` | 페이지 이동용 UI를 제공하는 컴포넌트 | `pgc_billMst` |
| PageFrame | `pfm` | WebSquare 페이지 안에 다른 페이지나 UDC를 포함시키는 컨테이너 컴포넌트 | `pgf_userInfo` |
| PageList | `pgl` | 페이지 수와 선택 인터페이스를 제공하는 컴포넌트 | `pgl_custMst` |
| Radio | `rad` | 선택 항목 중 1개를 선택하는 컴포넌트 | `rad_selBillCd` |
| Submission | `sbm` | 서버와 데이터 통신을 위한 모듈 (동기/비동기 통신 지원) | `sbm_custMstInsert` |
| SelectBox | `sbx` | 단일 선택을 위한 드롭다운 리스트 컴포넌트 | `sbx_atmp` |
| Secret | `sct` | 비밀번호 입력을 위한 입력박스 (입력 문자 비표시) | `sct_password` |
| SlideHide | `shd` | 슬라이딩을 통해 특정 레이어를 숨기거나 표시하는 컴포넌트 | `shd_menu` |
| Spinner | `spi` | 상하 화살표 버튼으로 값을 입력하는 컴포넌트 | `spi_aplySeq` |
| span | `spn` | HTML span 태그와 동일한 기능의 텍스트 출력 컴포넌트 | `spn_authorityCnt` |
| Switch | `swh` | 각 상황에 맞는 화면을 출력하는 컴포넌트 | `swh_billSection` |
| Tab | `tab` | TabControl 컴포넌트 안에 생성된 각 탭 | `tab_person` |
| TabControl | `tac` | 탭 형식의 다중 WebSquare 페이지를 출력하는 컴포넌트 | `tac_rearch` |
| TableLayout | `tbl` | 테이블 형식의 레이아웃을 구성하는 컴포넌트 | `tbl_billDetail` |
| Tag | `tag` | HTML 태그를 표현하는 컴포넌트 | `tag_needle` |
| TreeView | `trv` | 계층형 데이터를 트리 형태로 출력하는 컴포넌트 | `trv_orgInfo` |
| Textarea | `txa` | 여러 줄의 텍스트 입력을 지원하는 컴포넌트 | `txa_billDetail` |
| Textbox | `tbx` | 텍스트를 출력하는 컴포넌트 | `tbx_title` |
| Upload | `upd` | 서버 전송할 파일을 선택하고 전송하는 컴포넌트 | `upd_attach1` |
| WindowContainer | `wdc` | 여러 윈도우를 생성하고 표시·제어하는 컨테이너 컴포넌트 | `mdi_main` |
| WFrame | `wfm` | WebSquare 페이지 안에 다른 페이지를 포함시키는 컨테이너 컴포넌트 | `wfm_custDetail1` |

---

## 4. JavaScript 작성 표준

### 4.1 네이밍 규칙

#### 4.1.1 함수 명명 규칙

- **기본 규칙:** 동사 + 명사형 단어로 정의하며 영문 대소문자만 허용한다. (**camelCase** 사용)
- 함수명을 통해 용도를 추측할 수 있어야 한다.
- **적용 사례:** `searchPersonAuthority`, `getPersonAuthority`, `saveAuthority`, `deleteAuthority`

#### 4.1.2 변수 명명 규칙

- **기본 규칙:** camelCase를 사용하며 변수명을 통해 저장될 데이터를 추측할 수 있어야 한다.
- **적용 사례:** `codeGrpCd`, `billAplySt`, `searchParam`, `customerName`, `selectedRowIndex`, `isValid`
- **금지:** `a`, `temp`, `obj`, `list1`

#### 4.1.3 상수 명명 규칙

- **기본 규칙:** 대문자 + 언더스코어 사용.
- **적용 사례:** `DEFAULT_PAGE_SIZE`, `MAX_ROW_COUNT`, `MESSAGE_SAVE_SUCCESS`

### 4.2 선언 규칙

#### 4.2.1 함수 선언

- 함수명은 함수 명명 규칙에 맞게 작성한다.
- 화면 스크립트 함수는 **`scwin` 객체 안에 선언**해야 한다.
- 하나의 함수는 하나의 역할만 수행한다. (함수가 길어질 경우 역할 단위로 분리)
- 컴포넌트에 바인딩되는 이벤트 핸들러 함수는 WebSquare Studio 자동 생성 네이밍 규칙을 따르고 임의로 변경하지 않는다.

```javascript
scwin.btn_search_onclick = function () {
    if (!scwin.validateSearchCondition()) return;
    scwin.executeSearch();
};

scwin.executeSearch = function () {
    nova.sbm.execute(sbm_searchUser);
};
```

#### 4.2.2 전역 변수 선언

- 업무 UI 소스 내의 전역 변수들은 스크립트 최상단, `scwin` 객체 안에 선언해야 한다.

```javascript
/**
 * 마지막에 선택한 Row Index (전역 변수)
 */
scwin.idxRow = 0;

scwin.grd_groupView_onrowindexchange = function (row, oldRow) {
    scwin.idxRow = row;
};
```

#### 4.2.3 로컬 변수 선언

- 함수 내에서 사용하는 로컬 변수들은 변수명 앞에 `let` 또는 `const`를 선언해야 한다.
- `const` 우선 사용하고 재할당 시 `let` 사용한다. (**`var` 사용 금지**)
- 변수는 사용 직전에 선언한다.

> **주의:** 변수 선언 없는 경우 `window` 객체 하위의 전역 변수로 생성됨.

```javascript
scwin.btn_modify_onclick = function () {
    // selectedData, data, options 변수는 함수 내에서만 존재하는 로컬 변수
    const selectedData = dlt_fileGroup.getRowJSON(dlt_fileGroup.getRowPosition());
    const data = {
        data: selectedData,
        mode: "update",
        callbackFn: "scwin.modCallback"
    };
    const options = {
        id: "FilegroupPop",
        popupName: "파일 그룹 설정",
        modal: true,
        width: 600,
        height: 344
    };
    nova.win.openPopupPromise("/ui/party-mgmt/in-out-user-info-mgmt/user-contact-mgmt-p.xml", options, data);
};
```

#### 4.2.4 전역 상수 선언

- 상수명은 **영문 대문자 + 언더스코어(`_`)** 를 사용하여 작성해야 한다.
- 업무 UI 소스 내의 상수는 스크립트 상단 `scwin` 객체 안에 선언해야 한다.

```javascript
scwin.MAX_REGISTER_COUNT = 30;
```

### 4.3 코드 작성 규칙

#### 4.3.1 코드 스타일

- 한 줄에 하나의 문장을 작성한다.
- 중첩된 문장에서는 상위 문장의 시작에서 들여쓰기를 해야 한다.
- 불필요한 코드 작성 금지 → 사용하지 않는 변수, 함수, 주석 처리된 코드는 제거한다.
- 문자열 구성 시 문자열 연결 대신 **템플릿 리터럴**을 사용한다.

```javascript
// bad
function sayHi(name) { return 'How are you, ' + name + '?'; }

// good
function sayHi(name) { return `How are you, ${name}?`; }
```

#### 4.3.2 타입 변환

**String 형변환**

```javascript
// bad
const totalScore = new String(this.reviewScore); // typeof → "object"
const totalScore = this.reviewScore + '';
const totalScore = this.reviewScore.toString();

// good
const totalScore = String(this.reviewScore);
```

**Number 형변환**

```javascript
// bad
const val = new Number(inputValue);
const val = +inputValue;
const val = parseInt(inputValue); // 기수(radix) 생략

// good
const val = Number(inputValue);
const val = parseInt(inputValue, 10);
```

**Boolean 형변환**

```javascript
// bad
const hasAge = new Boolean(age);

// good
const hasAge = Boolean(age);

// best
const hasAge = !!age;
```

#### 4.3.3 배열

```javascript
// 배열 생성: 리터럴 구문 사용
const items = [];           // good (new Array() 금지)

// 항목 추가: Array#push 사용
someStack.push('abracadabra');  // good (직접 인덱스 할당 금지)

// 배열 복사: 스프레드 연산자 사용
const itemsCopy = [...items];   // good

// 반복 가능한 객체 → 배열 변환
const nodes = [...foo];         // best
const nodes = Array.from(foo);  // good

// 유사 배열 객체 변환
const arr = Array.from(arrLike);    // good (Array.prototype.slice.call 금지)

// 반복 가능한 객체 매핑
const baz = Array.from(foo, bar);   // good ([...foo].map(bar) 금지)
```

#### 4.3.4 제어문 작성

**조건문**

- 비교 연산은 `===`, `!==`를 사용한다. (`==`, `!=` 사용 금지)
- 중첩된 조건문을 최소화한다.

**반복문**

- 단순 반복은 `for`문을 사용한다.
- 배열 처리 시 `forEach`를 사용한다.
- 반복문 내 중첩 로직은 최소화한다.

```javascript
for (let i = 0; i < list.length; i++) {
    const item = list[i];
}

list.forEach(item => {
    // 처리
});
```

#### 4.3.5 예외 처리

- `try/catch`는 예외 발생 가능성이 있는 처리에만 사용한다.
- 일반적인 조건 분기나 데이터 검증에는 사용하지 않는다.
- `catch` 블록은 비워두지 않는다.

```javascript
try {
    const data = JSON.parse(response);
} catch (e) {
    console.error(e);
    nova.win.alert("데이터 처리 중 오류가 발생했습니다.");
}
```

#### 4.3.6 주석 작성

**함수 주석**

| 태그 | 설명 |
|------|------|
| `@method` | 함수 타입 식별자 |
| `@name` | 함수 이름 지정 |
| `@description` | 기능 요약 설명 |
| `@param` | 매개변수 타입과 설명 |
| `@returns` | 반환값 타입과 설명 |
| `@exception` | 예외 설명 |
| `@example` | 사용 예시 |

```javascript
/**
 * @method
 * @name alert
 * @description Alert 메시지 창을 호출한다.
 * @param {String} messageStr 메시지
 * @param {String} closeCallbackFncName 콜백 함수명
 * @param {Object} opts 팝업 옵션
 * @returns {String} Context가 포함된 파일 경로
 * @exception
 * @example
 * scwin.alert("우편번호를 선택하시기 바랍니다.");
 * scwin.alert("우편번호를 선택하시기 바랍니다.", "scwin.alertCallBack");
 */
```

**이벤트 주석**

| 태그 | 설명 |
|------|------|
| `@event` | 이벤트 타입 식별자 |
| `@name` | 이벤트 이름 지정 |
| `@description` | 이벤트 설명 |
| `@param` | 매개변수 타입과 설명 |

```javascript
/**
 * @event
 * @name btn_confirm_onclick
 * @description confirm창의 clickValue를 확인하여 팝업창을 닫거나, 오류를 출력한다.
 * @param {Object} e 이벤트 정보 객체
 */
```

---

## 5. 스크립트 구조 표준

화면 스크립트의 작성 순서와 역할 구분을 표준화하여, 개발자별 코드 배치 편차를 줄이고 화면별 구조를 일관되게 유지한다.

### 5.1 기본 원칙

- 화면 스크립트는 역할별로 영역을 구분하여 작성한다.
- 동일한 성격의 함수는 동일한 영역에 배치한다.
- 이벤트 핸들러와 업무 처리 로직은 구분하되, 단순 로직은 이벤트 핸들러 내부 작성도 허용한다.
- 화면 파일은 위에서 아래로 읽을 때 구조가 예측 가능해야 한다.
- 화면마다 함수 배치 방식이 달라지지 않도록 공통 구조를 따른다.

### 5.2 영역 구성

화면 스크립트는 아래 순서로 작성하는 것을 원칙으로 한다.

1. 전역변수 선언부
2. 초기화 영역
3. 컴포넌트 이벤트 처리 영역
4. 서비스 호출 영역
5. 함수 영역

#### 5.2.1 전역변수 선언부

화면 전역에서 상태를 유지해야 하는 값을 선언한다.

- 상태 유지가 필요한 값만 선언한다.
- 전역변수는 스크립트 상단 `scwin` 객체에 선언한다.

```javascript
scwin.selectedRowIndex = -1;
scwin.isInitialized = false;
scwin.popupMode = "";
```

#### 5.2.2 초기화 영역

화면 로딩 시 최초 수행되는 처리 로직을 작성한다.

포함 내용: 화면 진입 공통 함수 호출, 공통 코드 조회 및 컴포넌트 바인딩, 기본값 설정, 초기 UI 상태 설정, 초기 데이터 설정, 최초 포커스 설정

#### 5.2.3 컴포넌트 이벤트 처리 영역

화면 컴포넌트에서 발생하는 이벤트에 대한 처리 절차를 작성한다.

- 이벤트 처리의 흐름을 한눈에 파악할 수 있도록 작성하고, 로직이 복잡한 경우 함수 영역에 별도 함수를 작성하여 호출한다.
- 컴포넌트 이벤트 핸들러는 WebSquare Studio 자동 생성 규칙을 유지한다. (`scwin.컴포넌트ID_이벤트명`)

포함 내용: 조회/등록/삭제/저장/인쇄/엑셀/닫기 버튼 클릭 및 기타 컴포넌트 이벤트 처리

```javascript
scwin.btn_search_onclick = function () {
    if (!scwin.validateSearchCondition()) { return; }
    scwin.setSearchParam();
    scwin.executeSearch();
};

scwin.btn_save_onclick = function () {
    if (!scwin.validateSaveData()) { return; }
    scwin.setSaveParam();
    scwin.executeSave();
};

scwin.grd_userList_onrowindexchange = function (row, oldRow) {
    scwin.selectedRowIndex = row;
};
```

#### 5.2.4 서비스 호출 영역

화면에서 조회, 저장, 다운로드 등 backend API 서비스를 호출하는 함수를 작성한다.

- 서비스 호출 영역에는 실제 서비스 호출을 수행하는 함수만 배치한다.
- 서비스 호출 전 검증 및 파라미터 구성은 이벤트 처리 영역 또는 함수 영역에서 수행한다.
- Submission 콜백 처리 부분을 포함할 수 있다.

포함 내용: 조회 서비스 호출, 저장 서비스 호출, 기타 REST API 서비스 호출

#### 5.2.5 함수 영역

이벤트 처리 및 서비스 호출에서 공통적으로 사용하는 화면 내부 함수를 작성한다.

- 이벤트 핸들러 주변에 관련 함수를 개별적으로 흩어 배치하지 않는다.
- 함수 영역은 **검증 → 데이터 처리 → 화면 제어 → 보조 함수** 순으로 정리하여 배치한다.
- 함수명만 보고 역할을 알 수 있도록 작성한다.

포함 내용:
- **검증 함수:** 조회 조건 검증, 저장 데이터 검증 등
- **데이터 처리 함수:** 데이터 초기화, 변환, 컬렉션 관련 함수, formatter 함수 등
- **화면 제어 함수:** 영역 표시/숨김, 버튼 활성/비활성, 포커스 이동, 편집 상태 제어 등
- **공통 보조 함수:** 해당 화면 전용 유틸 함수

```javascript
scwin.validateSearchCondition = function () {
    const userName = ipt_userName.getValue();
    if (!userName) {
        nova.win.alert("사용자명을 입력하세요.");
        return false;
    }
    return true;
};

scwin.setSearchParam = function () {
    dma_search.set("userName", ipt_userName.getValue());
    dma_search.set("status", sel_status.getValue());
};

scwin.toggleDetailArea = function (isVisible) {
    if (isVisible) { grp_detail.show(); return; }
    grp_detail.hide();
};
```

---

## 6. 화면 개발 패턴 가이드 (작성중)

화면 유형별 공통 개발 패턴을 정의하여, 화면 구조와 처리 흐름을 표준화하고 개발자별 구현 방식 차이를 최소화한다.

### 6.1 조회 화면 패턴
*(작성 예정)*

### 6.2 등록/수정 화면 패턴
*(작성 예정)*

### 6.3 팝업 화면 패턴
*(작성 예정)*

### 6.4 파일 업/다운로드 패턴
*(작성 예정)*

---

## 7. 금지 규칙

화면 개발 시 품질 저하, 가독성 저하, 유지보수성 저하를 유발하는 코드 작성 방식을 제한하여 NOVA 화면 스크립트의 일관성과 안정성을 확보한다.

### 7.1 기본 원칙

- 금지 규칙은 코드 품질과 유지보수성을 확보하기 위한 최소 기준이다.
- 금지 규칙에 해당하는 코드는 신규 개발 시 작성하지 않는다.
- 기존 화면 변환 시에도 가능한 범위 내에서 개선한다.

### 7.2 허용하지 않는 코드 패턴

#### 7.2.1 `var` 사용

변수 선언 시 `var`는 사용하지 않는다. (`const`, `let` 사용)

```javascript
// 금지
var userName = "";

// 권장
const userName = ipt_userName.getValue();
let rowIndex = grd_userList.getFocusedRowIndex();
```

#### 7.2.2 느슨한 비교 연산 사용

비교 연산 시 `==`, `!=`는 사용하지 않는다. (`===`, `!==` 사용)

```javascript
// 금지
if (status == "Y") { }

// 권장
if (status === "Y") { }
```

#### 7.2.3 의미 없는 식별자 사용

컴포넌트명, 함수명, 변수명, 상수명에 의미 없는 이름을 사용하지 않는다.

```javascript
// 금지
let temp = {};
let obj = {};
let data1 = [];

// 권장
const searchParam = {};
const selectedUser = {};
const userList = [];
```

#### 7.2.4 빈 `catch` 블록 사용

`catch` 블록을 비워두지 않는다. 최소한 로그 또는 사용자 메시지 처리를 수행한다.

```javascript
// 금지
try { JSON.parse(response); } catch (e) { }

// 권장
try {
    JSON.parse(response);
} catch (e) {
    console.error(e);
    nova.win.alert("데이터 처리 중 오류가 발생했습니다.");
}
```

#### 7.2.5 일반 로직에 `try/catch` 사용

NOVA 공통함수 호출, 일반 조건 분기, 입력값 검증에 `try/catch`를 사용하지 않는다.

실제 예외가 발생할 수 있는 코드에만 사용. (외부 API 호출, 외부 라이브러리 호출, 비동기 예외 처리, JSON 파싱)

```javascript
// 금지
try {
    if (userName === "") {
        nova.win.alert("사용자명을 입력하세요.");
    }
} catch (e) { }
```

#### 7.2.6 이벤트 핸들러 내 과도한 로직 집중

이벤트 핸들러 내부에 검증, 데이터 처리, 서비스 호출, 후처리, UI 제어를 모두 한 번에 작성하지 않는다. 이벤트 핸들러는 처리 절차가 보이도록 작성하고, 필요 시 함수로 분리한다.

```javascript
// 금지: 단일 핸들러 내 모든 처리 집중
scwin.btn_search_onclick = function () {
    // 입력값 검증 + 조회조건 세팅 + 서비스 호출 + 결과 처리 + 메시지 처리 모두 작성
};
```

#### 7.2.7 하나의 함수에 과도한 책임 집중

하나의 함수가 서로 다른 성격의 역할을 동시에 수행하지 않도록 한다.

```
// 금지 예시
검증 + 저장 + 재조회 + 메시지 처리 동시 수행
조회 + 화면 제어 + 팝업 제어 동시 수행

// 권장 예시
scwin.validateSaveData()
scwin.setSaveParam()
scwin.executeSave()
scwin.handleSaveResult()
```

#### 7.2.8 주석 처리된 죽은 코드 방치

사용하지 않는 코드를 장기간 주석 처리 상태로 유지하지 않는다. 주석 처리된 코드는 제거하거나, 불가피할 경우 유지 사유를 명확히 남긴다.

```javascript
// 금지
// scwin.oldSearch = function () {
// };
```

#### 7.2.9 사용하지 않는 변수 및 함수 방치

사용하지 않는 변수, 상수, 함수는 선언하지 않는다.

```javascript
// 금지
const tempValue = "";
scwin.unusedFunction = function () {};
```

---

## 8. 참고자료

### 8.1 WebSquare AI Studio 개발 가이드

UI 개발에 필요한 기본적인 WebSquare 개발 가이드.

- 웹스퀘어 AI 개발 가이드.pdf (다운로드)
