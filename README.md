<div align="center"> <img width="359" height="125" alt="로고" src="https://github.com/user-attachments/assets/285f2b73-57e7-42a2-aa4a-a3870d7d3997" />



**파트마다 흩어진 큐시트를 하나로, 공연 스태프를 위한 통합 큐시트 앱**

![macOS](https://img.shields.io/badge/macOS-26.1+-000000?logo=apple&logoColor=white)
![iPadOS](https://img.shields.io/badge/iPadOS-26.1+-000000?logo=apple&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-SwiftUI-F05138?logo=swift&logoColor=white)
![Version](https://img.shields.io/badge/version-1.0.2-blue)

</div>

<br>

## 📌 소개

Cuedit은 파트마다 따로 큐시트를 관리하느라 수정 사항을 놓치는 아마추어 공연 스태프를 위해, 모든 파트의 큐를 하나의 통합 큐시트에 모아 실시간으로 함께 고치고 확인하게 해주는 앱입니다.

<!-- 대표 이미지 / 시연 GIF -->
<!-- ![Cuedit](./images/main.png) -->

<br>

## ✨ 주요 기능

### 1. 통합 큐시트
- 장면(씬) × 파트(조명 · 음향 · 무대 …) 표 위에 모든 큐 카드를 한눈에 보여 줍니다.
- 큐 추가 · 수정 · 삭제, 복사 · 붙여넣기, 드래그로 옮기기, 우클릭 메뉴와 단축키를 지원합니다.
- 파트 필터로 내 파트만 골라 볼 수 있습니다.
- 큐시트를 CSV(엑셀) · PDF로 내보낼 수 있습니다.

### 2. 실시간 공동 편집
- 팀원을 초대하면 한 사람이 고친 큐가 모든 팀원의 Mac과 iPad에 바로 반영됩니다.
- 편집 권한 / 읽기 권한을 나눠 줄 수 있습니다.

### 3. 수정 사항 확인
- **미확인 수정사항**: 내가 아직 확인하지 않은 큐를 최근에 고친 순서로 모아 보여 줍니다.
- **History**: 큐 하나가 언제, 누구에 의해, 어떻게 바뀌어 왔는지 기록을 보여 줍니다.
- **체크 · 댓글**: 큐마다 확인 체크와 댓글을 남기고, 새 댓글은 빨간 점으로 알려 줍니다.
- **공지 · 시스템 알림**: 새 공지나 내 파트 큐 수정이 오면 Mac 알림으로 알려 줍니다.

### 4. 큐 실행 순서 설정
- 장면 안에서 큐가 실행되는 순서를 정합니다. 트리거가 같은 큐는 한 칸으로 묶여 함께 움직입니다.

### 5. 리허설 모드
- 대본(txt · rtf · docx · pdf)을 불러오면 큐의 트리거와 맞는 대본 줄을 찾아 함께 보여 줍니다.
- 무대 미니맵에 배역(●)과 소품(▲)의 위치를 표시합니다.
- 진행하는 사람이 큐를 넘기면 따라가는 팀원들의 화면도 같은 장면과 큐로 넘어갑니다.

### 6. iPad 보기 전용
- 리허설 · 공연 현장에서 iPad로 큐시트를 보며 확인할 수 있습니다.

<br>

## 🛠 사용 기술

| 사용 기술 | 활용 사례 |
|---|---|
| SwiftData + CloudKit CKSyncEngine + CKShare | **여러 스태프가 하나의 큐시트를 함께 편집**<br>프로젝트를 만든 사람이 팀원을 초대하면, 한 사람이 큐를 추가 · 수정 · 삭제할 때 바뀐 내용이 다른 팀원들의 Mac과 iPad 큐시트에 실시간으로 반영됩니다. |
| CloudKit CKSyncEngine + Observation | **리허설 진행 위치 공유**<br>진행하는 사람이 다음 큐로 넘기면 지금 장면과 큐 위치를 iCloud에 올리고, 따라가는 팀원들의 화면도 같은 장면과 큐로 함께 넘어갑니다. |
| FoundationModels + PDFKit | **대본 지문에서 소품 후보 추출**<br>PDF · 워드 대본을 불러오면 지문을 읽어 "칼로 찌른다", "의자에 앉는다"처럼 소품이 등장하는 부분을 Apple Intelligence가 찾아 소품 후보로 보여 줍니다. |

<br>

## 💻 개발 환경

| 항목 | 내용 |
|---|---|
| 플랫폼 | macOS 26.1+ (편집) · iPadOS 26.1+ (보기 전용) |
| 언어 · UI | Swift · SwiftUI |
| 데이터 | SwiftData |
| 동기화 | CloudKit (CKSyncEngine · CKShare) |
| 협업 | GitHub · Figma · Notion |

<br>

## 📁 폴더 구조

```
CueFlow
├── CueFlowApp.swift
├── AppMenuCommands.swift      # 메뉴 막대 · 단축키
├── Model                      # SwiftData 모델 (Production · Part · ShowScene · Cue · Trigger …)
├── Sync                       # iCloud 동기화 · 공유 · 리허설 동기화 · 시스템 알림
├── DesignSystem               # 색 · 글꼴 · 버튼 스타일 · 팝오버
└── View
    ├── Home                   # 프로젝트 목록
    ├── PerformInfoEdit        # 새 프로젝트 만들기
    ├── MainCueSheet           # 통합 큐시트 · 사이드바
    ├── Rehearsal              # 리허설 모드 · 대본 · 무대 미니맵
    ├── Notice                 # 공지
    ├── Invite                 # 팀원 초대 · 공유
    ├── Setting                # 앱 · 프로젝트 설정
    ├── Sidebar
    └── Common
```

<br>

## 🤝 협업 규칙

**브랜치**
```
type/#이슈번호-작업내용-이름
예) feat/#135-rightClickMenu-selina
```

**커밋**
```
feat: #이슈번호 제목      # 새 기능
fix: #이슈번호 제목       # 버그 수정
style: #이슈번호 제목     # UI · 스타일 수정
```

<br>

## 👥 팀원

| 라미 | 셀리나 | 소누 | 캇 | 코우 |
|:---:|:---:|:---:|:---:|:---:|
| Designer | Developer | PM | Designer | Developer |

