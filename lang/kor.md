### 1.1. 목표 

**OSINT(Open Source Intelligence)** 는 공개된 정보(Open Source)에 대한 정보 수집 및 분석(Intelligence)을 뜻하며, 공개된 정보는 보통 블로그, SNS, 뉴스 기사, 혹은 정부 기관이 제공하는 다양한 통계 자료들이 포함합니다. 수사관이 OSINT는 범죄자가 온라인 커뮤니티에서 활동한 내역을 수집하거나, 범죄자가 개설한 피싱 사이트를 추적하는 등에 주로 사용됩니다. 

### 1.2. 주요 기능 및 특징 
OSSISTANT는 사이버 범죄자 프로파일링에 특화된 도구입니다. 용의자의 행적과 신원을 파악할 수 있도록 다양한 수집 경험을 제공합니다.  

- **Extension을 활용한 수동 수집**  
수사관이 원하는 데이터를 웹 브라우저 상에서 직접 수집할 수 있는 확장 프로그램(Extension)을 이용하여 수사관의 웹 브라우저를 통한 수동 수집을 간편화합니다.

- **OSINT 도구를 활용한 자동 수집**  
기존의 오픈 소스 OSINT 도구를 활용한 자동 수집을 지원합니다. 웹 대시보드에서 클릭 한 번으로 도구를 실행하고 결과를 확인하고, 데이터를 분석하기 위하여 관계망과 타임라인 그래프를 제공합니다. 수집한 데이터는 자동으로 반영되어 사건을 한 눈에 파악하고 용의자의 행위와 신원 추적하는 데에 도움을 줍니다. 

### 2.1. 설치 전 확인 사항 
##### 대시보드 
OSSISTANT는 개인정보보호를 위하여 로컬 웹 서버를 사용합니다. 

베타 테스트에서는 Docker를 이용하는 대신, 아래의 링크로 접속하여 웹 대시보드를 이용할 수 있습니다.
> http://13.209.168.47:3000/

##### 브라우저 
OSSISTANT는 브라우저 Chrome 확장 프로그램을 사용합니다. Chrome 브라우저 사용을 권장합니다.

### 2.2. 설치 프로세스 
OSSISTANT는 브라우저 확장 프로그램을 사용합니다. 

