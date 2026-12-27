# LangChain HWP/HWPX Loader

`langchain-hwp-hwpx-loader`는 `hwp-hwpx-parser` 기반의 순수 Python LangChain 로더입니다.  
한국어 문서(`.hwp`, `.hwpx`)를 오프라인/온프렘 환경에서 읽어 RAG 파이프라인에 넣기 쉽게 만듭니다.

## 왜 중요한가

- 국내 문서 생태계에서 한컴 문서 수요는 여전히 큽니다.
- 2025-10-09 보도에서 "업계에서는 한컴오피스가 차지하는 비중을 약 30%로 보고 있다."고 언급되었습니다.
- 출처: [ChosunBiz](https://biz.chosun.com/it-science/ict/2025/10/09/NHYQN77XSFAWXJFFGSKU47IPZQ/)

## 한국어 사용 가이드

### 1) 설치

대부분의 경우 기본 설치만으로 충분합니다. 배포용 HWP 문서를 읽어야 할 때만 선택 설치를 추가하세요.

| 상황 | 설치 명령 | 함께 설치되는 것 | 라이선스 |
| --- | --- | --- | --- |
| 기본: 일반 `.hwp`, `.hwpx` | `pip install langchain-hwp-hwpx-loader` | `langchain-core`, `hwp-hwpx-parser` | `langchain-core`는 MIT, `hwp-hwpx-parser`는 Apache-2.0 |
| 배포용 HWP 문서도 읽어야 할 때 | `pip install "langchain-hwp-hwpx-loader[distribution]"` | 기본 + `pyhwp`, `six` | `pyhwp`는 **AGPLv3+** |

#### 기본 설치

```bash
pip install langchain-hwp-hwpx-loader
```

일반 HWP(HWP 5.x)와 HWPX 문서를 읽을 수 있습니다. 배포용 HWP 문서를 만나면 안내문을 본문으로
잘못 넣지 않도록 기본적으로 오류를 발생시킵니다(`on_unsupported` 정책으로 변경 가능).

#### 배포용 HWP 문서가 필요할 때 (`[distribution]` 선택 설치)

배포용 HWP는 한글에서 "배포용 문서로 저장"한 파일로, 일반 HWP와 본문 저장 방식이 다릅니다.
이 본문을 읽으려면 `[distribution]` extra를 설치하고, 로더에 `distribution_backend="pyhwp"`를
**명시적으로** 지정해야 합니다. 두 가지 중 하나만 하면 본문을 읽지 않습니다.

```bash
pip install "langchain-hwp-hwpx-loader[distribution]"
```

```python
from langchain_hwp_hwpx import HwpHwpxLoader

docs = HwpHwpxLoader(
    "배포용문서.hwp",
    mode="elements",
    distribution_backend="pyhwp",
).load()
```

- `[distribution]`은 `pyhwp`(그리고 의존성 `six`)를 함께 설치합니다.
- `pyhwp`는 **AGPLv3+** 라이선스입니다. 이 로더의 MIT 라이선스와 별개이므로,
  제품이나 서비스에 포함하기 전에 AGPL 조건을 검토하세요. 배포용 HWP가 필요 없다면 설치하지 마세요.
- `distribution_backend="pyhwp"`를 지정했는데 `pyhwp`가 설치되어 있지 않으면, 배포용 문서를
  읽는 시점에 `on_error` 정책에 따라 처리됩니다(기본값 `"raise"`는 `HwpHwpxLoaderError`).

#### AI 에이전트/자동화용 요약

- 기본 명령: `pip install langchain-hwp-hwpx-loader`
- 오류 메시지에 `Distribution HWP: install [distribution] and set distribution_backend='pyhwp'`가
  보이면 배포용 HWP입니다. AGPLv3+ 의존성 설치가 허용되는 환경에서만
  `pip install "langchain-hwp-hwpx-loader[distribution]"` 후 `distribution_backend="pyhwp"`를 추가하세요.
  허용되지 않으면 `on_unsupported="skip"` 또는 `"placeholder"`로 해당 파일을 건너뛰세요.
- extra 이름은 `distribution` 하나뿐입니다. 이름을 추측해서 다른 extra를 설치하지 마세요.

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

for doc in docs:
    if doc.metadata.get("element_type") == "table":
        cells = json.loads(doc.metadata["cells"])
        # cells: row, col, rowspan, colspan, text를 가진 딕셔너리 목록
```

### 4) 폴더 단위 로딩

디렉토리 전체를 재귀 탐색해 `.hwp`, `.hwpx` 파일을 순서대로 로딩합니다.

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

### 5) 1.x에서 지키는 것

1.0.0부터 이 패키지는 안정 버전입니다. 아래 항목은 1.x 동안 하위 호환을 유지하며,
깨뜨리는 변경은 2.0.0에서만 합니다. 여기에 적히지 않은 것(밑줄로 시작하는 이름,
`langchain_hwp_hwpx.parser_compat` 등 내부 모듈, 표/노트 렌더링 문자열의 세부 형식)은
공개 API가 아니며 마이너 버전에서 바뀔 수 있습니다.

#### 공개 이름

`langchain_hwp_hwpx`에서 가져오는 다음 이름입니다.

- `HwpHwpxLoader`: 파일 1개를 읽는 LangChain `BaseLoader`
- `HwpHwpxDirectoryLoader`: 디렉토리를 읽는 LangChain `BaseLoader`
- `HwpHwpxLoaderError`: 로더 오류(`RuntimeError` 하위 클래스)
- `__version__`

두 로더는 `BaseLoader`의 `load()`와 `lazy_load()`를 제공합니다.

#### `HwpHwpxLoader` 생성자 옵션

| 옵션 | 기본값 | 허용 값 / 의미 |
| --- | --- | --- |
| `file_path` | (필수) | `str` 또는 `Path`. 확장자는 `.hwp`, `.hwpx`(대소문자 무관) |
| `mode` | `"single"` | `"single"`(문서 1개) 또는 `"elements"`(요소별 문서) |
| `extract_options` | `None` | `hwp_hwpx_parser.ExtractOptions`. 파서에 그대로 전달되며, 로더는 표 렌더링에 `table_style`, `table_delimiter`, `paragraph_separator`를 참조 |
| `include_tables` | `True` | `False`면 표와 표 안의 텍스트를 제외 |
| `include_notes` | `True` | 각주/미주 포함 여부 |
| `include_memos` | `True` | 메모 포함 여부 |
| `include_hyperlinks` | `True` | 하이퍼링크 포함 여부 |
| `include_images` | `False` | 이미지 포함 여부 |
| `images_dir` | `None` | 이미지 저장 폴더 |
| `image_document_mode` | `"metadata_only"` | `"metadata_only"` 또는 `"save_and_reference"`(`images_dir`가 있을 때 저장) |
| `on_encrypted` | `"raise"` | 암호화 문서: `"raise"` \| `"skip"` \| `"placeholder"` |
| `on_invalid` | `"raise"` | 유효하지 않은 문서: `"raise"` \| `"skip"` \| `"placeholder"` |
| `on_unsupported` | `"raise"` | 미지원 문서(예: 백엔드 없는 배포용 HWP): `"raise"` \| `"skip"` \| `"placeholder"` |
| `on_error` | `"raise"` | 파싱 중 오류: `"raise"` \| `"skip"` \| `"warn"`(로그 경고 후 건너뜀) |
| `extra_metadata` | `None` | 모든 문서의 메타데이터에 합칠 딕셔너리. `source` 등 공통 키는 덮어쓰지만, 로더가 나중에 채우는 `element_type`, `element_index`, `status`와 요소별 키는 덮어쓸 수 없음 |
| `include_extracted_at` | `True` | `False`면 `extracted_at`을 넣지 않음 |
| `distribution_backend` | `None` | `None` 또는 `"pyhwp"`. 배포용 HWP 본문 읽기(`[distribution]` 필요) |

잘못된 옵션 값은 생성 시 `ValueError`가 발생합니다. 지원하지 않는 확장자는 `ValueError`,
없는 파일은 `FileNotFoundError`가 로딩 시점에 발생하며 `on_error` 정책의 대상이 아닙니다.
`"raise"` 정책은 `HwpHwpxLoaderError`를 발생시킵니다.

#### `HwpHwpxDirectoryLoader` 생성자 옵션

| 옵션 | 기본값 | 의미 |
| --- | --- | --- |
| `dir_path` | (필수) | 읽을 디렉토리 |
| `glob` | `"**/*"` | 파일 탐색 패턴 |
| `recursive` | `True` | `False`면 `**`를 제거한 패턴으로 최상위만 탐색 |
| `extensions` | `(".hwp", ".hwpx")` | 읽을 확장자(점 생략 가능, 대소문자 무관) |
| `**loader_kwargs` | | 각 파일의 `HwpHwpxLoader`에 그대로 전달(`mode`, `on_error` 등) |

- 파일은 경로 문자열 순으로 정렬해 읽습니다.
- `on_error`(기본 `"raise"`)는 파일 단위 오류에도 적용됩니다. `"raise"`면 `HwpHwpxLoaderError`,
  `"warn"`은 로그 경고 후 다음 파일, `"skip"`은 조용히 다음 파일로 진행합니다.
- 디렉토리가 없으면 `FileNotFoundError`, 디렉토리가 아니면 `NotADirectoryError`가 발생합니다.

#### 메타데이터 키

모든 문서에 들어가는 키:

| 키 | 값 |
| --- | --- |
| `source` | 전달한 파일 경로 문자열 |
| `file_name` | 파일 이름 |
| `file_type` | `"hwp"` 또는 `"hwpx"` |
| `loader` | `"langchain_hwp_hwpx/<패키지 버전>"` |
| `parser` | `"hwp-hwpx-parser/<설치된 파서 버전>"` |
| `extracted_at` | UTC ISO 8601 시각(`include_extracted_at=True`일 때) |
| `element_type` | 아래 값 중 하나 |

`element_type` 값:

- `mode="single"`: `"document"`
- `mode="elements"`: `"body"`, `"table"`, `"footnote"`, `"endnote"`, `"memo"`, `"hyperlink"`, `"image"`
- 정책이 `"placeholder"`일 때: `"placeholder"`

`mode="elements"`에서 추가되는 키:

| 대상 | 키 |
| --- | --- |
| 모든 요소 | `element_index`: 0부터 시작하는 순번. 순서는 본문 → 표 → 각주/미주 → 메모 → 링크 → 이미지 |
| 표 | `row_count`, `col_count`, `cells`(JSON 문자열: **0부터 시작하는** `row`, `col`과 `rowspan`, `colspan`, `text`의 목록) |
| 각주/미주 | `note_type`, `note_number` |
| 메모 | `id`, `memo_id`, `author`, `referenced_text` 중 값이 있는 것 |
| 링크 | `url`, `text` 중 값이 있는 것 |
| 이미지 | `filename`, `image_format`, `saved_path`(저장했을 때) |

`placeholder` 문서에는 `element_index`가 없고 `status`(`"encrypted"`, `"invalid"`, `"unsupported"`)가
들어갑니다. `"unsupported"`이면 `unsupported_reason`도 들어갑니다.

기본 로딩 결과는 `filter_complex_metadata()` 없이 Chroma에 저장할 수 있습니다(회귀 테스트로 확인). `extra_metadata`를 쓸 때는 사용하는 벡터 저장소가 허용하는 자료형을 사용하세요.

#### 텍스트 형식

- 병합 셀은 시작 셀에 `[rowspan=2, colspan=1]`, 덮인 셀에 `[merged:R1C1]`처럼 표시됩니다(R/C는 1부터).
- 중첩 표는 상위 표의 셀 안에서 한 번만 렌더링하며, `cells`는 최상위 표의 셀 정보입니다.
- 이미지를 저장하면 `images_dir/<문서 경로 해시>/image_0000.<확장자>`처럼 순번으로 저장하고,
  원래 파일명은 `filename`에 남깁니다. 같은 문서를 같은 경로로 다시 읽으면 저장 파일을 갱신합니다.

### 6) 의존성 버전 정책

- `hwp-hwpx-parser`는 **`==1.0.0`으로 고정**합니다. 로더가 파서의 내부 API를 사용하기 때문에,
  파서의 패치 버전도 검증 없이 허용하지 않습니다.
- 파서 버전을 올릴 때는 실제 문서 회귀 테스트를 통과한 뒤 고정 버전을 바꿉니다.
  위 "1.x에서 지키는 것"이 그대로 유지되면 이 패키지의 마이너 또는 패치 버전으로 릴리스하고,
  유지할 수 없으면 2.0.0으로 릴리스합니다. 추출 텍스트가 달라지는 경우 CHANGELOG에 적습니다.
- 다른 패키지가 다른 `hwp-hwpx-parser` 버전을 요구하면 pip가 설치 충돌을 알려 줍니다.
  이 경우 이 패키지의 새 버전을 기다리거나 별도 가상환경을 사용하세요.
- `langchain-core>=1.0.0,<2.0.0`, Python `>=3.10,<4.0`을 지원합니다.
- `[distribution]`의 `pyhwp`는 `==0.1b15`로 고정합니다.

### 7) 자주 묻는 점

- 암호화 문서 복호화는 지원하지 않습니다(감지 후 정책 처리).
- OCR/레이아웃 렌더링, 원본 페이지 배치 복원은 범위 밖입니다.
- `lazy_load()`를 중간에 중단한다면 반환된 제너레이터의 `close()`를 호출해 즉시 파일을 해제하세요.
- Python 3.14에서 `langchain-core` 경고가 보일 수 있어, 실무에서는 Python 3.11/3.12를 권장합니다.

### 8) 0.x에서 업그레이드

1.0.0은 0.2.1과 사용법이 같습니다. 0.2.1 이전 버전에서 올린다면 다음을 확인하세요.

- 0.2.0: 표 중복 제거, 셀 좌표/병합 정보 보존, 이미지 저장 경로 변경이 있었습니다.
  기존 벡터 인덱스는 재생성하세요.
- 0.2.1: 표의 `metadata["cells"]`가 딕셔너리 목록에서 JSON 문자열로 바뀌었습니다.
  셀 구조를 직접 쓰는 코드는 `json.loads()`로 복원하세요.
- Colab에서 업그레이드했다면 런타임을 다시 시작한 뒤 문서 로딩부터 다시 실행하세요.

자세한 내용은 [CHANGELOG.md](CHANGELOG.md)를 참고하세요.

## English Guide

`langchain-hwp-hwpx-loader` is a pure-Python LangChain integration for Korean
`.hwp` / `.hwpx` documents.

### Why this matters

- Korean enterprise/public workflows still involve HWP-family documents.
- A 2025-10-09 industry report says that industry estimates place Hancom Office
  market share at around 30% in Korea.
- Source: [ChosunBiz](https://biz.chosun.com/it-science/ict/2025/10/09/NHYQN77XSFAWXJFFGSKU47IPZQ/)

### Installation

Default install, for regular `.hwp` (HWP 5.x) and `.hwpx` files (`langchain-core` is MIT, `hwp-hwpx-parser` is Apache-2.0):

```bash
pip install langchain-hwp-hwpx-loader
```

Only if you need to read **distribution HWP documents** (files saved with Hancom's
"save as distribution document" option), install the optional `[distribution]` extra
and pass `distribution_backend="pyhwp"`:

```bash
pip install "langchain-hwp-hwpx-loader[distribution]"
```

```python
from langchain_hwp_hwpx import HwpHwpxLoader

docs = HwpHwpxLoader("distribution.hwp", distribution_backend="pyhwp").load()
```

The `[distribution]` extra also installs `pyhwp`, which is licensed under **AGPLv3+**,
separately from this package's MIT license. Review the AGPL terms before shipping it.
Without the extra and the backend, distribution HWP files are reported as unsupported
(`on_unsupported="raise"` by default) instead of indexing their notice text.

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

### Stable in 1.x

The public API is `HwpHwpxLoader`, `HwpHwpxDirectoryLoader`, `HwpHwpxLoaderError` and
`__version__`, the constructor options and the metadata keys listed in the Korean section
"1.x에서 지키는 것" above. They stay backward compatible throughout 1.x; breaking changes
are reserved for 2.0.0. Underscore-prefixed names, internal modules such as
`parser_compat`, and the exact rendering of tables and notes are not public API.

Main options: `mode` (`"single"` | `"elements"`), `include_tables`, `include_notes`,
`include_memos`, `include_hyperlinks`, `include_images`, `images_dir`,
`image_document_mode`, `on_encrypted` / `on_invalid` / `on_unsupported`
(`"raise"` | `"skip"` | `"placeholder"`), `on_error` (`"raise"` | `"skip"` | `"warn"`),
`extract_options`, `extra_metadata`, `include_extracted_at`, `distribution_backend`.

Common metadata: `source`, `file_name`, `file_type` (`"hwp"` | `"hwpx"`), `loader`,
`parser`, `extracted_at`, `element_type`. In `elements` mode: `element_index`, and per
element `row_count` / `col_count` / `cells` (JSON string, 0-based) for tables,
`note_type` / `note_number` for notes, `url` / `text` for hyperlinks, and
`filename` / `image_format` / `saved_path` for images.

### Compatibility and version policy

- Python: `>=3.10,<4.0`
- `langchain-core>=1.0.0,<2.0.0`
- `hwp-hwpx-parser==1.0.0` (pinned, because the loader uses its internal APIs).
  A parser upgrade ships after regression tests pass: as a minor/patch release if the
  1.x contract above holds, otherwise as 2.0.0.
