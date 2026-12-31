# PROJECT_OVERVIEW — Learning-Python

> Claude → ChatGPT 개발환경 이전을 위한 인계 문서입니다. 작성일 2026-12-31.
> 조사 기준 커밋: `5961d388e365726f64666b5cc729c6806eef8ecb` (`main`, 2026-12-21T12:48:43Z). 이 커밋의 파일과 GitHub 기록, 그리고 이날 실제로 실행한 결과만 적었습니다.
> 확인하지 못한 것은 **미확인**, 실행하지 않은 것은 **NOT RUN**으로 적었습니다.

## 리아와 파이썬! (Learning-Python)

리아 교수와 하루 5~10분, **휴대폰 브라우저에서 Python을 첫 코드부터 데이터 시각화까지** 배우는 무료 학습 웹앱입니다. 설치 없이 브라우저 안에서 진짜 파이썬이 실행되고 바로 채점됩니다. 한국어와 영어를 지원합니다.

- **분량**(README, 생성기가 데이터에서 센 값): 17장 · 레슨 85 · 심화 레슨 51 · 문제 1,025 · 텃밭 주문 29 · 경비실 보안 사건 60 · 공방 작품 5 · 레벨 1~30 · 일일 퀘스트 7종 · 배지 20 · 의상 13.
- Learning-SQL(두억이와 SQL!)의 **바탕 코드**입니다(v0.9를 복사해 만듦).

## 기본 정보

| 항목 | 내용 |
|---|---|
| 분류 | D. 학습 |
| 저장소 | https://github.com/Marcus30712/Learning-Python (공개) |
| 서비스 주소 | https://marcus30712.github.io/Learning-Python/ |
| 현재 판 | v0.22.1 (앱 2026-11-29 배포, 그 뒤 문서만 변경) |
| 기본 브랜치 | `main` |
| 조사 기준 커밋 | `5961d388e365726f64666b5cc729c6806eef8ecb` |
| 배포 방식 | `gh-pages` 브랜치에 빌드 결과(`dist/`)를 올리는 방식(마지막 배포 커밋 메시지 「deploy v0.22.1 (79ab6bd)」, 2026-11-29). **올리는 명령·절차는 문서에서 찾지 못했습니다(미확인).** main의 그 뒤 변경은 문서뿐입니다. |
| 라이선스(요약) | LICENSE 파일 없음 |
| 파일 수 / 크기 | 349개 / 12.2MB |
| 브랜치 / PR | 브랜치 4개 · PR 1개(합쳐짐 1, 열림 0) |
| 이전 준비 상태 | **PARTIAL — 일부 자료 또는 검증이 미완료** — 테스트는 통과하고 학습 순서·실습 환경·재현 방법이 문서화돼 있습니다. 다만 LICENSE 파일이 없고, CI가 없으며, 배포 절차가 문서에 없습니다. |

## 기술 스택

- 자바스크립트(ES 모듈) + esbuild(묶기)
- Pyodide 314.0.7(브라우저 안 파이썬, MPL-2.0) — 배포판은 같은 사이트의 `pyodide/`에서 불러옴(외부 요청 없음, v0.19.2)
- CodeMirror 6(코드 입력기, MIT)
- Python 3(빌드·생성 도구·내용 점검), Node 22(단위 테스트)
- Playwright + Chromium(브라우저 테스트)
- 서비스 워커, localStorage(`ria-python.save`)
- GitHub Pages(gh-pages)

## 이 폴더의 문서

| 문서 | 내용 |
|---|---|
| `PROJECT_OVERVIEW.md` | 무엇인지, 어디에 있는지, 지금 어떤 상태인지 |
| `ARCHITECTURE.md` | 코드가 어떻게 짜여 있는지와 프로젝트 고유의 구조 |
| `REPOSITORY_MAP.md` | 폴더와 파일의 지도, 손대면 안 되는 생성물 |
| `FILE_INVENTORY.csv` | 전체 파일 목록(경로·유형·크기·역할·관리 메모) |
| `DEVELOPMENT_STATUS.md` | 끝난 일, 남은 일(이관 목록), GitHub 상태 |
| `TEST_REPORT.md` | 이번에 실제로 실행한 테스트와 결과 |
| `LICENSE_AND_ASSET_REPORT.md` | 라이선스와 에셋 출처 |
| `KNOWN_ISSUES.md` | 알려진 문제와 한계 |
| `NEXT_DEVELOPMENT_PLAN.md` | 다음에 할 일의 순서 |
| `HANDOVER_TO_CHATGPT.md` | ChatGPT가 가장 먼저 읽을 한 장 |

보안 점검 결과는 공개 저장소에 올리지 않고 소유자가 가진 통합 인계 묶음에만 두었습니다.
