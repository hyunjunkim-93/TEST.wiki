Welcome to the TEST wiki!

# Table of Contents

- LMS(#lms)

# LMS

---

## 진행 상황

- 레이아웃
    - [x]  헤더
    - [x]  사이드바
- 학습 확인
    - UI
        - [x]  학생 정보 목록
        - [x]  날짜 입력기
        - [ ]  팝업 (in progress: kds 모달 수정 필요)
            - [x]  상단 학생 정보
            - [x]  그래프 탭
            - [ ]  그래프
                - [x]  임시 UI 구현
            - [x]  오늘의 학습 결과
    - Data flow
        - [x]  날짜 선택
        - [ ]  선택 날짜에 따른 학생 정보 목록 API 요청
            - [x]  선택 날짜와 무관한 mock data 요청
        - [x]  학습 확인 필터
        - [ ]  모든 학습결과 보기 이동
        - [ ]  정답 수/전체문제 수 클릭시 이동
        - [ ]  그래프 탭 데이터에 따른 그래프 형태 변경
- 내 학생
    - UI
        - [ ]  학생 정보 목록
            - [x]  임시 UI 구현
        - [ ]  최근 학습 내역
            - [x]  임시 UI 구현
        - [ ]  학습 내역 모두보기
            - [x]  임시 UI 구현
            - [x]  상단 학생 프로필
            - [ ]  그래프
        - [ ]  문제 팝업
        - [ ]  보상 내역
    - Data flow
        - [x]  검색 필터
        - [x]  테이블 소팅
        - [x]  학생 정보 목록 → 최근 학습 내역 → 모두보기
        - [x]  그래프 접고 펼치기
        - [ ]  추이 그래프 & 탭 선택에 따른 그래프 변화
        - [ ]  중복 과거 학습 가리기 기능
- 정답 및 해설
    - UI
        - [ ]  정답 해설 정보 목록
        - [ ]  다운로드 버튼
    - Data flow
        - [ ]  데이터 API 호출
        - [ ]  체크박스 선택과 다운로드
        - [ ]  보기 링크로 새창 이동

## API Call

### 학습 확인 - 학생 정보 목록

- [x]  작업 여부
- request param: 날짜, optional (선생님 ID: 초기에 가지고 있으면 필요 X)
- response: object[]

### 학습 확인 - 학생 정보 팝업 (key param: 학생 ID)

- [ ]  작업 여부
- request param: 학생 ID
- response: object
- detail: 단순 학생 정보 외에 전체 학생 평균 점수(total / top 30% / top 15%) 필요

### 내 학생 - 학생 정보 목록

- [ ]  작업 여부
- request param: optional (선생님 ID: 초기에 가지고 있으면 필요 X)
- response: object[]

### 내 학생 - 학생 최근 학습 내역

- [ ]  작업 여부
- request param: 학생 ID
- response: object[]

### 내 학생 - 전체 학습 내역

- [ ]  작업 여부
- request param: 학생 ID
- response: object[]

### 내 학생 - 보상 내역

- [ ]  작업 여부
- request param: 학생 ID
- response: object[]

### 내 학생, 학생 정보 팝업 - 문제 팝업

- [ ]  작업 여부
- request param: 문제 ID
- response: object

### 정답 및 해설

- [ ]  작업 여부
- request param: optional (선생님 ID: 초기에 가지고 있으면 필요 X)
- response: object[]

### 패키지 내 API 구분

- students-info
    - study-check-by-date
    - my-students
- student-detail
    - study-check
    - recent-study-history
    - study-history
- problems
    - study-result
- answer-description
    - index

## 학습 확인

### StudentsInfo Table

- [API]() (students-info/study-check-by-date)
    - Response interface

        ```tsx
        interface ResponseObj {
        	name: string
        	grade: number
        	level: number
        	chapter: number
        	unit: number
        	voca: boolean
        	grammer: boolean
        	reading: boolean
        	studyCheck: 'completed' | 'checked' | 'inProgress'
        }

        // const response: responseObj[] = result;
        ```

    - After parsing

        ```tsx
        interface StudentsInfo {
        	name: string
        	grade: `초등 ${grade}`
        	level: `Level ${level}`
        	todayUnit: `Chapter ${chapter} - Unit ${unit}`
        	voca: boolean
        	grammer: boolean
        	reading: boolean
        	studyCheck: '완료' | '학습 확인' | '진행중'
        }
        ```

### Date Picker

- 클라이언트 내 인터렉션
- API 호출을 위한 selected date 필요

### StudyCheck Popup

- API (student-detail/study-check)
    - Response interface

        ```tsx
        interface Response {
        	name: string
        	grade: number
        	level: number
        	totalAcquiredStar: number
        	totalAcquiredCoin: number
        	teacher: string
        	enrollmentDate: string
        	score: number
        	todayStudyResult: TodayStudyResult[]
        	studyDitribution: StudyDistribution
        }

        interface TodayStudyResult {
        	chapter: string
        	unit: string
        	problemType: string
        	score: number
        	answers: number
        	problems: number
        	acquiredStar: number
        	acquiredCoin: number
        	timeForStudy: number
        	completedDate: string
        }

        interface StudyDistribution {
        	total: NormalDistribution
        	top30: NormalDistribution
        	top15: NormalDistribution
        }

        interface NormalDistribution {
        	score: number
        	standardDeviation: number
        }
        ```

    - After parsing

## 내 학생 (학생 관리)

## 정답 및 해설

- [API]()
    - Response interface

        ```tsx
        interface Response {
        	level: number
        	chapter: string
        	unit: number
        	recentUpdate: string
        	lookUp: string
        }
        ```

    - After parsing

        ```tsx
        interface AnswerDescriptionList {
        	level: `Level ${level}`
        	chapter: string
        	unit: `Unit ${unit}`
        	recentUpdate: string
        	lookUp: string
        }
        ```