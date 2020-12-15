### 어제 한 일
- 팔로우에 관한 드러난 모든 버그 수정 완료
- 모달 상태관리 버그 수정
- DM 아이콘 제거
- 스토리 부분 팔로우한 유저 표시 -> 클릭시 프로필로 이동
- 소켓: 클라이언트, 서버에서 모듈로 분리

### 오늘 한 일
- 소켓 알림 : 읽지 않은게 있다면 표시만
  - 소켓 connect 시에 db에서 확인하면 어떨까요?
  - on('connect', db.findOne({status: 1}) -> 빨간표시)
- API : DB에서 상태 읽기 및 변경 ( UI 클릭시 )
- FE
  - UI
    - 종 모양 (HISTORY에 1이 있다면, 빨간표시)
    - 드롭박스 (HISTORY 목록)
  - FETCH API (HISTORY 저장)
  - SOCKET ON (ADD NEW HISTORY)

### TMI