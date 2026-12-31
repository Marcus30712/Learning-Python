# TEST_REPORT — Learning-Python

> Claude → ChatGPT 개발환경 이전을 위한 인계 문서입니다. 작성일 2026-12-31.
> 조사 기준 커밋: `5961d388e365726f64666b5cc729c6806eef8ecb` (`main`, 2026-12-21T12:48:43Z). 이 커밋의 파일과 GitHub 기록, 그리고 이날 실제로 실행한 결과만 적었습니다.
> 확인하지 못한 것은 **미확인**, 실행하지 않은 것은 **NOT RUN**으로 적었습니다.

- **PASS**: 실제 실행 후 통과 · **FAIL**: 실제 실행 후 실패 · **BLOCKED**: 환경이나 의존성 문제로 실행 불가 · **NOT RUN**: 아직 실행하지 않음
- 아래 「이번 실행」 표는 모두 **2026-12-31에 실제로 실행한 결과**입니다. 저장소 문서(LOG.md 등)에 적힌 과거의 테스트 기록은 「문서상 기록」 절에 따로 두었습니다.

## 실행 환경

Ubuntu 24.04.5 (리눅스 클라우드 작업 공간, CPU 2코어 · 메모리 7GB) · Node v22.24.0 · Python 3.13.18 · npm 10.9.9 · Playwright 1.63.0 + Chromium(Chrome for Testing 159) · WebKit 없음 · 실제 휴대폰 없음

대상: 커밋 `5961d388e365726f64666b5cc729c6806eef8ecb` (조사용 사본, 수정 없음)

## 이번 실행

| 종류 | 테스트 | 실행 명령 | 결과 | 내용 |
|---|---|---|---|---|
| 설치 | 의존성 설치 | `npm ci` | **PASS** |  |
| 단위 | 규칙 단위 테스트 | `npm test` | **PASS** | tests 908 · pass 908 · fail 0 |
| 단위 | 채점기(pytest) | `python3 -m pytest tests/py -q` | **PASS** | 286 passed |
| 내용 | 레슨 85개 정답 코드 검증 | `python3 tests/content.py --full 17` | **PASS** | 「레슨 85/85, 오류 0」 |
| 내용 | 영어 레슨 검증 | `python3 tests/content.py --lang en --full 17` | **PASS** | 「레슨 85/85, 오류 0」 |
| 내용 | 영어·한국어 레슨 모양 같은지 | `python3 tests/lesson_parity.py` | **PASS** | 17 chapter(s), 0 failed |
| 내용 | 영어 화면 문구 빠짐 | `python3 tests/i18n_coverage.py` | **PASS** | 0 failed |
| 문서 | README가 데이터와 맞는지 | `python3 tools/readme_gen.py --check` | **PASS** | 레슨 85 · 심화 51 · 문제 1025 · 판 v0.22.1 |
| 빌드 | 배포 파일 만들기 | `python3 build.py` | **PASS** |  |
| 빌드 | 배포 파일 검사 | `python3 tests/build_test.py` | **PASS** | 45 passed, 0 failed. 실행하면 추적 중인 `docs/img/icon-180.png`를 다시 씀(이 환경에서 1바이트 달라짐) — 조사용 사본에서는 되돌림 |
| 브라우저 | 브라우저 안 Pyodide 실행·채점 | `python3 tests/grader_browser.py` | **PASS** | pass 36, fail 0 |
| 브라우저 | 화면 순회(172개 시험) | `python3 tests/flow.py` | **PASS** | 172 passed, 0 failed (단독 실행 1,434초). 첫 실행은 다른 테스트와 함께 돌려 25분 제한에 걸려 끝나지 못했고(107 통과 시점), 그때 `test_guard_room_switch_while_loading` 1건이 실패 — 단독으로 다시 돌리니 통과. 부하에 민감한 테스트로 판단. 실행하면 추적 중인 `docs/img/guard-g1.png`·`guard-replay.png`를 다시 씀(되돌림) |
| 시뮬레이션 | 바이트 경제 30일 | `node tests/sim/economy.js` | **NOT RUN** |  |
| 의존성 | 취약점 점검 | `npm audit` | **FAIL** | high 1건(ws, 간접 의존성). 해결하지 않음(이관) |
| 브라우저 | WebKit(사파리 엔진) 확인 | - | **BLOCKED** | 이 환경에 Playwright WebKit이 설치돼 있지 않음. 설치 뒤 `*_wk.py`/`wk.py` 실행 |
| 기기 | 실제 휴대폰(아이폰·안드로이드) 확인 | - | **NOT RUN** | 이 환경에 실제 기기가 없음. 소유자가 직접 확인 |

합계: PASS 12 · NOT RUN 2 · FAIL 1 · BLOCKED 1

## 실패와 오류

- 취약점 점검: high 1건(ws, 간접 의존성). 해결하지 않음(이관)

## 실행하지 못한 것과 후속 실행 방법

- 바이트 경제 30일 (NOT RUN):  → `node tests/sim/economy.js`
- WebKit(사파리 엔진) 확인 (BLOCKED): 이 환경에 Playwright WebKit이 설치돼 있지 않음. 설치 뒤 `*_wk.py`/`wk.py` 실행
- 실제 휴대폰(아이폰·안드로이드) 확인 (NOT RUN): 이 환경에 실제 기기가 없음. 소유자가 직접 확인

## CI(GitHub Actions) 최종 결과

| 작업 | 브랜치 | 계기 | 결과 | 커밋 | 시각(UTC) |
|---|---|---|---|---|---|
| pages build and deployment | gh-pages | dynamic | success | 769f2c6 | 2026-11-29T15:16:35Z |
| pages build and deployment | gh-pages | dynamic | success | eee1164 | 2026-11-18T03:03:58Z |
| pages build and deployment | gh-pages | dynamic | success | 5568b46 | 2026-11-16T00:32:48Z |

**이 저장소에는 CI가 없습니다.** Actions 기록은 Pages 배포뿐입니다.

## 문서상 기록 (이번에 다시 확인하지 않은 과거 기록)

- LOG.md의 판마다 「검증」 절이 있습니다. `docs/plans/ledger.md`에 판정 기록(C1~)이 있습니다.
- `docs/device-checklist.md`: 실제 아이폰에서 확인할 목록(일부만 확인됐다고 LOG에 적힘).
