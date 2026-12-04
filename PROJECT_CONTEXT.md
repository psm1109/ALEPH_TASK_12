# 현재 작업 상태

- 마지막 수정 날짜: 2026-12-04 (Asia/Seoul)
- 브랜치: `main`. 이번 작업 기준 커밋: `b1fd233` (`fix: 제출물 화면에서 현재 포트폴리오 카드 제외`).
- 시작 시 작업 트리는 깨끗했습니다. 로컬 `origin/main` 추적 참조는 `77163f2`였습니다. 원격 fetch는 실행하지 않았습니다.
- 기록 기준일: 2026-11-12. 전체 과정 기간: 2026-08-11~2026-11-12.

## 완료 작업

- `app.js`, `index.html`, `styles.css`에서 결과물 URL이 있는 과제는 기존 미리보기로, URL이 없는 과제는 아래 ‘제출 내용만 보기’ 목록으로 표시합니다. 현재 T09~T11은 제목과 제출 내용 버튼이 있는 행으로 표시됩니다. 화면 전체 집계는 11건입니다.
- `app.js`에서 현재 포트폴리오 자체에 해당하는 ‘Studio 마지막 과제 A’(`BR-A`)를 제출물 목록과 화면 집계에서 제외했습니다. 화면에는 T01~T11 11건이 표시되며 입력·생성 데이터에는 실제 제출 기록 12건이 보존됩니다.
- 사용자 제공 부산 B반 출석표 63행을 `record-input/attendance.json`에 반영했습니다. 훈련·재적일 63일, 출석 인정 63일(공가 1일 포함), 결석 0일, 확정 전 0일, 출석률 100%입니다. 지각·조퇴·외출에 해당하는 기록은 10/19 외출과 11/12 조퇴로 2회입니다. 날짜별 입실·퇴실·외출 시각과 비고를 입력했습니다.
- 첨부 `ritual-history-2026-11-15.json`의 날짜별 리추얼을 2026-11-12까지 `record-input/rituals.json`에 반영했습니다. 86일, 아침 86회, 마무리 86회입니다. 자유 서술에 남은 제3자 식별 표현을 가렸습니다.
- `record-input/manifest.json`의 `asOf`를 2026-11-12로 갱신했습니다. 과제 입력 12건과 승인된 리추얼 장면을 유지했습니다.
- 기준 커밋에서 기존 도구로 `data/records-import.js`와 `generated/`의 미리보기·결과·승인 기록을 다시 생성했습니다.
- 지원 문서는 `assets/documents/`에 있습니다. 이력서는 기준 커밋에서 사용자 제공 Word 파일로 교체되어 있습니다.

## 검사 명령과 실제 결과

- 이번 변경에서 `node --check app.js`, `git diff --check` 통과 및 `node --test scripts/test_import_records.js` 34개 통과. 로컬 Chrome 1280·390·320px에서 T01~T08 미리보기, T09~T11 별도 목록 및 상세 열기·닫기 후 버튼 포커스 복원, 전체 집계 11건, BR-A 화면 제외를 확인했습니다. 페이지 오류와 모달 가로 넘침은 없었습니다.
- 아래 검사는 앞선 출석·리추얼 데이터 갱신 당시 결과입니다.
- `node scripts/import_records.js --preview` 및 `node scripts/import_records.js --yes` 성공. 미리보기에서 출석 63일·100%, 리추얼 86일·172회, 과제 12건을 확인했습니다. 입력 도구의 연락처·비밀값 형식 검사도 통과했습니다.
- `node --test scripts/test_import_records.js` 34개 통과. `node --check data/records-import.js`, `node --check generated/records-import.js`, `git diff --check` 통과.
- 로컬 Chrome의 1280·390·320px 화면에서 기록 카드 세 개, 출석 상세 63행, 10/19 외출과 11/12 조퇴 표시, 최근 1주와 개강일부터 버튼, 리추얼 날짜 상한 11/12를 확인했습니다. 브라우저 오류나 페이지 가로 넘침 없이 통과했습니다. 과제 데이터·승인 장면의 이전 결과 일치 및 사이트와 생성 JS의 바이트 일치도 확인했습니다.

## 미확인 항목과 다음 단계

- 실제 GitHub 배포 사이트와 Supabase는 확인하지 않았습니다. SQL 실행 및 push·배포는 수행하지 않았습니다.
- 로컬에서는 `index.html`을 열고 ‘13주간의 기록’에서 ‘제출 과제 자세히 보기’를 눌러 결과물 미리보기와 별도 목록을 확인합니다. 공개 갱신이 필요할 때는 원격 차이와 배포 경로를 확인하고 승인된 방식으로 배포한 뒤 공개 페이지에서 같은 표시를 대조합니다.
- 다음 누적 갱신 시 `docs/RECORD_IMPORT.md`에 따라 `record-input/`의 누적 JSON과 기준일을 갱신하고 `node scripts/import_records.js --preview`로 확인합니다. `node scripts/import_records.js --yes`는 기존 장면을 유지하며 반영합니다.
- 제출용 ZIP은 이번 작업 범위에서 다시 생성하지 않았습니다. 최신 입력을 넣은 ZIP이 필요한 경우 `node scripts/package_records.js`로 생성합니다.
