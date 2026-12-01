# 몽몽 비서실 · Mongmong Office

폰에서 홈 화면에 추가해 앱처럼 쓰는 **나만의 하루 현황판**입니다.
오늘 각 채널에서 몇 편을 만들었는지, 정기 루틴이 어디까지 돌았는지, 내가 직접 확인해야 할 일이 무엇인지를 한 화면에서 봅니다.

- 주소: https://chhr0316.github.io/mongmong-office/
- 구성: `index.html` (화면) + `status.json` (현황 데이터) + `chat.json` (톡방 데이터) + `manifest.json` / `sw.js` (홈 화면 추가·오프라인)
- 폰에서 주소를 연 뒤 브라우저 메뉴의 **홈 화면에 추가**를 누르면 앱처럼 열립니다.

## 현황은 어떻게 바뀌나요

화면은 `status.json` 하나만 읽어요. 그래서 현황을 새로 정리할 때는 `index.html`을 건드리지 않고
`status.json`의 값만 바꿔서 올리면 됩니다. 반영은 새로고침하면 바로 돼요.

`status.json`의 칸:

| 키 | 뜻 |
| --- | --- |
| `updatedAt` | 정리한 시각 |
| `dateLabel` / `dateText` | 헤더의 `LIVE · 12.01` 과 아래 날짜 문구 |
| `summaryMessage` | 배너 위 말풍선 한 줄 |
| `metrics` | 요약 지표 4칸 (`value`, `unit`, `label`) |
| `channels` | 채널 카드 (`icon`, `name`, `handle`, `state`, `stateLabel`, `summary`, `items[]`) — `state`는 `done` / `preparing` / `watching` |
| `routine` | 매일 정기 루틴 시간표 (`time`, `title`, `note`, `state`) |
| `upcoming` | 다가오는 일정 (`date`, `dday`, `title`, `note`, `state`) |
| `checks` | 체크리스트 (`id`, `text`, `hint`) |
| `notes` | 홈 하단 작은 메모 |

체크리스트의 체크 표시는 `localStorage`에만 저장돼서 이 폰 밖으로 나가지 않아요.

## 💬 톡방 탭

네 번째 탭은 몽몽과 주고받는 톡방입니다. 메시지는 `chat.json`에 쌓이고, 전송은 GitHub REST API로 `chat.json`을 바로 커밋합니다.

- 보내려면 오른쪽 위 **⚙️ 연결**에서 Fine-grained token을 한 번 저장해야 해요(이 저장소만 · `Contents: Read and write`). 토큰은 이 폰 브라우저의 `localStorage`에만 있고 서버로 보내지 않습니다.
- 보낸 메시지는 15분마다 도는 점검 작업이 읽어서 처리하고, 답글을 `chat.json`에 다시 올려 줍니다.
- `chat.json`의 칸: `updatedAt`, `messages[]` (`id`, `sender`=`mongmong`/`user`, `name`, `text`, `createdAt`, 답글이면 `replyTo`)

## 이 저장소에 담지 않는 것

이 저장소는 공개되어 있습니다. 그래서 이름·연락처·주소·이메일·계정 비밀번호·접속 키 같은 개인정보는
여기에 두지 않고, 공개된 채널 이름과 **오늘의 작업 건수·글 제목·진행 상태·일정**만 적습니다.

## 파일

```
index.html      화면 (모바일 우선, 최대 480px 카드형)
status.json     현황 데이터
chat.json       톡방 메시지
manifest.json   홈 화면 추가용 설정
sw.js           오프라인 캐시 (status.json · chat.json 은 항상 새로 받음)
assets/         몽몽 배너 이미지, 앱 아이콘
```
