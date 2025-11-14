# better-sqlite3 학습서

> 이 문서는 better-sqlite3 코드베이스를 “책”처럼 읽을 수 있도록 구성한 스터디 가이드입니다. Node.js 네이티브 애드온 빌드(node-gyp), C++ 레이어, V8/Node API, 그리고 SQLite 설정이 어떤 식으로 협력하는지 순차적으로 따라가며 학습할 수 있습니다.

## WebStorm 딥 링크 사용법

JetBrains IDE는 `webstorm://open?file=절대경로&line=번호` 스킴을 인식합니다. 아래 본문에는 주요 파일/라인으로 이동할 수 있는 링크를 포함했으니, macOS라면 Spotlight 혹은 브라우저 주소창에 붙여 넣으면 해당 위치가 즉시 열립니다.

---

## 1. 저장소 지도

| 경로 | 역할 요약 |
| --- | --- |
| `package.json` | npm 진입점, 엔진 및 스크립트, prebuild 구성. |
| `binding.gyp` | node-gyp 대상 정의, C++20 옵션, Linux 전용 링커 플래그. |
| `deps/` | SQLite 번들링 스크립트·패치·GYP 설정, 사용자 지정 빌드 입력. |
| `src/` | 네이티브 애드온 구현(C++). `better_sqlite3.cpp`가 엔트리. |
| `lib/` | 자바스크립트 공개 API. 네이티브 클래스 래핑, 옵션 검증. |
| `docs/` | 컴파일 옵션 등 문서. |
| `test/`, `benchmark/` | 회귀 테스트와 성능 측정. |

리포지토리를 읽을 때 “JS → C++ → SQLite” 순서로 내려가면 이해가 빠릅니다.

---

## 2. npm 패키징과 설치 파이프라인

- **설치 스크립트** – `[package.json#L1-L47](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/package.json&line=1)`에서 `install` 스크립트가 `prebuild-install || node-gyp rebuild --release`로 정의되어 있습니다. 즉, 배포자가 사전에 올려둔 `.node` 바이너리를 우선 다운로드하고, 실패하면 소스에서 컴파일합니다.
- **지원 Node 버전** – same snippet의 `"engines"` 필드는 Node 20/22/23/24만 지원하므로, node-gyp는 해당 런타임의 V8 헤더를 가져옵니다.
- **prebuild override** – `"overrides.prebuild.node-abi": "4.13.1"`은 prebuild가 Node ABI 테이블을 계산할 때 사용할 버전을 고정해 서로 다른 Node 릴리스에 대해 일관된 바이너리를 제작하게 합니다.
- **배포 파일 목록** – `"files"` 배열에는 `binding.gyp`, `src`, `lib`, `deps`만 포함돼 있어 npm 설치 시 테스트/벤치마크는 제외됩니다.

> 학습 포인트: prebuild-install과 node-gyp를 함께 쓰는 패턴은 “빠른 설치”와 “최신 ABI 지원”을 겸하는 대표 사례입니다. 설치 트러블슈팅 시 두 단계가 어떻게 실패할 수 있는지 구분해 봅니다.

---

## 3. node-gyp와 GYP 설정 해부

### 3.1 메인 타깃

- [`binding.gyp#L5-L37`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/binding.gyp&line=5)는 `better_sqlite3` 타깃과 테스트용 SQLite 확장을 정의합니다.
- `cflags_cc`/`OTHER_CPLUSPLUSFLAGS`/MSVC `AdditionalOptions`가 모두 C++20을 강제하므로, V8 헤더가 요구하는 최소 규격보다 높은 수준의 언어 기능을 사용할 수 있습니다.
- Linux 전용 링커 플래그 `-Wl,-Bsymbolic` + `--exclude-libs,ALL`는 SQLite 심볼을 모듈 내부에 고립시켜 전역 심볼 충돌을 방지합니다.

### 3.2 공통 구성

- [`deps/common.gypi#L6-L67`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/deps/common.gypi&line=6)는 Debug/Release의 차이를 정의합니다.
  - Debug에서 `SQLITE_DEBUG`, `SQLITE_ENABLE_API_ARMOR` 등을 활성화해 SQLite 내부 검사를 켜고, `-O0`로 최적화를 끕니다.
  - Release는 `-O3`와 dead code stripping을 적용합니다.
  - Windows 타깃에서는 `WIN32` 매크로와 예외 처리 옵션을 명시해 MSVC 설정이 일관되도록 합니다.

