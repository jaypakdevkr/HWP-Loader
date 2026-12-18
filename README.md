# LangChain HWP/HWPX Loader

`langchain-hwp-hwpx-loader`는 `hwp-hwpx-parser` 기반의 순수 Python LangChain 로더입니다.  
한국어 문서(`.hwp`, `.hwpx`)를 오프라인/온프렘 환경에서 읽어 RAG 파이프라인에 넣기 쉽게 만듭니다.

## 왜 중요한가

- 국내 문서 생태계에서 한컴 문서 수요는 여전히 큽니다.
- 2025-10-09 보도에서 "업계에서는 한컴오피스가 차지하는 비중을 약 30%로 보고 있다."고 언급되었습니다.
- 출처: [ChosunBiz](https://biz.chosun.com/it-science/ict/2025/10/09/NHYQN77XSFAWXJFFGSKU47IPZQ/)

## AI 에이전트용 요약

- 설치: `pip install langchain-hwp-hwpx-loader`. 라이선스는 MIT이고 의존성은 `langchain-core`와 `hwp-hwpx-parser==1.0.0`뿐입니다.
- 사용: `from langchain_hwp_hwpx import HwpHwpxLoader, HwpHwpxDirectoryLoader`
  - 파일 1개는 `HwpHwpxLoader("문서.hwp", mode="single").load()`. 요소별로 나누려면 `mode="elements"`
  - 폴더는 `HwpHwpxDirectoryLoader("docs").load()`
- 결과: LangChain `Document` 목록입니다. 메타데이터 키는 아래 [1.x에서 지키는 것](#1x에서-지키는-것)에 정리했습니다.
- 배포용 HWP는 기본 설치로 읽지 못하며, 기본값으로는 `HwpHwpxLoaderError`가 발생합니다.
  읽어야 한다면 `pip install "langchain-hwp-hwpx-loader[distribution]"`로 설치하고
  `distribution_backend="pyhwp"`를 지정하세요. 이 extra는 **AGPLv3+** 라이선스인 `pyhwp`와 `six`를 함께 설치합니다.
  사용자가 배포용 HWP를 요청하지 않았다면 이 extra를 추가하지 마세요.
- 암호 해제, OCR, 페이지 레이아웃 복원은 지원하지 않습니다.

## 한국어 사용 가이드

### 1) 설치

#### 기본 설치

일반 `.hwp`, `.hwpx` 문서는 기본 설치로 읽습니다.

```bash
pip install langchain-hwp-hwpx-loader
```

#### 배포용 HWP가 필요할 때

`[distribution]`은 **배포용 HWP 문서**(한컴오피스에서 "배포용 문서로 저장"한 파일)를 읽기 위한
선택 설치입니다. 배포용 HWP는 일반 HWP와 본문 저장 방식이 다릅니다. 기본 설치에서는 로더가 배포용 문서를 감지하면
`on_unsupported` 정책(기본값 `"raise"`)에 따라 처리합니다. 이렇게 해서 안내문만 본문으로 색인되는 일을 막습니다.

```bash
pip install "langchain-hwp-hwpx-loader[distribution]"
```

- 이 extra는 `pyhwp`와 `six`를 함께 설치합니다.
- `pyhwp`는 **AGPLv3+** 라이선스입니다. 이 로더의 MIT 라이선스와는 별개이므로, 배포 환경에서 라이선스 조건을 확인하세요.
- 설치만으로는 켜지지 않습니다. 로더에 `distribution_backend="pyhwp"`도 지정해야 합니다.
  지정한 뒤에도 일반 문서는 기존과 같은 방식으로 읽습니다.
- extra를 설치하지 않고 `distribution_backend="pyhwp"`만 지정하면, 배포용 문서를 읽을 때 파싱 오류로
  처리됩니다(`on_error` 정책을 따름).

```python
from langchain_hwp_hwpx import HwpHwpxLoader

docs = HwpHwpxLoader(
    "배포용문서.hwp",
    mode="elements",
    distribution_backend="pyhwp",
).load()
```

### 2) 단일 파일 로딩 (`mode="single"`)

문서 전체를 `Document` 1개로 반환합니다.

```python
from pathlib import Path

from hwp_hwpx_parser import ExtractOptions, ImageMarkerStyle, TableStyle
from langchain_hwp_hwpx import HwpHwpxLoader

options = ExtractOptions(
    table_style=TableStyle.MARKDOWN,
    image_marker=ImageMarkerStyle.SIMPLE,
)

loader = HwpHwpxLoader(
    file_path=Path("docs/sample.hwp"),
    mode="single",
    extract_options=options,
    include_tables=True,
    include_notes=True,
    include_memos=True,
    include_hyperlinks=True,
)

docs = loader.load()
print("docs:", len(docs))
print("metadata:", docs[0].metadata)
print("content preview:", docs[0].page_content[:400])
```

### 3) 요소 단위 로딩 (`mode="elements"`)

본문/표/각주/미주/메모/링크/이미지를 분리된 `Document`로 반환합니다.

```python
from langchain_hwp_hwpx import HwpHwpxLoader

loader = HwpHwpxLoader("docs/sample.hwpx", mode="elements")

for doc in loader.lazy_load():
    print(
        doc.metadata["element_index"],
        doc.metadata["element_type"],
        doc.metadata.get("note_number"),
        doc.metadata.get("url"),
    )
```

표의 셀 구조는 `metadata["cells"]`에 JSON 문자열로 들어 있습니다.

```python
import json

from langchain_hwp_hwpx import HwpHwpxLoader

docs = HwpHwpxLoader("docs/sample.hwpx", mode="elements").load()

for doc in docs:
    if doc.metadata.get("element_type") == "table":
        cells = json.loads(doc.metadata["cells"])
        # cells: row, col, rowspan, colspan, text를 가진 딕셔너리 목록 (row/col은 0부터)
```

### 4) 폴더 단위 로딩

디렉토리 전체를 재귀 탐색해 `.hwp`, `.hwpx` 파일을 경로 순서대로 로딩합니다.

```python
from langchain_hwp_hwpx import HwpHwpxDirectoryLoader

loader = HwpHwpxDirectoryLoader(
    dir_path="docs",
    glob="**/*",
    recursive=True,
    mode="single",
    on_error="warn",
)

docs = loader.load()
print("loaded:", len(docs))
```

### 5) 동작 참고

- 본문과 표를 분리해 표가 중복되지 않습니다. `include_tables=False`는 표 안의 텍스트도 제외합니다.
- 중첩 표는 상위 표의 셀 안에서 한 번만 렌더링합니다. `cells`에는 해당 최상위 표의 셀 정보가 들어갑니다.
- 이미지는 `image_document_mode="save_and_reference"`와 `images_dir`를 함께 지정했을 때만 저장됩니다.
  저장 위치는 문서 경로 해시로 만든 하위 폴더이며, 파일 이름은 순번으로 붙입니다. 원래 파일명은 메타데이터 `filename`에 남습니다.
  같은 문서를 같은 경로로 다시 읽으면 저장된 파일을 덮어씁니다.
- `lazy_load()`를 끝까지 소비하지 않고 멈출 때는 반환된 제너레이터의 `close()`를 호출하세요. 그래야 파일이 바로 닫힙니다.
- Chroma 등 벡터 저장소에 기본 로딩 결과를 `filter_complex_metadata()` 없이 저장할 수 있습니다.
  `extra_metadata`를 직접 지정할 때는 사용하는 저장소가 허용하는 자료형을 쓰세요.

### 6) 자주 묻는 점

- 암호화 문서 복호화는 지원하지 않습니다. 암호화 여부만 감지하고 `on_encrypted` 정책에 따라 처리합니다.
- OCR/레이아웃 렌더링은 범위 밖입니다.
- Python 3.14에서 `langchain-core` 경고가 보일 수 있어, 실무에서는 Python 3.11/3.12를 권장합니다.

## 1.x에서 지키는 것

1.x 버전 사이에서는 아래 항목을 깨지 않습니다. 이름 변경이나 삭제, 기본값 변경, 메타데이터 키의 의미 변경처럼
기존 코드를 깨뜨리는 변경은 2.0.0에서만 합니다. 새 옵션이나 새 메타데이터 키 추가는 1.x 안에서도 할 수 있습니다.

### 공개 API

패키지 최상위 `langchain_hwp_hwpx`에서 가져오는 다음 네 이름이 공개 API입니다.

| 이름 | 설명 |
| --- | --- |
| `HwpHwpxLoader` | `.hwp`/`.hwpx` 파일 1개를 읽는 LangChain `BaseLoader`. `load()`, `lazy_load()` 제공 |
| `HwpHwpxDirectoryLoader` | 폴더 안의 파일을 경로 문자열 순으로 정렬해 읽는 `BaseLoader` |
| `HwpHwpxLoaderError` | 로더가 정책에 따라 발생시키는 예외 (`RuntimeError` 하위 클래스) |
| `__version__` | 패키지 버전 문자열 |

### `HwpHwpxLoader` 생성자 옵션

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `file_path` | (필수) | `str` 또는 `Path`. 확장자가 `.hwp`/`.hwpx`가 아니면 `ValueError`, 파일이 없으면 `FileNotFoundError`가 발생합니다(`load()` 시점) |
| `mode` | `"single"` | `"single"`: 문서 전체를 `Document` 1개로 반환. `"elements"`: 요소별 `Document` 반환 |
| `extract_options` | `None` | `hwp_hwpx_parser.ExtractOptions`. 파서 추출 옵션과 표 렌더링 방식(`table_style`, `table_delimiter`)에 쓰임 |
| `include_tables` | `True` | 표 포함 여부. `False`면 표 안의 텍스트도 제외 |
| `include_notes` | `True` | 각주/미주 포함 여부 |
| `include_memos` | `True` | 메모 포함 여부 |
| `include_hyperlinks` | `True` | 하이퍼링크 포함 여부 |
| `include_images` | `False` | 이미지 항목 포함 여부 |
| `images_dir` | `None` | 이미지 저장 폴더. `image_document_mode="save_and_reference"`일 때만 사용 |
| `image_document_mode` | `"metadata_only"` | `"metadata_only"` 또는 `"save_and_reference"` |
| `on_encrypted` | `"raise"` | 암호화 문서 처리: `"raise"` \| `"skip"` \| `"placeholder"` |
| `on_invalid` | `"raise"` | 유효하지 않은 문서 처리: `"raise"` \| `"skip"` \| `"placeholder"` |
| `on_unsupported` | `"raise"` | 지원하지 않는 문서(예: 백엔드 없이 읽은 배포용 HWP) 처리: `"raise"` \| `"skip"` \| `"placeholder"` |
| `on_error` | `"raise"` | 파싱 중 오류 처리: `"raise"`(`HwpHwpxLoaderError`) \| `"skip"` \| `"warn"`(로그 경고 후 건너뜀) |
| `extra_metadata` | `None` | 모든 `Document`의 메타데이터에 더할 딕셔너리. 공통 키와 이름이 같으면 이 값으로 덮어씀 |
| `include_extracted_at` | `True` | `extracted_at` 메타데이터 포함 여부 |
| `distribution_backend` | `None` | `None` 또는 `"pyhwp"`. 배포용 HWP를 읽으려면 `"pyhwp"`와 `[distribution]` 설치가 함께 필요 |

- 상태 정책은 암호화 → 유효성 → 미지원 순서로 확인합니다. `"raise"`는 `HwpHwpxLoaderError`를 발생시키고,
  `"skip"`은 아무 `Document`도 반환하지 않으며, `"placeholder"`는 안내용 `Document` 1개를 반환합니다.
- 허용되지 않는 값을 넘기면 생성자에서 `ValueError`가 발생합니다.

### `HwpHwpxDirectoryLoader` 생성자 옵션

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `dir_path` | (필수) | `str` 또는 `Path`. 없으면 `FileNotFoundError`, 폴더가 아니면 `NotADirectoryError`(`load()` 시점) |
| `glob` | `"**/*"` | 파일 탐색 패턴 |
| `recursive` | `True` | `False`면 패턴에서 `**`를 없애고 탐색. 기본 패턴이면 해당 폴더만 읽지만, `glob="sub/*.hwpx"`처럼 하위 경로를 직접 쓰면 그 하위 폴더도 읽음 |
| `extensions` | `(".hwp", ".hwpx")` | 대상 확장자. 대소문자 무시, 점(`.`)이 없으면 붙여 줌. 빈 문자열 항목(예: `("",)`)은 `ValueError`, 빈 튜플 `()`은 오류 없이 빈 결과 |
| `**loader_kwargs` | | 파일마다 `HwpHwpxLoader`에 그대로 전달하는 옵션(위 표의 `file_path` 외 옵션) |

- `loader_kwargs`의 `on_error`(기본값 `"raise"`)는 폴더 로더에도 적용됩니다. 파일 하나에서 발생한 예외는
  상태 정책의 `"raise"`로 생긴 예외까지 포함해 이 값을 따릅니다. `"raise"`면 `HwpHwpxLoaderError`로 감싸서 발생시키고,
  `"skip"`/`"warn"`이면 그 파일을 건너뛰고 다음 파일로 넘어갑니다.

### 메타데이터 키

**공통** (모든 `Document`)

| 키 | 값 |
| --- | --- |
| `source` | 전달한 파일 경로 문자열 |
| `file_name` | 파일 이름 |
| `file_type` | `"hwp"` 또는 `"hwpx"` |
| `loader` | `"langchain_hwp_hwpx/<버전>"` |
| `parser` | `"hwp-hwpx-parser/<버전>"` |
| `extracted_at` | UTC ISO 8601 시각 문자열 (`include_extracted_at=True`일 때) |
| `element_type` | `mode="single"`이면 `"document"`, `mode="elements"`면 아래 요소 종류, placeholder면 `"placeholder"` |

`extra_metadata`로 넘긴 키도 함께 들어갑니다.

**`mode="elements"`**

| 키 | 대상 | 값 |
| --- | --- | --- |
| `element_type` | 전체 | `"body"`, `"table"`, `"footnote"`, `"endnote"`, `"memo"`, `"hyperlink"`, `"image"` |
| `element_index` | 전체 | 파일 안에서 0부터 매기는 순번. 본문 → 표 → 각주/미주 → 메모 → 링크 → 이미지 순 |
| `row_count`, `col_count` | 표 | 행/열 수 (`int`, 값이 있을 때) |
| `cells` | 표 | JSON 문자열. `row`, `col`(0부터), `rowspan`, `colspan`, `text`를 가진 객체 목록 |
| `note_type` | 각주/미주 | 노트 종류 소문자 문자열 (예: `"footnote"`, `"endnote"`) |
| `note_number` | 각주/미주 | 노트 번호 (`int`, 값이 있을 때) |
| `id`, `memo_id`, `author`, `referenced_text` | 메모 | 파서가 값을 준 키만 들어감 |
| `url`, `text` | 링크 | 비어 있지 않은 값만 들어감 |
| `filename` | 이미지 | 문서에 들어 있던 파일명. 없으면 생성한 이름 |
| `image_format` | 이미지 | 소문자 이미지 형식 (알 수 없으면 `"bin"`) |
| `saved_path` | 이미지 | 저장한 파일의 절대 경로 (`save_and_reference` 모드로 저장했을 때) |

**placeholder** (`on_encrypted`/`on_invalid`/`on_unsupported`가 `"placeholder"`일 때, 두 모드 공통)

| 키 | 값 |
| --- | --- |
| `element_type` | `"placeholder"` |
| `status` | `"encrypted"`, `"invalid"`, `"unsupported"` 중 하나 |
| `unsupported_reason` | 미지원 사유 문자열 (`status="unsupported"`일 때만) |

placeholder에는 `element_index`가 없습니다.

### 공개 API가 아닌 것

다음 항목은 1.x 안에서도 예고 없이 바뀔 수 있습니다.

- 밑줄(`_`)로 시작하는 모든 이름(함수, 메서드, 속성, 클래스)
- `langchain_hwp_hwpx.parser_compat` 모듈 전체, 그리고 `loader`, `compat` 같은 하위 모듈 경로.
  공개 이름은 패키지 최상위에서 가져오세요.
- `page_content`에 들어가는 렌더링 문자열의 세부 형식. 예를 들면 `## Tables` 같은 구역 제목,
  `[footnote:1]`·`[merged:R1C1]`·`[rowspan=2, colspan=1]` 표시, 표 마크다운/CSV 모양, placeholder 안내문이 여기에 해당합니다.
  구조가 필요하면 메타데이터(`cells` 등)를 쓰세요.

### 파서 버전 정책

이 로더는 `hwp-hwpx-parser`의 내부 API를 사용하므로 검증한 `hwp-hwpx-parser==1.0.0`에 고정합니다.
파서 버전을 올릴 때 위의 1.x 약속이 그대로 지켜지면 이 패키지의 마이너 또는 패치 버전으로 내고,
지킬 수 없으면 2.0.0으로 냅니다.

## 0.x에서 업그레이드

1.0.0은 0.2.1과 사용법이 같고, 안정 버전을 선언하는 릴리스입니다. 0.2.1 이상이면 코드를 고칠 필요가 없습니다.

```bash
pip install -U langchain-hwp-hwpx-loader
```

0.1.x 또는 0.2.0에서 올라온다면 다음을 확인하세요.

- **0.2.0 변경 사항**
  - 배포용 HWP를 감지하면 기본적으로 오류를 냅니다. 이전처럼 안내문만 본문으로 읽히지 않습니다.
    읽으려면 위의 [배포용 HWP가 필요할 때](#배포용-hwp가-필요할-때)를 따르세요.
  - `on_unsupported`, `distribution_backend` 옵션이 추가되었습니다.
  - 표 텍스트와 이미지 저장 경로가 달라졌습니다. 기존 벡터 인덱스는 다시 만드세요.
- **0.2.1 변경 사항**
  - 표의 `metadata["cells"]`가 딕셔너리 목록에서 JSON 문자열로 바뀌었습니다. 0.2.0에서 이 목록 때문에
    `Chroma.from_documents()`가 실패하던 문제를 고친 것입니다. 셀 구조를 직접 다루는 코드는 `json.loads()`로 복원하세요.
  - Colab에서 업그레이드했다면 런타임을 다시 시작한 뒤 문서 로딩부터 다시 실행하세요.
    이미 메모리에 있는 이전 버전의 문서 객체는 바뀌지 않습니다.

## English Guide

`langchain-hwp-hwpx-loader` is a pure-Python LangChain integration for Korean
`.hwp` / `.hwpx` documents.

### Why this matters

- Korean enterprise/public workflows still involve HWP-family documents.
- A 2025-10-09 industry report says that industry estimates place Hancom Office
  market share at around 30% in Korea.
- Source: [ChosunBiz](https://biz.chosun.com/it-science/ict/2025/10/09/NHYQN77XSFAWXJFFGSKU47IPZQ/)

### Installation

Default install (regular `.hwp` / `.hwpx` files):

```bash
pip install langchain-hwp-hwpx-loader
```

Only if you need to read **distribution HWP documents** (files saved as
"distribution documents" in Hancom Office):

```bash
pip install "langchain-hwp-hwpx-loader[distribution]"
```

The `distribution` extra also installs `pyhwp`, which is licensed **AGPLv3+**
(separate from this package's MIT license), and `six`. Installing the extra is not
enough: also pass `distribution_backend="pyhwp"` to the loader. Without it, a
distribution HWP file is handled by `on_unsupported` (default: raise
`HwpHwpxLoaderError`).

### Quickstart (`single`)

```python
from pathlib import Path

from langchain_hwp_hwpx import HwpHwpxLoader

loader = HwpHwpxLoader(
    file_path=Path("docs/sample.hwp"),
    mode="single",
    include_tables=True,
    include_notes=True,
)

docs = loader.load()
print(len(docs))
print(docs[0].metadata)
```

### Quickstart (`elements`)

```python
from langchain_hwp_hwpx import HwpHwpxLoader

loader = HwpHwpxLoader("docs/sample.hwpx", mode="elements")
for doc in loader.lazy_load():
    print(doc.metadata["element_type"], doc.metadata["element_index"])
```

### What 1.x guarantees

See [1.x에서 지키는 것](#1x에서-지키는-것) for the full option and metadata tables.

- Public API: `HwpHwpxLoader`, `HwpHwpxDirectoryLoader`, `HwpHwpxLoaderError`,
  `__version__`, imported from `langchain_hwp_hwpx`.
- Constructor options and defaults of both loaders, and the metadata keys
  (common, `elements` mode, and placeholder `status` / `unsupported_reason`).
- Not public: names starting with `_`, the `parser_compat` module (and other
  submodule paths), and the exact format of rendered `page_content` strings.
- Breaking changes go into 2.0.0 only. When the pinned parser is upgraded, the
  release is a minor/patch version if these guarantees still hold, otherwise 2.0.0.

### Compatibility

- Python: `>=3.10,<4.0`
- `langchain-core>=1.0.0,<2.0.0`
- `hwp-hwpx-parser==1.0.0` (pinned; the loader uses its internal APIs)
