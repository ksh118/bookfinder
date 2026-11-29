# 산내중 북파인더 · 책 위치 (휴대폰용)

도서관 키오스크(산내중 북파인더 앱)에서 책을 찾은 뒤 **휴대폰으로** 버튼의 QR 을 찍으면 열리는 페이지예요.
여기서는 검색이나 카메라 인식은 안 되고, QR 에 담긴 책 위치만 보여 줘요.

- 주소: https://ksh118.github.io/bookfinder/
- QR 주소 모양: `https://ksh118.github.io/bookfinder/?q=813.6 김01ㅅ&t=책 제목` (+ 키오스크 위치 `s=` 또는 `sx=`,`sz=`)
- 이 저장소의 파일은 [ksh118/bookfind](https://github.com/ksh118/bookfind) 의 `web/` 에서 `python3 build.py` 로 만든
  `web/dist-phone/` 을 그대로 복사한 거예요. 고칠 때는 그쪽에서 고치고 다시 복사하세요.

## 켜는 법 (처음 한 번)
GitHub 에서 이 저장소 → **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main**, 폴더 **/(root)** → Save.
1~2분 뒤 위 주소로 열려요.