### 3.3 SQLite 정적 라이브러리 구성

- [`deps/sqlite3.gyp#L7-L79`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/deps/sqlite3.gyp&line=7)는 두 단계로 SQLite를 빌드합니다.
  1. `locate_sqlite3` 액션이 `deps/sqlite3` 디렉터리에서 SQLite amalgamation 파일을 `SHARED_INTERMEDIATE_DIR`로 복사합니다. 커스텀 amalgamation을 쓰고 싶다면 `--sqlite3=/path/to/amalgamation` CLI 플래그로 경로를 주고, 그 경우 `config.h`까지 복사합니다. 이 액션은 Node.js 스크립트 `deps/copy.js`를 실행합니다([`deps/copy.js#L1-L31`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/deps/copy.js&line=1)).
  2. `sqlite3` 정적 라이브러리가 복사된 `sqlite3.c`를 컴파일하고, `defines.gypi`에서 생성된 컴파일 타임 옵션을 include 합니다.
- SQLite C 코드에는 `-std=c99`와 `-w`(경고 억제)가 지정됩니다. better-sqlite3는 SQLite가 엄격한 경고를 내더라도 빌드가 끊기지 않도록 경고를 무시합니다.

### 3.4 node-gyp 시나리오 정리

1. `npm install` → `prebuild-install`가 해당 플랫폼/ABI에 맞는 `.node` 바이너리를 가져오면 성공.
2. 바이너리가 없으면 `node-gyp`가 위 GYP 파일들을 읽어 C++20 애드온과 SQLite 정적 라이브러리를 빌드합니다.
3. 결과물 `build/Release/better_sqlite3.node`가 `bindings` 패키지를 통해 로드됩니다.

---

## 4. SQLite 번들링과 커스터마이징

- [`deps/download.sh#L3-L122`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/deps/download.sh&line=3)는 배포자가 사용하는 “SQLite 동결 스크립트”입니다. `curl`로 원하는 버전(`VERSION="3500400"`은 SQLite 3.50.4)을 받아 configure/make를 돌리고, 결과 `sqlite3.c/.h/.ext`를 `deps/sqlite3/`로 복사한 뒤, 사용된 컴파일 타임 옵션을 `deps/defines.gypi`와 `docs/compilation.md`에 적습니다.
- 사용자가 자기만의 SQLite를 넣고 싶다면 `npm install better-sqlite3 --build-from-source --sqlite3=/경로`를 실행하거나, 문서에 있는 `preinstall` 스크립트를 프로젝트에 추가하면 됩니다([`docs/compilation.md#L1-L84`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/docs/compilation.md&line=1)).
- default 옵션에는 `SQLITE_ENABLE_JSON1`, `SQLITE_ENABLE_RTREE`, `SQLITE_ENABLE_GEOPOLY`, `SQLITE_THREADSAFE=2` 등 고급 기능이 포함돼 있습니다([`deps/defines.gypi#L1-L35`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/deps/defines.gypi&line=1)).
- `deps/patches/1208.patch`는 SQLite의 `month/year` date modifier 상수를 보정하는 패치 예시입니다. download 스크립트가 패치 디렉터리를 순회하며 자동으로 적용합니다.

> 학습 과제: `deps/download.sh` 주석에 써 있는 “사용자 빌드 시 일어나는 일”을 실제로 따라 하며, `defines.gypi` 수정이 node-gyp 단계에서 어떻게 읽히는지 확인해 보세요.

---

## 5. 네이티브 엔트리포인트와 V8/Node API

better-sqlite3는 N-API(ABI 안정 레이어)가 아니라 V8/Node 내부 API를 직접 사용합니다. 따라서 컴파일 시점에 사용하는 Node 버전에 강하게 묶이지만, 그 대신 성능 최적화를 위해 V8 객체를 세밀하게 제어할 수 있습니다.

### 5.1 모듈 초기화 흐름

