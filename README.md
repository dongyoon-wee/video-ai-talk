# 비디오 이해와 편집을 위한 AI 기술 — 발표 슬라이드

[Reveal.js](https://revealjs.com/) 기반 정적 슬라이드 deck (37장). GitHub Pages로 배포된다.

## 보기

- 배포본: `https://dongyoon-wee.github.io/video-ai-talk/`
- 슬라이드 넘김: `←` / `→`, 발표자 노트: `S`, 개요: `Esc`
- 1920×1080 (16:9), transition fade

## 로컬 실행

```bash
npx http-server -p 8080 -c-1 .
# → http://localhost:8080
```

reveal.js는 jsDelivr CDN에서 로드하므로 별도 설치(`npm install`)가 필요 없다.

## 구성

- `index.html` — 37개 `<section>` 인라인. 박스-화살표 다이어그램은 전부 인라인 SVG.
- `styles/theme.css` — 디자인 시스템
- `styles/overrides.css` — reveal 기본 테마 override
- `styles/theme-draft.css` — 이 deck 전용 확장 (SVG 헬퍼, framing-stack, embed-strip, bar chart 등)
- `assets/images/` — 슬라이드 이미지/로고/논문 figure

## 영상

데모 영상은 용량 제약으로 레포에 포함하지 않는다. 해당 슬라이드는 placeholder 카드로 표시되며,
발표 시 외부 호스팅(YouTube/Drive) 또는 로컬 파일로 재생한다.

## 배포

`main`에 푸시하면 `.github/workflows/pages.yml`이 정적 파일을 그대로 GitHub Pages에 배포한다.
최초 1회 레포 **Settings → Pages → Source: GitHub Actions** 설정 필요.
