# 현재 작업 상태

- 마지막 수정 날짜: 2026-10-26 (Asia/Seoul)
- 브랜치: `main`. 이번 작업 기준 커밋: `bd7e055` (한 줄 소개 수정).
- 이번 커밋 작성 시작 시 `PROJECT_CONTEXT.md`, `index.html`, `styles.css`에 미커밋 변경이 있었습니다. 현재 차이인 카드 하단 정렬과 동료 감상 삭제를 함께 커밋합니다. 기존 소개 문구는 그대로 유지합니다.
- 원격은 앞선 작업에서 `431fd8aacaad011a5ded588ead4c28c81dafb0f9`까지 병합했습니다. 이번에는 fetch·원격 검증·push·배포를 실행하지 않았습니다.

## 이번 완료: 앱 카드 동료 감상 삭제와 버튼 정렬 커밋

- 사용자 요청으로 `index.html`의 사이 앱 카드에서 `동료의 한 줄 감상` 제목과 인용문 전체를 삭제했습니다. `styles.css`의 사용하지 않는 `.app-peer-feedback` 규칙3개도 제거했습니다.
- 기존 카드 하단 버튼 정렬, 앱 설명과 링크, 다른 리추얼의 동료 피드백, 소개 문구·사진·기록은 유지했습니다.
- Node/Playwright 인라인 검사: 1280·390·320px에서 감상 요소 제거, 앱 링크 유지, 가로 넘침 없음 확인. `git diff --check` 통과.
- 주요 파일: `index.html`, `styles.css`, `PROJECT_CONTEXT.md`. push·배포·SQL 미실행, 실제 배포 브라우저는 미확인입니다.
- 다음 단계: 로컬 `index.html` → 대표작에서 감상이 빠진 사이 앱 카드를 확인합니다. 앞선 `.checks/project-actions-aligned-*.png`는 감상 삭제 전 화면입니다.

## 앞선 완료: 제출·출석·리추얼 누적 기록 갱신

- 사용자가 제공한 2026-10-26 출석표, 제출 현황, `C:/Users/tjsal/Downloads/ritual-history-2026-10-25.json`을 입력했습니다.
- 주요 입력: `record-input/attendance.json`, `record-input/rituals.json`, `record-input/submissions.json`. 검증 기준일을 맞추기 위해 `record-input/manifest.json`의 asOf도 2026-10-26으로 갱신했습니다. 전체 과정 기간은 2026-08-11~2026-11-12 유지.
- 출석: 훈련일50일, 인정49일(일반48·공가1), 확정 전1일, 결석0일, 출석률98%. 10/15는 제공된 확정 출석으로 교체하고 10/16~10/26을 제공 표 그대로 반영했습니다. 10/26의 입퇴실 시각은 빈 문자열이며 확정 전입니다. 제공되지 않은 휴일/날짜를 만들지 않았습니다.
- 리추얼: 첨부 JSON의 days를 ritualDays로 변환하고 날짜별 source를 추가했습니다. 2026-08-11~2026-10-25의 71일, 아침71회·마무리71회·총142회. 모든 날짜·open·close 원문은 첨부 JSON과 객체 비교로 일치함을 확인했습니다. 파일에 이미 있는 `(이름 가림)`은 임의로 복원하지 않았으며 일반 단어가 함께 가려진 부분도 원문 그대로 유지했습니다.
- 제출: T01~T11과 BR-A, 총12건·최종 확인 완료12건. T03·T05는 제공 목록 중 마지막 제출만 유지했습니다. BR-A는 2026-10-16 11:09 제출·첨부명 record-updater.zip으로 source에 기록했습니다. 결과 주소 보기 표시는 있으나 실제 URL과 제출 본문은 제공되지 않았으므로 추정하지 않았습니다. body는 빈 문자열로 두어 T01~T11의 기존 제출 본문을 유지하고 BR-A는 본문 미제공 안내를 표시합니다.
- 입력 도구가 T숫자 코드만 허용하던 제약을 `scripts/import_records.js`에서 T01 또는 BR-A 형식으로 확장했습니다. BR- 뒤 영문 대문자 한 글자만 허용하며 기존 코드 검증은 유지합니다. `scripts/test_import_records.js`에 정상 BR-A 집계·표시 및 잘못된 코드 거절 검사를 추가하고 `docs/RECORD_IMPORT.md`를 갱신했습니다.
- 개인정보 검토: 첨부는 peerNamesMasked=true이며 구조화된 동료명은 가려져 있습니다. 이름형 후보는 본인 이름으로 확인했고 일반 연락처·비밀값 검증도 통과했습니다. privacyReviewed=true는 현재 입력 검토 후 유지했습니다.
- `node scripts/import_records.js --preview`로 집계를 검토한 뒤 `node scripts/import_records.js --yes`로 기존 승인 장면을 유지해 반영했습니다. 새 후보 장면을 자동 채택하지 않았습니다.
- 사이트 데이터는 `data/records-import.js`, 검토·결과·승인 기록은 `generated/`에 갱신했습니다. 두 records-import.js의 바이트 일치와 이전/현재 ritualExcerpt 객체 일치를 확인했습니다.

