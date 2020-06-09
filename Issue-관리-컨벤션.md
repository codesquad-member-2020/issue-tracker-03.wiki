# Issue 컨벤션

## 1. Issue 생성 컨벤션
![image](https://user-images.githubusercontent.com/58318174/80937911-ea9d7f80-8e11-11ea-9254-2ac03434c7ee.png)
1. Issue 제목, 2. Assignees 설정, 3. Label 설정, 4. Projects 설정, 5. Milestone 설정

### ① Issue 제목
`[Class] Contents` 형식으로 작성
- Example `[FE] 스켈레톤 코드 작성`

### ② Assignees 설정
- 작성자 본인을 `Assignees' 로 설정
- `assign your self` 버튼을 클릭하면 쉽게 본인 링킹 가능.  
![image](https://user-images.githubusercontent.com/58318174/80937377-ca6cc100-8e0f-11ea-9a4f-ce33dc0008a4.png)

### ③ Label 설정
- 작성자가 해당되는 Label 설정  
![image](https://user-images.githubusercontent.com/58318174/80937421-fbe58c80-8e0f-11ea-8ebd-c9c275f55bcc.png)

### ④ Project 설정 
- 해당 프로젝트인 '숙서예약 서비스' 를 선택  
![image](https://user-images.githubusercontent.com/58318174/82175681-7e417680-990f-11ea-9330-cd67ad19ba34.png)


### ⑤ Milestone 설정
- 이슈가 해당되는 주차 (1주차: Phase 1, 2주차: Phase 2, 3주차: Phase 3) 를 선택.  
![image](https://user-images.githubusercontent.com/58318174/82175774-d0829780-990f-11ea-98e9-8f37213b0ca5.png)

※ 이슈 생성 직후에는 Template 기능에 의해서 Triage 가 자동으로 'To Do' 로 변경되도록 설정되어 있음.

## 3. Issue 진행 상황 변경 (To Do -> In Progress)
- 개발 진행이 시작되었으면 Project 의 column 을 `In Progress` 로 변경  
![image](https://user-images.githubusercontent.com/58318174/82175937-4555d180-9910-11ea-8d24-3bfb017a3262.png)
- 이슈 제목이나 내용 수정이 발생하면 자유롭게 내용 수정


## 4. Issue 처리 완료 (In Progress -> Done)
- Project 가 설정 된 Issue 를 Close 처리 하면 Triage 가 Done 으로 변경되도록 설정되어 있음.  
![image](https://user-images.githubusercontent.com/58318174/82176016-7b935100-9910-11ea-8466-973235a892ff.png)
- commit 메시지에서 Close 를 활용하여 이슈를 Close 위에서 설명한 자동변경 기능으로 인해 Done 으로 변경됨.