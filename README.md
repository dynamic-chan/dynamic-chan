<img src="assets/header.png" alt="dynamic-chan — 직접 쓰려고 만들고, 실제로 운영합니다" width="100%" />

생활에서 불편했던 걸 직접 만들어 쓰고, 실제로 운영까지 해 보는 사이드 프로젝트를 하고 있어요.
기획부터 화면·서버·배포까지 혼자 맡습니다.

<br/>

## 같이가 — 함께 쓰는 공유 가계부 &nbsp;![운영 중](https://img.shields.io/badge/운영_중-a1ffcb?style=flat-square)

<a href="https://dynamic-share.duckdns.org"><img src="assets/gatiga-preview.png" alt="같이가 미리보기" width="100%" /></a>

부부·커플·가족·친구가 같이 쓰는 돈을 기록하고, 월말에 **누가 누구에게 얼마를 보내면 되는지**까지 계산해 주는 가계부예요.

- **개인 가계부 + 여러 공유 가계부**를 한 계정에서. 서로 다른 가계부의 금액은 섞지 않아요
- **결제자와 부담액**을 따로 기록 — 1/N · 비율 · 금액 지정, 원 단위로 나누기
- **정산** — 송금 횟수를 최소로 줄이고, 정산된 거래는 잠그고 이력을 남겨요
- **나만 보기** — 공유 가계부 안에서도 나만 보는 거래. 화면이 아니라 서버에서 막아요
- **카드 명세서 가져오기** — 엑셀·CSV를 올리면 중복·취소를 걸러 한 번에 등록
- 카카오·구글 간편 로그인, 홈 화면에 설치하는 웹앱(PWA), 다크 모드

| 달력 | 정산 | 명세서 가져오기 |
|:---:|:---:|:---:|
| <img src="assets/gatiga-mobile-calendar.png" width="220" alt="달력" /> | <img src="assets/gatiga-mobile-settlement.png" width="220" alt="정산" /> | <img src="assets/gatiga-mobile-import.png" width="220" alt="명세서 가져오기" /> |

![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Java 21](https://img.shields.io/badge/Java_21-E76F00?style=flat-square&logo=openjdk&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)

**[서비스 바로가기 →](https://dynamic-share.duckdns.org)** &nbsp;·&nbsp; **[코드 보기 →](https://github.com/dynamic-chan/share-budget)** &nbsp;<sub>화면 속 인물·금액은 가상 데이터예요</sub>

<br/>

## KBFit — 사진을 정확한 KB로 &nbsp;![개발 중](https://img.shields.io/badge/개발_중-dcebff?style=flat-square)

<img src="assets/kbfit-card.png" alt="KBFit 개념 이미지" width="100%" />

증명사진 "100KB 이하", 서명 "20KB" 처럼 **용량 제한이 있는 곳에 사진을 올릴 때** 쓰는 Android 앱이에요.

- **목표 KB 정확히 맞추기** — 화질을 먼저 이진 탐색으로 낮추고, 그래도 크면 해상도를 줄여요
- **100% 기기 안에서 처리** — 사진을 서버로 보내지 않고 오프라인에서도 동작
- 원본보다 커지면 경고, 압축 전 예상 용량·미리보기
- 핵심 기능은 무료, 결과 저장 전에 강제 광고를 띄우지 않는 것이 원칙

![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Android](https://img.shields.io/badge/Android_먼저-3DDC84?style=flat-square&logo=android&logoColor=white)

<sub>Play 스토어 출시 준비 중 · 위 이미지는 개념 예시 · <a href="https://github.com/dynamic-chan/kbfit">코드 보기 →</a></sub>

<br/>

## 주로 쓰는 것

| | |
|---|---|
| **Backend** | ![Java](https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) |
| **Mobile** | ![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-149ECA?style=flat-square&logo=react&logoColor=white) |
| **Infra** | ![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white) ![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

<sub>같이가·KBFit 저장소는 코드를 공개하고 있어요. 나머지 프로젝트는 비공개로 운영 중이에요.</sub>