- [`src/better_sqlite3.cpp#L1-L69`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/better_sqlite3.cpp&line=1)는 애드온 진입점입니다.
  - 헤더 대신 `.cpp` 파일을 `#include`하는 독특한 방식으로 모든 구현을 하나의 TU에서 컴파일해 링크 타임 최적화 효과를 얻습니다.
  - `NODE_MODULE_INIT`에서 `Addon` 객체를 만들고(`Addon`은 글로벌 state 컨테이너), 네이티브 `Database`, `Statement`, `StatementIterator`, `Backup` 클래스를 exports에 등록합니다.
  - `Addon::ConfigureURI()`는 `SQLITE_USE_URI` 환경 변수를 읽어 SQLite URI 모드를 설정합니다.
- `node::AddEnvironmentCleanupHook`로 Isolate 종료 시 Addon이 소유한 데이터베이스를 정리합니다.

### 5.2 Addon 컨테이너

- [`src/addon.cpp#L1-L47`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/addon.cpp&line=1)는 DB/Statement/Backup 객체를 추적하며, JS에서 전달된 `SqliteError` 생성자/Function 템플릿을 캐시합니다.
- `std::once_flag`로 URI 설정을 한 번만 수행해 Node 프로세스 전체에 적용합니다.
- `Addon::Cleanup`은 열린 DB를 순회하며 핸들을 닫습니다. 학습 포인트는 “애드온이 종료 시점까지 살아 있으므로, 전역 정리는 Node가 호출하는 cleanup hook에 맡긴다”는 점입니다.

### 5.3 헬퍼·매크로 레이어

- [`src/util/macros.cpp#L1-L63`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/util/macros.cpp&line=1)는 `REQUIRE_ARGUMENT_*`, `UseIsolate`, `UseAddon` 등의 매크로를 정의해 V8 보일러플레이트를 제거합니다.
- [`src/util/helpers.cpp#L1-L109`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/util/helpers.cpp&line=1)는 문자열 생성, `SetFrozen`(JS 객체에 읽기 전용 속성 추가), Buffer 생성 시 V8 Sandbox 대응 등을 제공합니다.
- [`src/util/constants.cpp#L1-L120`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/util/constants.cpp&line=1)의 `CS` 클래스는 자주 쓰는 문자열과 SQLite 에러 코드를 V8 interned string으로 보관해 GC 비용을 줄입니다.

> N-API 관점에서 비교해 보면, 여기서는 `node::ObjectWrap`/`v8::Local` 등을 직접 다루므로 ABI 안정성 대신 런타임 성능과 함수 인라이닝을 취했습니다. Node 20/22와 같은 최신 버전이 아니면 빌드가 실패하는 이유도 여기에 있습니다.

---

## 6. Database 객체 심층 분석

- 헤더와 구현은 [`src/objects/database.hpp#L1-L115`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/objects/database.hpp&line=1) / [`src/objects/database.cpp#L1-L200`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/objects/database.cpp&line=1)에 있습니다.

### 6.1 상태(State) 레이아웃

- `Database::State` 구조체는 `open`, `busy`, `safe_ints`, `unsafe_mode`, `was_js_error`, `has_logger`, `iterators`, `addon` 순으로 배치되어 있고, 실제 멤버 변수 메모리 레이아웃을 reinterpret_cast 해 사용합니다. 이는 JS에서 getter를 호출할 때 별도의 구조체를 할당하지 않기 위한 기법입니다.

### 6.2 생성 과정

- `Database::JS_new`는 JS에서 new를 호출할 수 없고, 오직 JS 래퍼(`lib/database.js`)가 `prepare` 등 메서드를 통해 인스턴스를 만듭니다.
- 생성자는 `sqlite3_open_v2`로 핸들을 열고, Busy timeout, length limit, defensive 모드 등을 설정한 뒤 `Database` 객체를 `node::ObjectWrap::Wrap`합니다.
- 옵션 중 `readonly`, `fileMustExist`, timeout, logger 콜백 등이 JS 레이어에서 검증되고 네이티브에 전달됩니다([`lib/database.js#L1-L74`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/lib/database.js&line=1)).

### 6.3 메서드 모음

- `Database::Init`는 `prepare`, `exec`, `backup`, `serialize`, `function`, `aggregate`, `table`, `loadExtension`, `close`, `defaultSafeIntegers`, `unsafeMode`를 V8 프로토타입에 바인딩합니다.
- `Database::Log`는 Statement가 실행될 때 SQL을 logger 함수에 전달해, JS에서 `verbose` 콜백을 받을 수 있도록 합니다.
- `Database::Deserialize`는 Buffer로부터 전체 DB 이미지를 읽어 메모리에 올리는 기능을 제공합니다 (`Database.serialize()`/`deserialize` JS API와 연결).

