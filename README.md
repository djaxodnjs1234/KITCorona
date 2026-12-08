# [KIT Corona](https://djaxodnjs1234.github.io/KITCorona/)

[![KIT Corona](img/sample.png)](https://djaxodnjs1234.github.io/KITCorona/)

## About

최근 KIT 내에 확진자가 다수 발생하고 있다. 불안에 떠는 많은 사람들에게 교내 코로나 경향을 한눈에 알려주고자 한다.

- 접속 링크: **https://djaxodnjs1234.github.io/KITCorona/**
- 데이터 기간: 2022.03.01 ~ 2022.03.18

## 주요 기능

- **최근 교내 확진자 수**: 가장 최근에 발표된 교내 확진자 수
- **7일간 교내 확진자 수**: 최근 7일간 교내 확진자 합계
- **교내 확진자 그래프**: 확진자가 발표된 최근 7일의 추이 (Chart.js)
- **확진자 일일 업데이트**: 날짜별 교내 확진자 표
- **반응형 화면**: PC에서는 그래프와 표를 나란히, 모바일에서는 한 줄로 쌓아서 표시

## 기술 스택

- HTML / CSS / JavaScript (빌드 과정 없는 정적 페이지)
- [SB Admin 2](https://startbootstrap.com/theme/sb-admin-2) (Bootstrap 4) 템플릿 + 커스텀 스타일(`css/kitcorona.css`)
- [Chart.js](https://www.chartjs.org/) 2.9
- GitHub Pages 배포 (`main` 브랜치 루트)

## 데이터 업데이트

확진자 데이터는 `json_data.js`에 있습니다. 새 날짜는 배열 **맨 앞**에 추가합니다.

```js
json_data = [
    {
        "date": "03.19",       // MM.D 형식 (일은 0을 붙이지 않음, 예: "03.9")
        "school_corona": 30    // 발표가 없는 날은 "-"
    },
    // ...
]
```

`main` 브랜치에 push하면 GitHub Pages에 자동으로 반영됩니다.

## 로컬 실행

빌드 없이 `index.html`을 브라우저로 열거나, 저장소 루트에서 정적 서버를 실행합니다.

```bash
npx serve .
```

## 제보하기

이메일  djaxodnjs1234@naver.com

## 출처

금오톡톡 데이터
