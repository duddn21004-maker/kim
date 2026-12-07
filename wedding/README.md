# 모바일 청첩장

`index.html` 하나로 동작하는 모바일 청첩장입니다. 파일 아래쪽 `<script>` 안의 **`CONFIG`** 부분만 수정하면 됩니다.

- 이름·날짜·예식장·인사말·교통편·계좌번호 → `CONFIG`에서 수정
- 사진 → `images/` 폴더에 넣고 `cover`, `story`, `gallery`, `thanksPhoto`에 경로 입력 (예: `images/1.jpg`)
- 배경음악 → mp3 파일을 넣고 `bgm`에 경로 입력 (비워두면 버튼이 숨겨집니다)
- 지도 위치 → `venue.lat`, `venue.lng` 좌표 입력
- 카카오톡 미리보기 → `<head>`의 `og:title`, `og:description`, `og:image` 수정

## 알아둘 점
- 방명록과 참석 의사 응답은 기본적으로 **보낸 사람 브라우저에만** 저장됩니다. 여러 하객의 응답을 모으려면 Google 스프레드시트 Apps Script 웹앱 URL을 `formEndpoint`에 넣어주세요.
- "공유하기"는 휴대폰 기본 공유창을 엽니다. 카카오톡 전용 공유 버튼은 카카오 개발자 앱 키가 필요합니다.
