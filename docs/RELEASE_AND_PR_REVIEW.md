# Windows 배포본과 미병합 변경 검토

## v0.1.3 정식판 범위

정식 v0.1.2에 [#12](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/12)의 AP 현황 CSV 수정과 네 가지 회귀 시험만 이식했습니다. 현황을 떠난 뒤 도착하는 다운로드와 오류, 다시 돌아왔을 때의 이전 응답을 무시하고 같은 화면에서 진행한 정상 다운로드는 유지합니다. 화면 변경 코드는 #10의 `2c56864`와 동일합니다. #12의 기반인 #9와 그 선행 변경은 포함하지 않았습니다.

[정식판 v0.1.3 배포 페이지](https://github.com/sebia1993/aruba-airwave-ap-monitor/releases/tag/v0.1.3)에서 실제 Windows 검증 기록과 ZIP의 SHA-256을 확인하세요. 배포 전에는 [최신 정식판](https://github.com/sebia1993/aruba-airwave-ap-monitor/releases/latest)을 사용하세요.

## 이전 배포본과 PR 검토 기록

아래는 v0.1.3 이식 전 2026-12-26 기준 스냅샷입니다. [현재 열린 PR](https://github.com/sebia1993/aruba-airwave-ap-monitor/pulls)에서 아래 커밋 이후의 수정과 검토 결과를 확인하세요.

## 배포 파일 확인

공개 ZIP 두 개의 SHA-256을 GitHub 자산 정보와 대조했습니다. 두 파일 모두 최상위 실행기와 `metadata/VERSION.json`이 있으며, 그 안의 버전과 소스가 해당 태그에 일치합니다. ZIP 내용 확인과 현장 접속 시험은 구분합니다.

| 배포 구분 | ZIP의 소스 커밋 | SHA-256 |
| --- | --- | --- |
| [v0.1.2](https://github.com/sebia1993/aruba-airwave-ap-monitor/releases/tag/v0.1.2) | [`10cc8ff`](https://github.com/sebia1993/aruba-airwave-ap-monitor/commit/10cc8ff47ec1e4418bd97b3d62a336b6779c3a3c) | `d0b87b274182ed4f3a4792626e21ef2222a5be1a12e52262b7fa9310e592a4ff` |
| [v0.1.3-preview.9](https://github.com/sebia1993/aruba-airwave-ap-monitor/releases/tag/v0.1.3-preview.9) | [`edc2679`](https://github.com/sebia1993/aruba-airwave-ap-monitor/commit/edc267911719da5b2905a36fea753d01efaccefa) | `e62ec71294512f148945bdfd6a3ee4dbf39035729cf0f81633a57338ed707ed3` |

[프리뷰 검증 기록](https://github.com/sebia1993/aruba-airwave-ap-monitor/actions/runs/45195456107)과 [#9 후속 검증 기록](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/9#issuecomment-7166413353)은 대상 코드가 다릅니다. 프리뷰에는 안전 진단 JSON과 실행 버전 조회가 포함됩니다. #9의 후속 작업인 AP별 Up/Down 이력, 24시간 반복 장애 선별과 관리 지정은 이 ZIP에 포함되지 않습니다. 합성 2천·5천 대 검증만으로 실제 AirWave의 24시간 운영 결과를 판단할 수 없습니다.

## 검토 순서

아래 기준은 각 PR의 비교 대상입니다. #2부터 #7까지는 앞 PR을 기반으로 쌓여 있어 검토 중 하위 브랜치를 먼저 삭제하면 후속 비교가 어려워집니다. 각 단계에서 대상 브랜치와 실제 변경 파일을 다시 확인합니다.

| PR | 기준 | 검토 커밋 | 변경과 다음 확인 사항 |
| --- | --- | --- | --- |
| [#2](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/2) | main | `7e4b0a0` | 서버 이름과 신뢰 체인의 진단 결과를 각각 표시하는지 확인합니다. |
| [#3](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/3) | #2 | `6ea56ff` | 임시 인증서 지문을 사용하는 조건과 만료·해제 동작을 확인합니다. |
| [#4](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/4) | #3 | `e1cc929` | 사건을 바꿀 때 조치 기록의 대상과 제외 AP 검색 결과를 점검합니다. |
| [#5](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/5) | #4 | `a3015d0` | 장애·미확인 AP 우선 표시와 필터 변경 후의 선택 상태를 확인합니다. |
| [#6](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/6) | #5 | `1a24c11` | 최초 Live 연결 안내에서 연결 성공과 수집 완료가 구분되는지 확인합니다. |
| [#7](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/7) | #6 | `8378499` | 오류 도움말과 업데이트 점검을 확인합니다. 현장 HTTP 403의 원인은 별도 확인이 필요합니다. |
| [#8](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/8) | #7 | `87eb83b` | 대체 구현으로 보류합니다. [Windows 검사 취소](https://github.com/sebia1993/aruba-airwave-ap-monitor/actions/runs/45189208337)를 통과로 계산하지 않습니다. 실제 브라우저와 반복 관측 시험에서 #9에 없는 범위를 대조합니다. |
| [#9](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/9) | #7 | `281f303` | 우선 검토합니다. [후속 Windows 검사](https://github.com/sebia1993/aruba-airwave-ap-monitor/actions/runs/45631893127)와 함께 진단 값, 실행 경로에 따른 버전 표시, CSV의 회차 고정을 재확인합니다. |
| [#10](https://github.com/sebia1993/aruba-airwave-ap-monitor/pull/10) | main | `2db4456` | 별도 초안입니다. [기존 Windows 검사](https://github.com/sebia1993/aruba-airwave-ap-monitor/actions/runs/48540378029)는 main 기반입니다. #9에서는 화면 이탈 뒤 늦은 CSV 응답과 오류가 새 화면에 영향을 주지 않는지 다시 시험합니다. |

## 중복과 충돌

- #8과 #9는 같은 #7에서 갈라진 대안입니다. 두 변경을 함께 적용하면 Windows 워크플로, 빠른 시작 안내, 앱 초기화, 화면 JS·HTML, 도움말 시험, 패키징 시험 등 7개 파일이 충돌합니다. #9를 기준으로 #8의 고유 시험만 비교하고 중복 구현을 그대로 합치지 않습니다.
- #10과 #9의 조합은 `tests/Frontend/requirements-ui.test.mjs`에서 충돌합니다. #9의 경고 요약과 URL 관련 시험 환경을 보존하고 CSV 지연 응답 시험을 추가합니다. 정상 다운로드, 화면 이탈, 화면 복귀, 지연 오류를 각각 확인합니다.
- 충돌 수는 위 커밋 쌍에 대한 `git merge-tree --write-tree` 모의 결과입니다. 이 기록은 기존 PR 종결, 병합 또는 배포 승인을 뜻하지 않습니다.
