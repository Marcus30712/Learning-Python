# KNOWN_ISSUES — Learning-Python

> Claude → ChatGPT 개발환경 이전을 위한 인계 문서입니다. 작성일 2026-12-31.
> 조사 기준 커밋: `5961d388e365726f64666b5cc729c6806eef8ecb` (`main`, 2026-12-21T12:48:43Z). 이 커밋의 파일과 GitHub 기록, 그리고 이날 실제로 실행한 결과만 적었습니다.
> 확인하지 못한 것은 **미확인**, 실행하지 않은 것은 **NOT RUN**으로 적었습니다.

## 알려진 문제와 한계

1. LICENSE 파일이 없습니다.
2. CI가 없어 올릴 때 자동으로 테스트가 돌지 않습니다.
3. 테스트가 추적 중인 그림을 다시 씁니다: `tests/build_test.py` → `docs/img/icon-180.png`, `tests/flow.py` → `docs/img/guard-g1.png`·`guard-replay.png`. 이번 환경에서는 내용이 조금 달라져 `git status`에 변경으로 잡혔습니다. 테스트 뒤에 의도하지 않은 그림 변경을 커밋하지 않도록 `git status`를 확인하세요.
4. `tests/flow.py`의 `test_guard_room_switch_while_loading`은 컴퓨터가 바쁠 때 실패할 수 있습니다(다른 테스트와 함께 돌린 첫 실행에서 1회 실패, 단독 실행에서는 통과). 화면 테스트는 다른 무거운 작업과 함께 돌리지 마세요.
5. 배포 방법이 문서에 없습니다.
6. 사파리(WebKit)에서 시험하지 못했습니다(`docs/device-checklist.md`).
7. 주소가 바뀌어 옛 주소의 학습 기록이 저절로 넘어오지 않습니다(내보내기/가져오기로 옮김).
8. LOG.md의 「한눈에 보기」 표가 오래된 판부터 시작하고 최신 판이 표 중간에 섞여 있어 찾기 어렵습니다.
9. `docs/개발-정리.md`는 v0.9까지의 정리라 지금(v0.22.1)과 숫자가 다릅니다.

## 먼저 풀어야 하는 것 (이관 목록의 「높음」)

- **LICENSE 파일** — 없음. README는 쓰는 도구의 라이선스만 밝히고 이 저장소 자체의 조건은 없음. Learning-SQL(이 코드에서 파생)은 MIT
- **배포 절차 문서화** — 문서 없음. -

자세한 남은 일은 `DEVELOPMENT_STATUS.md`, 보안 점검 결과는 통합 인계 묶음(공개 저장소에는 올리지 않음), 권리관계는 `LICENSE_AND_ASSET_REPORT.md`.
