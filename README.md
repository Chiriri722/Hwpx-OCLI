# Hwpx-OCLI (OfficeCLI + Hancom Plugins)

Hwpx-OCLI는 AI 에이전트와 개발자가 단일 명령줄 인터페이스로 Word(`.docx`), Excel(`.xlsx`), PowerPoint(`.pptx`) 문서와 한컴오피스 문서(`.hwpx`, `.owpml`, `.hwp`, `.hml`, `.cell`, `.show`)를 조회하고 편집할 수 있도록 확장한 OfficeCLI 포크입니다.

.NET 10 기반의 OfficeCLI 호스트(`src/officecli`)와 Rust(MSRV 1.88) 기반의 한컴 문서 플러그인 워크스페이스(`plugins/hancom`)를 함께 포함합니다. Microsoft Office나 한컴오피스를 설치하지 않아도 독립 바이너리로 동작하며, 내장 HTML 렌더링과 JSON 출력(`--json`), MCP 서버 연동을 제공합니다.

- 다국어 원본 안내: [English](README.md)(또는 원본 문서) | [한국어 상세 안내](README_ko.md) | [日本語](README_ja.md) | [中文](README_zh.md)
- 한컴 플러그인 전용 안내: [plugins/hancom/README.md](plugins/hancom/README.md) · [내부 문서 색인](docs/README.md)

## 지원 포맷과 한컴 플러그인 구성

기본 OfficeCLI의 `.docx`, `.xlsx`, `.pptx` 생성·조회·편집에 더해 네 가지 한컴 플러그인 바이너리를 제공합니다.

| 플러그인 바이너리 | 지원 확장자 | 플러그인 유형 | 주요 동작 |
| --- | --- | --- | --- |
| `officecli-hancom-hwpx` | `.hwpx`, `.owpml` | `format-handler` | 원본 패키지를 직접 열어 구조 조회(`view`, `get`, `query`) 및 허용된 본문 텍스트(`hp:p/hp:run/hp:t`) 치환·저장 |
| `officecli-hancom-hwp` | `.hwp`, `.hml` | `dump-reader` | 읽기 전용 변환 경로. 문서를 읽어 OfficeCLI `BatchItem` JSONL을 통해 `.docx`로 투영 (바이너리 `.hwp`는 선택적으로 RHWP v0.8.4+ 사용) |
| `officecli-hancom-cell` | `.cell` | `dump-reader` | 검증된 한셀(Cell 12.0300) OOXML 캐리어 문서를 바이트 동일한 `.xlsx` 형제 파일로 추출 |
| `officecli-hancom-show` | `.show` | `dump-reader` | 검증된 한쇼(Show 12.0000) OOXML 캐리어 문서를 바이트 동일한 `.pptx` 형제 파일로 추출 |

> [!NOTE]
> 본 제품은 한컴의 HWP 문서 파일(.hwp) 공개 문서를 참고하여 개발하였습니다. 참고한 공개 규격의 출처와 해시는 [docs/spec-sources.md](docs/spec-sources.md)에 기록되어 있습니다.

## 설치 및 빌드

호스트 빌드에는 .NET SDK 10.0.302(`global.json` 기준), 한컴 플러그인 빌드에는 Rust 1.88 이상과 Python 3이 필요합니다.

### 1. 개발 환경 준비 및 전체 테스트

Linux와 macOS에서는 부트스트랩 스크립트로 로컬 `.dotnet`에 SDK를 준비할 수 있습니다.

```bash
./scripts/bootstrap-dev.sh
source scripts/dev-env.sh

dotnet build src/officecli/officecli.csproj --nologo
dotnet run --project tests/OfficeCli.Tests/OfficeCli.Tests.csproj -p:NuGetAudit=false
cargo test --workspace --locked --all-targets --manifest-path plugins/hancom/Cargo.toml
```

Windows PowerShell 7(`pwsh`) 환경에서의 SDK 경로 설정과 세부 검증 절차는 [DEVELOPMENT.md](DEVELOPMENT.md)를 참고하세요.