### 6.4 동시성 제약

- `busy`, `iterators`, `unsafe_mode`는 Statement 실행 도중 중첩 작업을 막습니다. `REQUIRE_DATABASE_NOT_BUSY` 등의 매크로가 guard를 둡니다.
- `unsafeMode(true)`를 호출하면 iterator 실행 중 mutation을 허용하게 됩니다.

---

## 7. Statement/Iterator와 데이터 바인딩

### 7.1 Statement 수명주기

- [`src/objects/statement.cpp#L1-L220`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/objects/statement.cpp&line=1)는 Statement의 생성과 SQL 준비 과정을 다룹니다.
  - `sqlite3_prepare_v3`에 `SQLITE_PREPARE_PERSISTENT` 플래그를 주어 재사용 비용을 줄입니다.
  - SQL 문자열을 파싱해 여러 문장이 포함되면 RangeError를 던져 SQL 인젝션성 실수를 막습니다.
  - Statement 객체는 `extras` 구조체로 BindMap 등 드물게 쓰는 데이터를 지연 생성합니다.
- `Statement::JS_run/get/all/iterate`는 `STATEMENT_START/STATEMENT_RETURN/STATEMENT_THROW` 매크로로 감싸져 있어, 실행 중 logging, busy 플래그 설정, 에러 처리, bind 클리어가 자동으로 일어납니다([`src/util/query-macros.cpp#L1-L71`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/util/query-macros.cpp&line=1)).
- `STATEMENT_BIND`는 `Binder` 클래스를 통해 전달된 인자를 SQLite 파라미터로 매핑합니다([`src/util/binder.cpp#L1-L190`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/util/binder.cpp&line=1)).
  - 배열/평범한 객체/익명 파라미터를 모두 지원하며, 변수명 충돌/누락 시 명확한 오류 메시지를 던집니다.

### 7.2 BindMap

- [`src/util/bind-map.cpp#L1-L80`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/util/bind-map.cpp&line=1)은 `:name` 파라미터 이름을 index로 매핑합니다. Statement가 처음 실행될 때 한 번만 생성됩니다.

### 7.3 데이터 변환

- [`src/util/data.cpp#L1-L200`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/util/data.cpp&line=1)에는 JS↔SQLite 값 변환 매크로가 정의돼 있습니다.
  - `JS_VALUE_TO_SQLITE`는 Number/BigInt/String/Buffer/null을 인자로 받아 `sqlite3_bind_*` 함수를 호출합니다.
  - `SQLITE_VALUE_TO_JS`는 `safeIntegers` 설정에 따라 `v8::BigInt` 혹은 `Number`를 생성합니다.
  - `Data::FLAT/PLUCK/EXPAND/RAW` 모드는 `stmt.get()/all()`이 JS 객체 대신 배열/첫 번째 컬럼/원시 Buffer 등을 반환하도록 제어합니다.
- Node 22+에서는 `util/row-builder.cpp`가 도입되어 Row 배열을 한 번에 `v8::Array`로 만들며, 구버전에서는 전통적인 `Array::Set` 루프를 사용합니다.

### 7.4 StatementIterator

- [`src/objects/statement-iterator.cpp#L1-L120`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/objects/statement-iterator.cpp&line=1)는 JS `for...of`와 호환되는 `StatementIterator`를 구현합니다.
  - Iterator가 생성되면 Statement를 잠그고(`stmt->locked = true`) `db_state->iterators` 카운터를 증가시켜 동시 실행을 제어합니다.
  - `next()` 호출 시 logger가 아직 실행되지 않았다면 먼저 실행하고, `sqlite3_step` 결과를 `Data::GetRowJS`로 변환해 `{ value, done }` 형태의 record를 반환합니다.
  - Iterator가 완료되거나 throw 되면 `Cleanup()`이 busy 플래그를 해제하고 `sqlite3_reset`을 호출합니다.

---

## 8. 사용자 정의 기능(함수·집계·가상 테이블)

### 8.1 JS API

