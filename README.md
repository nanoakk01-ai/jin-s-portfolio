# 이하진 Lee Hajin — Portfolio

비디오 디자이너 이하진의 포트폴리오 사이트입니다. 빌드 과정이 없는 정적 사이트(static site)로, Vercel에 그대로 배포됩니다.

## 구성 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 진입점. 포트폴리오 전체 마크업 |
| `support.js` | 페이지 렌더 런타임. React는 `/vendor`에서 로드 |
| `image-slot.js` | 이미지 슬롯 커스텀 엘리먼트 |
| `.image-slots.state.json` | Design 섹션 이미지(webp, base64 내장) 데이터 |
| `vendor/` | 자체 호스팅한 React / ReactDOM UMD 번들 |
| `assets/hajin-cutout.png` | 히어로 일러스트 |
| `vercel.json` | 정적 배포 설정 (빌드 없음, 루트 서빙) |

## 배포 (Vercel)

- **빌드 명령 없음**, 출력 디렉터리는 저장소 루트(`.`)
- `main` 브랜치에 머지되면 **프로덕션 배포**, PR을 열면 **프리뷰 배포**가 자동 생성됩니다 (Vercel Git 연동)

### 외부 런타임 의존성 (뷰어 브라우저 기준)

React / ReactDOM은 저장소에 함께 배포되어(`/vendor`) 외부 CDN 없이 렌더됩니다.
아래 항목은 실패해도 페이지는 정상 렌더되며, 해당 리소스만 대체/생략됩니다.

- fonts.googleapis.com — 웹폰트 (실패 시 시스템 폰트로 대체)
- img.youtube.com / youtube.com / player.vimeo.com — 영상 썸네일·임베드

## 로컬 미리보기

```bash
python3 -m http.server 8000
# http://127.0.0.1:8000
```