1. [크롬 웹 스토어](https://chromewebstore.google.com/)에서 OSSISTANT 검색
2. OSSISTANT 상세 페이지로 이동
3. Chrome에 추가 버튼 클릭

### 3.1. 용어 
- 대시보드(dashboard): Ossistant 웹 페이지를 뜻합니다. 대시보드는 아래에서 설명할 메인 페이지와 케이스 페이지를 포함합니다.
- 케이스(case): Ossistant는 크게 사건 단위로 데이터를 관리합니다. 사건에 포함된 모든 데이터는 독립적으로 저장되어 다른 사건에 영향을 미치지 않습니다.
- 라벨(label): 데이터를 분류하는 기준입니다. 노드의 성격에 따라 11가지로 분류되어 있습니다. 
- 노드(node): 관계망과 타임라인 그래프에서 하나의 항목으로 시각화 할 수 있는 정보입니다.
- 속성(property): Ossistant에서 정의하는 데이터의 가장 작은 단위로, 노드를 설명할 수 있는 정보입니다.
- 관계(edge): 노드와 노드의 연관성을 설명할 수 있는 정보입니다.
- 이벤트(event): 주요 노드인 SurfaceUser, DarkUser, Company, Person 노드와 그외 노드와의 관계를 가지는 노드들의 집합을 의미합니다.

<p align="center">
<img width="579" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/16238715-c1dd-49ed-b693-d1c8a8f15816"/>
</p>
<p align="center">그림1. 노드 레벨, 속성 표</p>

### 3.2. 구조
#### 3.2.1. 메인 페이지 
대시보드 접속 시 처음으로 보게 될 메인 페이지입니다. 
> 베타 테스트에서는 베타 테스트 배너가 먼저 표시됩니다. 하단의 시작하기 버튼을 클릭하여 메인페이지에 접속할 수 있습니다. 

케이스를 생성하고 관리할 수 있습니다. 좌측에서 케이스를 생성할 수 있으며, 기존 케이스는 우측 케이스 목록에 표시됩니다. 

![image-20231114-074505](https://github.com/ICHEaccount/Ossistant/assets/65109465/1085b218-7500-4702-b3e0-33e372c3ae92)
<p align="center">그림2. 메인 페이지</p>

#### 3.2.2. 케이스 페이지 
케이스를 새로 생성하거나 기존의 케이스를 선택하면 해당 케이스 페이지로 이동합니다. 케이스 페이지는 크게 좌측의 데이터 패널, 우측 상단의 관계망 패널, 그리고 우측 하단의 타임라인 패널로 구성되어 있습니다. 

- 데이터 패널
    - 데이터 리스트: 수집한 데이터를 관리합니다. 직접 데이터를 추가하거나 기존의 데이터를 수정/삭제할 수 있습니다.
    - 도구 실행: 원하는 데이터에 도구를 적용하여 실행합니다. 도구 실행 성공/오류 시 우측 하단에 알림이 등장합니다.
    - 결과 리스트: 도구 실행 정보와 그 결과를 표시합니다.

- 관계망 패널: 노드의 관계를 그래프로 표현합니다.

- 타임라인 패널
    - 전체 타임라인 (Whole Timeline): 이벤트 단위로 타임라인을 표시합니다.
    - 용의자 타임라인 (Suspect Timeline): 용의자의 행위 중심 타임라인을 표시합니다.
    - 도메인 타임라인 (Domain Timeline): 웹사이트와 관련된 타임라인을 표시합니다.

![image-20231114-074059](https://github.com/ICHEaccount/Ossistant/assets/65109465/81045515-3c38-4efb-9ccb-7ead5560dec0)
<p align="center">그림3. 케이스 페이지</p>

#### 3.2.3. 확장 프로그램 
확장 프로그램은 크롬 브라우저에서 Ossistant 확장 프로그램을 등록하여 사용할 수 있습니다. 

**팝업창**
 
브라우저 우측 상단의 확장 프로그램 아이콘을 클릭하면 나타나는 팝업 창입니다. 케이스를 만들거나 기존의 케이스를 검색하여 선택할 수 있습니다.
> :warning: 데이터 수집 이전에 반드시 브라우저 상단의 확장 프로그램을 클릭하여 케이스를 새로 생성하거나 케이스 검색을 통하여 기존 케이스를 선택해야 합니다.

<p align="center">
<img width="200" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/da39df23-1e57-48e2-99de-09a9ee91cd57"/>
</p>
<p align="center">그림4. 확장 프로그램 팝업창</p>

**컨텍스트 창*
컨텍스트 창은 웹 페이지의 텍스트를 드래그한 후 우클릭하면 사용할 수 있습니다. 

<p align="center">
<img width="250" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/9c4ae0d7-a64f-48be-b5d4-9e4df328f106"/>
</p>
<p align="center">그림5. 확장 프로그램 컨텍스트창</p>

드래그가 불가능한 사이트의 경우 **개발자 도구(F12) -> Settings(F1) -> Debugger-Disable JavaScript 체크** 하여 드래그를 활성화할 수 있습니다. 

<p align="center">
<img width="400" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/9e55344b-2dea-4efb-a528-ad2ff92114c3">
</p>
<p align="center">그림6. 드래그 활성화 설정 </p>

### 4.1 Case 관리

#### 4.1.1 Case 생성

케이스 생성은 확장 프로그램 팝업창이나 대시보드에서 만들 수 있습니다. 케이스 생성에 필요한 항목은 다음과 같습니다:

- 사건 명: 사건의 대략적인 개요를 담은 사건 명을 입력합니다. 케이스를 생성하기 위한 필수 항목입니다.
- 사건 번호: (선택) 수사 개시시 부여 받는 사건 번호를 사용할 수 있습니다.
- 수사관: (선택) 담당 수사관의 이름을 입력합니다
- 설명: (선택) 사건 설명을 간단히 입력합니다.

<p align="center">
<img width="632" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/60a48462-3f82-426e-8843-9e4d6268cb88">
</p>
<p align="center">그림 7. Case 생성 페이지</p> 


#### 4.1.2 Case 수정

웹 대시보드 메인 페이지에서 케이스 정보를 수정할 수 있습니다.

1. 웹 대시보드 메인 페이지에 접속합니다.
2. 오른쪽 케이스 목록에서 수정하려는 케이스를 찾습니다.
3. :pencilSquare: 버튼을 눌러 수정을 시작합니다.
4. :check: 버튼을 눌러 수정된 내역을 저장합니다.

<p align="center">
<img width="604" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/b2c18c77-a4ef-468d-b1fe-6d9cf68ba833">
</p> 
<p align="center">그림 8. 목록에 있는 Case</p>

<p align="center">
<img width="606" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/3aaaac9a-c46b-42d8-bba2-7196d90443de">
</p> 
<p align="center">그림 9. Case 수정</p>


#### 4.1.3 Case 삭제

웹 대시보드 메인 페이지에서 케이스를 삭제할 수 있습니다.

1. 웹 대시보드 메인 페이지에 접속합니다.
2. 오른쪽 케이스 목록에서 삭제하려는 케이스를 찾습니다.
3. :trash: 버튼을 눌러 삭제합니다.

### 4.2 데이터 수집

#### 4.2.1 대시보드에서 직접 추가

1. 좌측 데이터 패널에서 데이터 아이콘:data: 을 클릭합니다.
2. 생성하고자 하는 데이터의 카테고리를 선택합니다. (11가지 라벨이 3개의 카테고리에 분류되어 있습니다.)
3. 생성하고자 하는 데이터의 라벨을 선택합니다.
4. ⊕ 버튼을 클릭합니다.
5. 데이터를 입력하고 Create 버튼을 클릭합니다. *모든 데이터 형식의 가장 첫 항목은 필수 입력 항목입니다.

생성된 데이터는 데이터 패널은 물론, 관계망과 타임라인에도 자동으로 반영됩니다.

<p align="center">
<img width="560" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/9eb2f11e-6875-4ad4-aa5d-3674802798ec">
</p> 
<p align="center">그림 10. 대시보드 상에서 데이터 추가 </p>

#### 4.2.2 확장 프로그램

1. 웹페이지 상에서 수집하고자 하는 내용을 드래그하여 선택합니다.
2. 우클릭 시 나타나는 컨텍스트 메뉴의 ‘Ossistant’를 선택합니다.
3. 원하는 기능을 선택합니다.

⚠️ 고려사항 
- 확장 프로그램 데이터 수집 이전에 반드시 브라우저 상단의 확장 프로그램을 클릭하여 케이스를 새로 생성하거나 케이스 검색을 통하여 기존 케이스를 선택해야 합니다.
- 확장 프로그램에서 데이터 수집 후 대시보드에서 데이터를 확인하려면 새로고침하여야 합니다. F5를 누르거나 상단의 새로고침 :refresh: 버튼을 클릭해주세요.

#### 4.2.3 대시보드에서 툴 실행

- 사용 순서
1. 좌측의 메뉴에서 2번째, 도구 아이콘 :tools: 클릭
2. 검색 할 데이터의 라벨 선택
3. 실행 가능한 툴 선택
4. 검색 할 데이터 선택
5. 실행

- 실행 가능한 툴(베타 버전 기준)

|**도구**|**설명**|
|:---:|:---:|
|Whois|도메인을 입력값으로 도메인과 관련된 여러 정보를 알 수 있습니다.|
|Maigret|유저 이름을 입력값으로 그 이름과 같은 이름으로 가입했을 가능성이 있는 사이트 목록을 알 수 있습니다.|

<p align="center">
<img width="569" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/d8b00bc8-0b0a-4156-a1b7-9e13171ca056">
</p> 
<p align="center">그림 11. 도구 실행 </p>

실행 결과는 좌측의 메뉴에서 3번째 아이콘:run: 을 클릭하면 확인 할 수 있습니다.

> 베타 버전에서는 한 번에 하나의 데이터에만 도구를 실행할 수 있습니다.

<p align="center">
<img width="561" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/abe552e1-8080-47c3-a025-86571d8f4263">
</p> 
<p align="center">그림 12. 도구 실행 결과 </p>

### 4.3 데이터 관리

데이터 패널에서 데이터를 수정하고 삭제할 수 있습니다.

#### 4.3.1 데이터 수정

1. 수정할 데이터를 선택합니다.
2. :chevronRight: 버튼을 눌러 데이터 상세 보기로 이동합니다.
3. :pencilSquare: 버튼을 눌러 수정을 시작합니다.
4. 수정 사항을 반영하려면 체크 :check: 버튼을 눌러 데이터를 저장합니다.

수정 사항은 관계망과 타임라인에 자동으로 반영됩니다.

#### 4.3.2 데이터 삭제

1. 삭제할 데이터를 선택합니다.
2. :chevronRight: 버튼을 눌러 데이터 상세 보기로 이동합니다
3. :trash: 버튼을 눌러 데이터를 삭제합니다.

<p align="center">
<img width="415" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/3d54149b-fff8-43fc-a5a9-92c2a082e3a9">
</p> 
<p align="center">그림 13. 선택한 데이터 </p>

### 4.4 관계 그래프

수집된 데이터는 노드로 관계망에 표시됩니다. 각 노드를 클릭하면 데이터 패널에서 상세 정보를 확인할 수 있습니다. 사용자는 노드의 관계를 생성/수정/삭제할 수 있습니다.
![image-20231114-061728](https://github.com/ICHEaccount/Ossistant/assets/65109465/055db753-09c2-4fde-8d34-181fde18d997)
<p align="center">그림 14. 관계 그래프 </p>

#### 4.4.1 관계 생성

**버튼을 활용한 방법**

1. 관계 그래프 상단에 **Edit** 버튼 클릭 후 **Add Edge** 아이콘을 클릭합니다.
2. 노드를 드래그하여 관계 표시합니다.

<p align="center">
<img width="266" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/9ac44fc4-7edd-4a22-b796-509d1c7f1f6a">
</p> 
<p align="center">그림 15. 관계 생성 - 버튼 활용 </p>

**드래그를 활용한 방법**

1. 노드를 클릭합니다. 노드가 정상적으로 선택되면 노드 label이 볼드체로 변화합니다.
2. 노드를 드래그하여 관계를 표시합니다.

<p align="center">
<img width="300" alt="image-20231115-080628" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/04fbdf56-9c79-4303-b6d4-10462092f8d2">
</p> 
<p align="center">그림 16. 관계 생성 - 드래그 활용</p>

#### 4.4.2 관계 수정

1. 관계를 더블클릭하면 아래와 같이 각 관계 끝부분에 붉은 점이 표시됩니다.
2. 화살표 방향의 붉은 점을 연결하고 싶은 노드에 드래그하여 관계를 수정합니다.

<p align="center">
<img width="213" alt="image-20231115-081113" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/644bca96-2fd2-455b-9931-9164bf162e37">
</p> 
<p align="center">그림 17. 관계 수정</p>

#### 4.4.3 관계 삭제

1. 상단에 Edit 버튼을 클릭합니다.
2. 관계를 선택합니다. 관계가 정상적으로 선택되었다면, 붉은 화살표로 표시됩니다.
3. Delete selected를 선택하여 관계를 삭제합니다.

<p align="center">
<img width="451" alt="image-20231115-081409" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/651a9b1e-4aeb-4926-b2e3-d72ded5a6ca5">
</p> 
<p align="center">그림 18. 관계 삭제</p>


### 4.5 타임라인

케이스 페이지 우측 하단의 타임라인 패널에 대한 설명입니다. 좌측의 메뉴에서 3가지 형태 중 하나를 선택하여 표시할 수 있습니다.

#### 4.5.1 전체 타임라인 (Whole Timeline)
전체 타임라인의 경우, Company, Person, SurfaceUser, DarkUser 라벨과 최소 1회, 최대 2회까지 연결된 노드들 중, 시간 정보가 존재하는 데이터들이 그룹화 되어 시각화됩니다. 각 그룹은 Event 1, Event 2, Event 3... 과 같이 묶이게 됩니다.   

![image-20231114-061915](https://github.com/ICHEaccount/Ossistant/assets/65109465/8b19acf5-e587-479d-ad7b-9727aa813ce3)
<p align="center">그림 19. 전체 타임라인</p>

#### 4.5.2 용의자 타임라인 (Suspect Timeline)
용의자 타임라인의 경우, SurfaceUser, DarkUser와 직접적으로 연결된 (1회 연결된) 노드들 중, 시간 정보가 존재하는 데이터들이 그룹화되어 시각화됩니다. 각 그룹은 SurfaceUser, DarkUser 라벨의 username 속성에 따라 묶이게 됩니다. 

![image-20231114-061934](https://github.com/ICHEaccount/Ossistant/assets/65109465/d8e5b44f-95fd-48e8-b9b6-43ecc56510de)
<p align="center">그림 20. 용의자 타임라인</p>

#### 4.5.3 도메인 타임라인 (Domain Timeline)
도메인 타임라인의 경우, Domain(라벨) 노드와 연결된 Post(라벨) 노드가 존재할때, 그 데이터들이 그룹화되어 시각화됩니다. 각 그룹은 Domain(라벨) 노드의 domain 속성에 따라 묶이게 됩니다. 

![image-20231114-062115](https://github.com/ICHEaccount/Ossistant/assets/65109465/19d9deb3-7af6-4b5a-ad5b-960c1e034d5b)
<p align="center">그림 21. 도메인 타임라인</p>

## 5.1 FAQ
Q. Extension으로 데이터를 수집할때, 드래그가 안된다면 사이트마다 웹브라우저 설정을 해야하나요?

A. 네. 새로운 사이트에 접속하실때마다 **개발자 도구(F12) -> Settings(F1) -> Debugger-Disable JavaScript 체크** 하여 드래그를 활성화하셔야 합니다. 

## 5.2 연락처
e-mail: [iche230905@gmail.com](mailto:iche230905@gmail.com)