- `Database.prototype.function/aggregate/table`는 각각 [`lib/methods/function.js#L1-L36`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/lib/methods/function.js&line=1), [`lib/methods/aggregate.js#L1-L52`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/lib/methods/aggregate.js&line=1), [`lib/methods/table.js#L1-L130`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/lib/methods/table.js&line=1)에 정의돼 있습니다.
  - 함수 이름, deterministic/directOnly/safeIntegers/varargs 옵션을 검증한 뒤 네이티브 메서드를 호출합니다.
  - table 정의는 generator 기반 DSL을 제공하며, Hidden column, parameter 이름 검증, buffer 복사 같은 방어 로직을 포함합니다.

### 8.2 네이티브 구현

- [`src/util/custom-function.cpp#L1-L70`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/util/custom-function.cpp&line=1)는 SQLite `xFunc`/`xDestroy` 콜백을 구현합니다.
  - JS 콜백이 예외를 던지면 `PropagateJSError`가 `was_js_error` 플래그를 세우고 빈 에러를 SQLite에 전달해, SQLite가 `SQLITE_ERROR`를 반환하도록 합니다.
  - 반환값은 `Data::ResultValueFromJS`를 거쳐 SQLite context에 세팅됩니다.
- 유사하게 `util/custom-aggregate.cpp`는 Accumulator 객체를 V8 `Global`로 유지하며 `step`/`inverse`/`result` 페이즈를 처리합니다.
- `util/custom-table.cpp`는 SQLite `sqlite3_module` 구조체를 채워 가상 테이블 라이프사이클을 JS generator와 연결합니다.

> 연습: SQLite 문서에서 `sqlite3_create_function_v2`/`sqlite3_create_module_v2` 시그니처와 이 코드의 래핑을 비교해 보며, Node 애드온에서 C 콜백을 어떻게 JS 함수에 바인딩하는지 이해해 보세요.

---

## 9. 백업·직렬화·확장 로딩

- [`lib/methods/backup.js#L1-L54`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/lib/methods/backup.js&line=1)는 파일 경로 검증과 디렉터리 존재 여부 체크를 수행한 뒤, 네이티브 Backup 객체를 생성합니다.
- 네이티브 부분은 [`src/objects/backup.cpp#L1-L120`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/src/objects/backup.cpp&line=1)에 있으며, SQLite의 `sqlite3_backup_init/step/finish` API를 래핑합니다.
  - `transfer(pages)`는 남은 페이지 수를 반환하고, `progress` 콜백과 협력해 JS Promise를 업데이트합니다.
  - JS가 에러를 던지면 Backup 핸들을 닫고 선택적으로 임시 파일을 삭제(`unlink` 플래그)합니다.
- 직렬화(`Database.serialize`)는 특정 attached DB를 바이트 버퍼로 덤프하고, `Database.deserialize`는 Buffer 내용을 메모리 DB로 로드합니다. 이는 SQLite `sqlite3_serialize`/`deserialize` API에 직접 매핑됩니다.
- `loadExtension`는 네이티브에서 `sqlite3_load_extension`을 호출하는 thin wrapper이며, Node에서 제공하는 경로만 허용됩니다.

---

## 10. 자바스크립트 래퍼 계층

- `lib/database.js`는 사용자가 직접 다루는 유일한 클래스입니다.
  - `DEFAULT_ADDON` 캐시는 `require('bindings')('better_sqlite3.node')` 호출 비용을 줄입니다.
  - `nativeBinding` 옵션은 webpack 번들 혹은 electron 환경에서 `.node` 파일을 직접 지정할 수 있게 합니다.
  - `util.cppdb` 심볼을 통해 JS 객체에서 네이티브 인스턴스에 접근합니다([`lib/util.js#L1-L11`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/lib/util.js&line=1)).
