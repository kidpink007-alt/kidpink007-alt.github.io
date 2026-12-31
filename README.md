# 정보부장관 워니 홈페이지

주소: https://kidpink007-alt.github.io

## 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 메인 (정보부장관 워니 채널) |
| `love/index.html` | 세진이와 테진이 페이지 |
| `news/index.html` | 워니 소식 목록 (자동) |
| `_posts/` | 소식 글이 들어가는 폴더 |
| `_data/channels.yml` | 홈페이지에 보이는 최신 쇼츠·티스토리 글·에피소드 목록 |
| `_layouts/` | 모든 페이지 공통 머리글·바닥글 |
| `assets/` | 이미지와 디자인(CSS) |

## 소식 글 올리는 방법

1. `_posts` 폴더로 들어가서 **Add file → Create new file**을 누릅니다.
2. 파일 이름을 `2027-01-05-new-episode.md`처럼 **날짜-영문제목.md** 형식으로 씁니다.
3. 내용 맨 위에 아래처럼 쓰고, 그 아래에 본문을 씁니다.

```
---
title: 글 제목
description: 검색 결과에 보일 한두 문장 요약
---

여기에 본문을 씁니다.
```

4. **Commit changes**를 누르면 1~2분 뒤 홈페이지 '워니 소식'에 자동으로 올라갑니다. 사이트맵도 자동으로 갱신됩니다.

## 최신 영상·글 목록 바꾸는 방법

`_data/channels.yml`을 연필 아이콘으로 열어, 새 영상이나 글을 목록 맨 위에 추가하고 맨 아래 항목을 지운 뒤 Commit하면 됩니다. 썸네일 이미지는 `assets/img/`에 올리고 `img:` 칸에 파일 이름을 적어 주세요.

## 주의

`_layouts/default.html` 안의 `google-site-verification`, `naver-site-verification` 두 줄과 `BingSiteAuth.xml` 파일은 검색엔진 인증용이니 지우지 마세요.
