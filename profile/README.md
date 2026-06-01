# 다중 센서를 활용한 고령자 케어 모니터링 시스템
> A DESIGN OF ELDERLY CARE MONITORING SYSTEM USING MULTI-MODAL SENSORS

<br>

독거노인 댁내 설치된 8종의 비접촉식 센서 데이터를 자동 수집·분석하여
수면·외출·활동량 생활패턴을 파악하고 건강 위험군을 분류하는 스마트 케어 모니터링 시스템입니다.
보호자는 앱을 통해 분석 리포트를 확인할 수 있습니다.

<br>

## 📌 프로젝트 배경

초고령화 사회에서 독거노인 수는 지속적으로 증가하고 있으며, 고독사는 심각한 사회 문제로 대두되고 있습니다.
기존 시스템은 웨어러블 기기 등 접촉식 센서에 의존하거나, 단순 응급 알림 전송에 그치는 경우가 많았습니다.

본 프로젝트는 **비접촉식 센서만으로** 저비용 고정확도 생활패턴 분석을 실현하고,
보호자가 **지속적으로 대상자 상태를 앱으로 모니터링**할 수 있는 환경을 구축합니다.

<br>

## 🛠 기술 스택
 
| 분류 | 기술 |
|------|------|
| 알고리즘 | Python, Pandas, NumPy, Scikit-learn (Isolation Forest) |
| 시뮬레이터 | Unity (C#) |
| 모바일 앱 | Flutter (Dart) |
| 백엔드 | Spring Boot, JWT |
| DB | InfluxDB, MySQL |
| 인프라 | Docker |
 
<br>

## 🔍 주요 기능

<img width="3900" height="1436" alt="Overall System Structure" src="https://github.com/user-attachments/assets/edaa8a2d-6c83-45f0-92b7-3a854f00ddee" />

> Overall System Structure

<br>

### 1. 생활패턴 분석 알고리즘
 
PIR·레이더·심박·호흡·조도·문열림 감지 등 8종 비접촉식 센서 데이터를 분석합니다.
 
| 분석 항목 | 주요 사용 센서 | 출력 |
|-----------|---------------|------|
| 수면 패턴 | PIR, 레이더, 심박, 호흡, 조도 | 취침·기상 시각, 총 수면 시간 |
| 외출 패턴 | PIR, 레이더, 심박, 호흡, 문열림 | 외출 시작·종료 시각, 횟수·시간 |
| 활동량 | PIR, 레이더 | 일별 실내 활동량 수치 |
 
- 수면·외출·활동량 변화를 Z-score로 정규화 후 **Isolation Forest** 모델로 건강 위험군을 분류합니다.
- 센서 데이터 30분~1시간 단위 수집하여 주기적으로 서버로 전송합니다.

<br>

### 2. Unity 가상 환경 시뮬레이터

<img width="567" height="319" alt="image" src="https://github.com/user-attachments/assets/c2f8908f-55a4-412a-a503-f6f937c2ac25" />

> Virtual Environment Simulator Screen
 
알고리즘 정확도 검증을 위한 가상 환경입니다.
 
- 가상 주거 공간(침실·거실)과 NPC 캐릭터로 실제 생활 시뮬레이션
- CSV로 정의된 수면·외출 일정에 따라 캐릭터 자동 행동 및 센서 데이터 생성
- 생성된 데이터를 알고리즘에 재입력 → 1차(원시 데이터) 분석 결과와 비교해 정확도 검증

```
원시 데이터 → 알고리즘 → 1차 분석 결과 → 행동 패턴 추출
                                                  ↓
                                         Unity 시뮬레이터 → 가상 센서 데이터
                                                                  ↓
                                                               알고리즘 → 2차 분석 결과 → 1차와 비교
```
 
<br>

### 3. 고령자 케어 모니터링 앱

<img width="800" alt="image" src="https://github.com/user-attachments/assets/114b8c31-7ae8-4afa-ac43-42ebece5aa22" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/54f6bc9f-d813-43e0-87b8-d8c89c633761" />

> Main UI/UX Screen
 
사용자 유형에 따라 접근 권한과 서비스가 구분됩니다.
 
| 사용자 유형 | 접근 범위 |
|------------|----------|
| 본인 (General) | 자신의 생활패턴 리포트 조회 |
| 개인 보호자 (Guardian) | 등록한 대상자 최대 3명 모니터링 |
| 기관 보호자 (Manager) | 소속 기관 전체 대상자 + 돌봄 이력 관리 |
 
- 주간 비교 대시보드: 수면·외출·활동량·온습도 막대그래프 + 직전 주 평균 비교
- 일별 상세 리포트 (취침·기상 시각, 외출 횟수·시간)
- 건강 위험군 아이콘 표시
- 돌봄 이력 조회 및 추가 (방문일자·목적·내용·상담자명)

<br>

## 📊 성능 평가 결과
 
| 평가 항목 | 지표 | 결과 |
|-----------|------|------|
| 외출 분석 알고리즘 | F1-score (5인, 1주) | 87.7% |
| 수면 분석 알고리즘 | 가상 데이터 일치율 (±2h 허용) | 64.3% |
| 위험군 분류 알고리즘 | Recall (20인, 5회 반복) | 88% |
 
위험군 분류는 실제 위험군을 놓치지 않는 것이 핵심이므로 Recall을 주요 지표로 사용했습니다.
 
<br>

## 👥 팀원
 
| 이름 | GitHub |
|------|--------|
| 조서희 | [@JoeSeoHee](https://github.com/JoeSeoHee) |
| 김수민 | [@uiwnsum](https://github.com/uiwnsum) |
| 남상원 | [@eachcircle](https://github.com/eachcircle) |
| 서지민 | [@seojm07](https://github.com/seojm07) |