- `lib/methods/wrappers.js`는 `prepare/exec/close/loadExtension/defaultSafeIntegers/unsafeMode` 등을 바로 네이티브 메서드에 위임하며, getter(`name`, `open`, `inTransaction`, `readonly`, `memory`)는 `SetFrozen`으로 심어 둔 읽기 전용 속성을 노출합니다([`lib/methods/wrappers.js#L1-L43`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/lib/methods/wrappers.js&line=1)).
- `lib/methods/transaction.js`는 BEGIN/COMMIT/ROLLBACK 구문을 Statement로 캐시해 고성능 트랜잭션 헬퍼를 구성합니다([`lib/methods/transaction.js#L1-L74`](webstorm://open?file=/Users/user1/Desktop/mj/better-sqlite3/lib/methods/transaction.js&line=1)). Savepoint를 사용해 중첩 트랜잭션도 지원합니다.
- `lib/sqlite-error.js`는 네이티브에서 던지는 에러를 직렬화 가능한 `SqliteError` 클래스로 감싸며, `addon.setErrorConstructor`를 통해 네이티브 객체와 연결됩니다.

---

## 11. 테스트·벤치마크 훑어보기

- `test/` 디렉터리는 mocha 기반 스펙을 제공합니다. 예: Statement API, transaction, custom functions, backup 등. 코드를 읽고 나면 대응하는 테스트를 찾아 시나리오를 직접 실행해보세요 (`npm test`).
- `benchmark/`는 `node benchmark`로 실행할 수 있으며, 버전별 성능 비교를 제공합니다. 자체 SQLite 빌드 옵션이 성능에 어떤 영향을 미치는지 실험하기 좋습니다.

---

## 12. 학습 체크리스트

1. **node-gyp 구성 읽기** – `binding.gyp`와 `deps/*.gypi`를 직접 수정해 Debug 빌드를 돌려보며 옵션 변경이 어떤 결과를 낳는지 확인합니다.
2. **V8 매크로 따라가기** – Statement 메서드에 `STATEMENT_START`가 어떻게 확장되는지 IDE에서 macro expansion 기능으로 확인해 봅니다.
3. **데이터 경로 추적** – JS `stmt.run()`이 호출될 때 `lib/methods/wrappers.js → Statement::JS_run → Data::BindValueFromJS → sqlite3_step`으로 흐르는 경로를 주석으로 정리해 보세요.
4. **커스텀 SQLite** – `npm run download`를 실행해 새로운 SQLite 버전을 번들링해 보고, `docs/compilation.md`가 자동 업데이트되는 것을 확인합니다.
5. **WebStorm 링크 활용** – 위에 제공된 링크를 통해 실제 코드를 열어가며, JS ↔ C++ 대비를 반복해서 익힙니다.

---

## 13. N-API와의 비교 관점

better-sqlite3는 V8/Node API에 밀착되어 있으므로, N-API 학습 입문자 입장에서 다음 차이를 정리해 두면 좋습니다.

- **ABI 안정성**: V8 API는 Node 릴리스마다 바뀌므로, `package.json`의 `"engines"`가 최신 Node만 허용합니다. 반면 N-API는 ABI가 고정되어 구버전까지 폭넓게 호환됩니다.
- **성능/제어권**: `v8::Local`, `v8::HandleScope`, `node::ObjectWrap`을 직접 다루면 garbage collection, 문자열 interning 등 세부를 조절할 수 있어 고성능을 확보할 수 있습니다.
- **빌드 복잡도**: N-API는 `<napi.h>` 하나만 포함하면 되지만, 여기서는 Node 헤더와 V8 헤더 모두를 include 하며, C++20을 요구합니다.

학습 순서는 better-sqlite3의 V8 API 사용 패턴을 이해한 뒤, 같은 기능을 N-API로 구현한다면 어떤 차이가 있을지 비교해 보는 것입니다.

---

## 14. 다음 탐구 거리

1. **Electron 환경 실험** – V8 Sandbox가 켜진 환경에서 Buffer 생성 경로(`SAFE_NEW_BUFFER`)가 어떻게 달라지는지 추적.
2. **SQLite 확장 로딩** – `loadExtension` API를 이용해 SEE나 sqleet 같은 확장을 실제로 로드해 보고, `deps/download.sh`에서 적용되는 define들이 필요한지 확인.
3. **모듈 네임스페이스 분리** – Linux 링커 플래그(예: `-Wl,-Bsymbolic`)를 끄면 어떤 심볼 충돌이 발생하는지 실험.
4. **Thread-safe 모드** – `SQLITE_THREADSAFE=2` 설정을 바꿨을 때 Database state 보호 코드(`std::mutex`는 없지만, SQLite mutex를 켜면?)에 어떤 영향이 있는지 검증.

---

이 문서를 차근차근 따라 읽고, 각 섹션의 WebStorm 링크로 실제 구현을 확인하면 better-sqlite3의 전반적인 아키텍처와 node-gyp/V8/SQLite 파이프라인을 빠르게 이해할 수 있습니다. 즐거운 학습 되세요!