### 2. 한컴 플러그인 설치

`plugins/hancom` 디렉터리의 설치 스크립트는 여섯 개 활성 확장자 경로(`.hwp`, `.hml`, `.hwpx`, `.owpml`, `.cell`, `.show`)를 한 번에 빌드하고 검증해 사용자 플러그인 경로에 등록합니다.

```bash
# macOS / Linux
cd plugins/hancom
./scripts/install.sh
```

```powershell
# Windows (PowerShell 7 이상 필수)
cd plugins\hancom
.\scripts\install.ps1
```

이미 빌드된 바이너리를 설치할 때는 `--no-build`(PowerShell은 `-NoBuild`), 제거할 때는 `--uninstall`(`-Uninstall`), 환경 변수 등록 값을 확인할 때는 `--print-env`(`-PrintEnv`) 옵션을 사용합니다.

## 사용법

### Office 문서 기본 작업 (.docx / .xlsx / .pptx)

```bash
# 프레젠테이션 생성 및 슬라이드·텍스트 추가
officecli create deck.pptx
officecli add deck.pptx / --type slide --prop title="4분기 보고서" --prop background=1A1A2E
officecli add deck.pptx '/slide[1]' --type shape --prop text="매출 25% 성장" --prop x=2cm --prop y=5cm

# 개요, HTML 미리보기, 라이브 감시 서버, 구조화 JSON 조회
officecli view deck.pptx outline
officecli view deck.pptx html
officecli watch deck.pptx
officecli get deck.pptx '/slide[1]/shape[1]' --json

# 템플릿 병합 및 스키마 검증
officecli merge template.docx out.docx --data '{"client":"Acme","total":"$5,200"}'
officecli validate deck.pptx
```

### 한컴 문서 조회 및 편집 (.hwpx / .hwp / .cell / .show)

```bash
# 설치된 플러그인 확인
officecli plugins list

# HWPX 문서 개요 및 요소 JSON 조회
officecli view sample.hwpx outline
officecli view sample.hwpx text
officecli get sample.hwpx '/section[1]/p[1]' --json

# HWPX 허용 텍스트 노드 수정
officecli set sample.hwpx '/section[1]/p[1]/run[1]/t[1]' --prop text="수정된 본문"
```

### AI 에이전트 및 MCP 연동

클라이언트별 MCP 서버 등록은 한 줄 명령으로 설정할 수 있습니다.

```bash
officecli mcp claude
officecli mcp cursor
officecli mcp vscode
officecli mcp list
```

## 유의사항

- `.hwpx`와 `.owpml`의 직접 저장은 단순 텍스트 노드(`hp:p/hp:run/hp:t`) 치환만 허용합니다. 저장 시 같은 폴더의 임시 파일(Copy-on-Write)에서 G0~G3 무결성 검사를 통과한 뒤 원자적으로 교체하며, 수정하지 않은 ZIP 엔트리와 헤더 바이트는 그대로 보존합니다.
- `.hwp`와 `.hml`은 원본 파일에 직접 덮어쓰지 않고 `.docx`로 투영하는 읽기 전용 경로입니다. 바이너리 `.hwp` 처리를 위해서는 외부 변환기인 `rhwp`(v0.8.4 이상)가 필요할 수 있습니다.
- `.cell`과 `.show` 플러그인은 검증된 한컴오피스 v12 OOXML 캐리어 형식을 확인해 원본 손상 없이 `.xlsx`와 `.pptx` 형제 파일을 생성하는 기능이며, 모든 구형 독점 바이너리 포맷을 변환하는 범용 변환기가 아닙니다.
- Windows에서 플러그인 설치 스크립트(`install.ps1`)를 실행할 때는 반드시 PowerShell 7(`pwsh`)을 사용해야 합니다(Windows PowerShell 5.1은 실행 전에 거부됩니다).

## 라이선스

[Apache License 2.0](LICENSE)으로 배포됩니다.
