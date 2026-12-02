# 삼남매아빠의 이야기창고 — 링크 허브

**라이브 페이지: <https://discover2321-design.github.io/samnammae-hub/>**

유튜브·네이버 블로그·네이버 클립·2026 연말정산 맛보기판·카드 계산기로 이어지는 공식 링크 페이지입니다.
GitHub Pages로 서비스되는 정적 HTML 한 장이라 별도 빌드·서버가 필요 없습니다.

## 담긴 링크

| 버튼 | 주소 | 용도 |
| --- | --- | --- |
| 유튜브 채널 | `https://www.youtube.com/@samnammae-dad` | 역사 쇼츠 본 채널 |
| 네이버 블로그 | `https://blog.naver.com/discover07` | 글·살림·돈 이야기 |
| 네이버 클립 | `https://clip.naver.com/@samnammae_dad` | 1분 이야기창고 |
| 2026 연말정산 무료 맛보기판 | `./ebook.pdf` | 11쪽 PDF (12월 15일 한정) |
| 연말정산 카드 계산기 | `./tax-calc.html` | 카드 25% 문턱·절세 계산 |
| 추천 채널 | `https://www.youtube.com/@aljja_lab` | 기묘한 실화 |

## 수정하는 방법

1. `index.html`에서 바꾸려는 `<a class="button" href="...">`의 `href`만 고칩니다.
2. 버튼을 추가하려면 기존 버튼 블록을 통째로 복사해 `href`·아이콘 `<svg>`·`.button__label` 문구를 바꿉니다.
3. 커밋 후 `main` 브랜치에 푸시하면 1분 안에 Pages에 반영됩니다.

```bash
git clone https://github.com/discover2321-design/samnammae-hub.git
cd samnammae-hub
# index.html 수정
git commit -am "링크 수정" && git push
```

## 구성

```
index.html          링크 허브 본문 (OG·Twitter 카드, 다크모드 자동)
ebook.pdf           2026 연말정산 무료 맛보기판 (11쪽, 12/15 한정)
tax-calc.html       카드 25% 문턱·체크카드 절세 계산기 (단일 HTML)
css/reset.css       LittleLink 기본 리셋
css/style.css       브랜드 색·타이포·버튼 스타일 (라이트/다크)
images/avatar.png   프로필 마크 (史)
images/avatar-180.png 2x / apple-touch-icon
images/og.png       1200×630 공유 카드
```

## 운영 원칙

- 실명·연락처·주소·소속 같은 개인정보는 넣지 않고 브랜드명만 사용합니다.
- 외부 결제·광고 스크립트를 쓰지 않습니다(속도·개인정보).
- 외부 폰트·스크립트·트래커를 쓰지 않습니다(속도·개인정보).

## 라이선스

MIT. [LittleLink](https://github.com/sethcottle/littlelink)(MIT, © Seth Cottle)을 기반으로 했습니다.
