# sungsam1429-ux.github.io

무료 생활 도구를 모아 두는 사이트입니다. GitHub Pages(무료 호스팅)로 `main` 브랜치 루트에서 바로 배포됩니다.

| 경로 | 내용 |
|---|---|
| `/` | 도구 모음(허브) |
| `/tax33/` | 3.3% 프리랜서 종합소득세 환급 계산기 |
| `/tax33/og.png` | 카카오톡·SNS 공유 썸네일(1200×630) |
| `/404.html` | 없는 주소 안내 |
| `/sitemap.xml`, `/robots.txt` | 검색엔진 등록용 |

## 배포 주소

- 사이트: https://sungsam1429-ux.github.io/
- 계산기: https://sungsam1429-ux.github.io/tax33/

## 새 도구를 추가할 때

1. `/workspace/projects/<도구>/index.html`에서 빌드한 단일 HTML을 이 저장소의 `<슬러그>/index.html`로 복사합니다.
2. 해당 페이지 `<head>`에 `canonical`, `og:url`, `og:image`(절대 URL)를 넣습니다.
3. 루트 `index.html`의 카드 목록에 항목을 추가하고 "준비 중" 표시를 뗍니다.
4. `sitemap.xml`에 새 URL을 추가합니다.
5. `main`에 커밋·푸시하면 1~2분 안에 반영됩니다.

## 운영 메모

- 모든 페이지는 외부 스크립트·폰트·이미지 요청이 0건인 **단일 파일**입니다(수달 이미지는 Base64 인라인). 광고(AdSense) 승인 후 스크립트만 추가하면 됩니다.
- 계산기 계산 기준·면책은 계산기 페이지 안의 '계산에 반영한 것/반영하지 않은 것'과 면책 모달에 있습니다.
- 이 저장소에는 소스(빌드 스크립트)가 들어 있지 않습니다. 원본은 워크스페이스 `projects/tax33-calc/`, 배포용 생성 스크립트는 `projects/site-src/`에 있습니다.
