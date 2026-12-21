# SUNDAY SOUL · 선데이 소울

토요일 아침, 연예계 핫이슈와 사건반장급 황당 실화를 엮는 **주말 별책부록**입니다.
2026-12-21 `marcopark703/global-dispatch`에서 별도 저장소로 분리했습니다.

- 라이브: https://marcopark703.github.io/sunday-soul/
- 지면: `index.html` (한 장짜리 정적 페이지, 빌드 없음)
- 각 호: `issues/YYYY-MM-DD-soul.json`
- 목차: `issues/index.json` (최신 호가 맨 위)
- 그림: `assets/`

## 새 호를 넣는 법

1. `issues/YYYY-MM-DD-soul.json` 파일을 만듭니다.
   (`edition: "sunday-soul"`, `issueNo`, `issueLabel` — 창간호는 `창간호`, 그다음은 `제2호`·`제3호`…, `label: "SUNDAY SOUL 제2호"` 형식)
2. 그림을 `assets/`에 넣습니다.
3. `issues/index.json`의 `issues` 배열 **맨 앞**에 그 호의 요약 한 줄을 추가합니다.
4. 커밋·푸시하면 1면이 자동으로 새 호로 바뀝니다.
5. `<head>`의 `og:image`·`twitter:image`는 창간호 표지(`assets/2026-12-19-soul-cover.jpg`)를 가리키고 있습니다. 다른 표지로 바꾸려면 그 주소도 함께 고칩니다.

## 호 이동

- 상단 드롭다운과 하단 아카이브에는 날짜 없이 호수만 표시합니다(`SUNDAY SOUL 창간호` 등).
- 주소 끝에 `#2026-12-19-soul` 처럼 붙이면 그 호로 바로 열립니다. 해시가 없으면 최신호가 열립니다.

## GitHub Pages

`main` 브랜치 루트(`/`)를 그대로 올립니다. 저장소 Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)`.
