# TWHomeDB

테일즈위버 도구들이 읽는 **공개 데이터 저장소**입니다. TWChatOverlay · TWEtaChecker 가 `raw.githubusercontent.com/TWHome-Git/TWHomeDB/main/` 에서 받습니다.

| 파일 | 내용 | 누가 고치나 |
|---|---|---|
| `eta_ranking.json` · `eta_meta.json` · `eta_history.json` · `ranking_index.json` | 에타 랭킹 (매일 08시대) | 자동으로 올림 (`Auto-update` / `Index` 커밋). 2026-12-31 까지는 테일즈DB 서버, 2027-01-01 부터는 이 저장소의 GitHub Actions |
| `BossTimer.json` · `DropItem.Json` · `EquipmentData.json` · `manifest.json` · `Recapture supplies.png` | 보스 타이머·드롭 아이템 등 | 손으로 고침 (바꾸면 `manifest.json` 판 번호도 올림) |

`ranking_index.json` 은 날짜 → 그날 기준 `eta_ranking.json` 커밋 SHA 입니다.

## 에타 랭킹 자동 수집 (GitHub Actions)

- 워크플로 `.github/workflows/update.yml` 이 수집기 `TWETA/` (.NET + Playwright 크롬) 를 돌려 넥슨 에타 랭킹 페이지를 읽고 위 네 파일을 커밋합니다.
- 매일 06:23 KST 에 예약돼 있고, 랭킹이 갱신될 때까지 (보통 08:13~08:19 KST) 기다렸다가 수집합니다. 수집은 약 30분 걸립니다.
- 예약 실행은 워크플로의 `AUTO_FROM` 날짜 (2027-01-01) 부터 수집합니다. 그 전에는 아무것도 하지 않고 끝납니다.
- 손으로 돌리기: Actions → Daily Data Update → Run workflow. 날짜와 상관없이 바로 수집합니다.
- 4시간 안에 갱신이 없으면 그 실행은 실패로 끝나고, 그날 날짜는 전날 랭킹을 가리킵니다. 갱신된 뒤 손으로 한 번 돌리면 됩니다.
