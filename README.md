# seayurre.github.io

개인 소개 페이지 + 블로그 + CV. GitHub Pages(Jekyll)로 배포됩니다.

| 주소 | 내용 | 파일 |
| --- | --- | --- |
| `/` | 소개 페이지 (Main) | `index.html` |
| `/blog/` | 블로그 (Yat 테마) | `blog/`, `_posts/` |
| `/cv/` | CV PDF 뷰어 | `cv/index.html` |

## 자주 고치는 곳

- **소개 페이지 내용**: `_data/profile.yml` 하나만 고치면 됩니다 (학력, 연구, 활동, 수상, 링크 등).
- **프로필 사진**: 사진을 `assets/images/`에 넣고 `_data/profile.yml`의 `photo:`에 경로를 적으면 이니셜 대신 사진이 나옵니다.
- **상단 배너 사진**: `_data/profile.yml`의 `hero.image` (비우면 배너가 사라집니다).
- **CV 교체**: 새 PDF를 `assets/cv/seayul-choi-cv.pdf`로 덮어쓰고 `_data/profile.yml`의 `cv.updated` 날짜를 고칩니다.
- **상단 메뉴 (Main / Blog / CV)**: `_data/navigation.yml`. 소개·CV 페이지와 블로그 헤더가 같이 씁니다.
- **블로그 글**: 예전처럼 `_posts/`에 추가하면 `/blog/<카테고리>/<연>/<월>/<일>/<제목>.html`로 올라갑니다.
- **디자인**: 소개·CV 페이지는 `assets/css/profile.css` + `_layouts/profile.html`, 블로그는 Yat 테마(`_sass/`, `assets/css/main.scss`).

예전 블로그 주소(`/<카테고리>/...`, `/tags.html` 등)로 들어오면 `404.html`이 새 `/blog/...` 주소로 넘겨 줍니다.

## 로컬에서 보기

```bash
bundle install
bundle exec jekyll serve
```

한글 파일명 때문에 로케일 오류가 나면 `LANG=C.UTF-8`을 붙여서 실행하세요.
