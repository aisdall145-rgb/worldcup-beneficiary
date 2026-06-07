# 월드컵 수혜주 이벤트 스터디

KIS API, 백엔드, 토큰, 계좌 정보 없이 동작하는 정적 페이지입니다.

## 로컬 확인

`index.html`을 브라우저로 열면 됩니다.

## 배포

아래 중 아무거나 가능합니다.

- GitHub Pages: 이 폴더를 별도 저장소로 올린 뒤 Pages source를 root로 지정
- Netlify: `worldcup-beneficiary` 폴더를 드래그 앤 드롭
- Vercel: 새 프로젝트로 import 후 framework preset을 Other로 선택
- Cloudflare Pages: build command 없음, output directory는 `.`

## 데이터

2018, 2022 월드컵 개막 직전 D-5, D-3, D-1 종가와 개막 기준 종가를 비교합니다.

수익률 공식:

```text
월드컵 기준 종가 / 해당 날짜 종가 - 1
```

데이터센터, 클라우드, 반도체 업종은 의도적으로 제외했습니다.
