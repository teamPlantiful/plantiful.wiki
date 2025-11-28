![image](https://private-user-images.githubusercontent.com/132527976/519920269-9ca613be-037c-4805-bae8-c2ec2fd1fc7d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjQzMTE4NTcsIm5iZiI6MTc2NDMxMTU1NywicGF0aCI6Ii8xMzI1Mjc5NzYvNTE5OTIwMjY5LTljYTYxM2JlLTAzN2MtNDgwNS1iYWU4LWMyZWMyZmQxZmM3ZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMTI4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTEyOFQwNjMyMzdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iNDU1NGNlZTJiMTMwNjdiOWY1NzBhYmJmNDU1MmM5NDk5NDBjOThmMjk0NzBkMDQzMGIyM2MzMGNjOTg5NDQ4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.hW1lh-qDTGy5xUIe8MAY-9IyMMV-iEAQ-hrhy5qbsic)

## 🌿 프로젝트 소개

> 반려식물을 직접 키우고자 하지만 **관리 방법을 잘 모르는 사람들**을 위해, **식물의 상태를 3D 그래픽으로 시각화하고 관리 주기를 돕는 웹 서비스**입니다.

- 본인의 반려식물을 기록하고 환경에 맞게 관리할 수 있음
- 물주기·영양제·분갈이 주기 등 케어 루틴을 체계적으로 관리
- Three.js를 활용한 **직관적 3D 시각화** 제공
- Supabase를 통한 인증 및 데이터 관리

<br/>

## ⚙️ 주요 기능

### 🏠 메인 페이지

- 레이아웃 / 헤더 구성
- 식물 3D 렌더링
- 검색 / 정렬 필터 (디바운스 적용)
- 무한 스크롤
- 식물 카드 리스트 (1xN & 2xN 배치)
- 물주기 버튼 컴포넌트
- 등록 FAB 버튼
- React Query 쿼리키 관리

### 🔐 로그인 & 회원가입

- Supabase Auth 이메일 회원가입/로그인
- OAuth (Google) 연동
- 로그인/회원가입 폼 UI 구성

### 👤 마이페이지

- 닉네임 및 비밀번호 변경 기능

### 🌼 식물 등록 모달

- 식물 검색 및 선택
- 종류별 API 연동
- 사용자 입력으로 직접 추가 가능
- 사진 업로드 기능
- 커스텀 스크롤 디자인

### 🍃 식물 상세 모달

- 상세 정보 UI 구성
- 식물 정보 수정
- 삭제 기능

### 🧩 공통 컴포넌트

- Card, Selectbox, Input, Modal, SearchBar, Button, FAB 등
- 팀 공통 디자인 시스템 토큰을 기반으로 스타일 통일
- 재사용 가능한 레이아웃/섹션 컴포넌트 구성

### 💫 기타 페이지

- 반응형 레이아웃

<br/>

## 🛠️ 기술 스택

| 구분         | 사용 기술                                                                  |
| ------------ | -------------------------------------------------------------------------- |
| **Frontend** | Next.js 16, TypeScript, Tailwind CSS, React Query, Supabase 쿼리, three.js |
| **Backend**  | Supabase Auth / DB                                                         |

<br/>

## 👥 팀 구성

| 이름   | 역할                                                       |
| ------ | ---------------------------------------------------------- |
| 최원형 | 검색·정렬 / 식물 상세 모달                                 |
| 박나현 | 디자인 시스템/ 공통 컴포넌트/ 식물 등록 모달/ 식물 3D 박스 |
| 서민욱 | 레이아웃·헤더, Auth                                        |
| 진현지 | 식물 검색 모달/ 외부 API 연동/ 무한스크롤                  |

---