## 검사와 실제 결과

- `node .checks/update-records-20261026.cjs`: 입력 변환, 출석50·인정49·98%, 리추얼71·142회, 제출12건, 첨부 리추얼 원문 일치 검증 통과. 이 스크립트는 단발성 입력 변환용이므로 다시 실행하지 않습니다.
- `node scripts/import_records.js --preview`, `node scripts/import_records.js --yes`: 성공.
- `node --check scripts/import_records.js`, `node --check scripts/test_import_records.js`: 통과.
- `node --test scripts/test_import_records.js`: 34개 전부 통과. 임시 폴더 생성·수정이 가능한 정상 로컬 권한으로 실행했습니다.
- `node .checks/verify-updated-records.cjs`: 통과. Chrome headless 로컬 file://의 1280·390·320px에서 출석98%/50/49, 리추얼71/142, 제출12건, BR-A/T03/T05 버튼 각1개, BR-A 모달 제목/확인 상태, 기준일, 컬러 사진, 가로 넘침/페이지 오류 없음 확인. 이전 승인 장면 유지와 생성/사이트 JS 바이트 일치도 확인했습니다.
- 첫 임시 UI 검사는 모달 제목에 과제 코드가 들어간다고 가정해 실패했습니다. 기존 UI의 실제 제목 `Studio 마지막 과제 A`를 검사하도록 수정한 최종 검사에서 통과했으며 서비스 표시 코드는 바꾸지 않았습니다.
- 화면: `.checks/updated-records-{1280,390,320}.png`. `git diff --check` 통과.
- 실제 배포 사이트·Supabase·제출 시스템에서 상태를 직접 확인하지 않았습니다. 제출 완료 상태는 사용자가 제공한 기록을 반영한 것입니다. SQL·push·배포 미실행.

## 유지한 사이트 상태와 복구 자료

- 앞선 흑백 UI 스타일, 원본 컬러 사진, 최신 이야기5편, Word3개, 사이 앱 카드/동료 감상, 사용자 소개 문구를 유지했습니다. 이번에는 화면 HTML/CSS/동작 코드를 수정하지 않았습니다.
- 이전 입력4개와 사이트 데이터·승인 장면은 `.checks/records-before-20261026/`에 보관했습니다. `.checks/`는 Git 제외 임시 자료입니다.
- 이전 병합 복구 브랜치: `codex/before-monochrome-integration` (`c9616da`). 이전 소개 문구 안전 사본은 `safety: monochrome integration preexisting tagline changes` stash에도 있습니다. 이미 소개 문구를 복원했으므로 다시 적용하지 않습니다.

## 실행 명령과 다음 단계

1. 로컬 `index.html` 새로고침 → 13주간의 기록에서 출석98%·리추얼142회·과제12건 및 상세 모달을 확인합니다. 재검사는 `node .checks/verify-updated-records.cjs`.
2. 다음 누적 자료도 record-input의 전체 내역을 갱신하고 manifest.asOf를 자료 확인 기준일로 맞춥니다. `node scripts/import_records.js --preview` → `node scripts/import_records.js`로 반영합니다. 기존 장면 유지는 `--yes`, 새 후보 채택은 별도 명시 선택입니다. 상세 형식은 `docs/RECORD_IMPORT.md`.
3. 사용자 요청이 있으면 `node scripts/package_records.js`로 최신 입력·소스를 포함한 장치 ZIP을 재생성합니다. 이번에는 ZIP을 재생성하지 않았으므로 기존 deliverables의 ZIP은 이번 입력 갱신 이전 버전입니다. BR-A 제출 기록의 파일명은 실제로 제출했던 record-updater.zip을 그대로 유지합니다.
4. 실제 공개 반영은 별도 배포가 필요합니다. 공개 전 원격 차이를 다시 확인하고, 사용자 지시에 따라 push·배포 후 브라우저 표시를 확인합니다. 직접 push하지 않습니다.
5. Word는 `assets/documents/`의 직접 편집 파일을 사용합니다. 논문 수정 후에는 `node scripts/build_paper.js`로 표시 데이터를 갱신합니다. 이번에는 Word 최종 배치·전체 제출물 공식 평가를 수행하지 않았습니다.
