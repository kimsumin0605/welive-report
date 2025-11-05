# 🏠 welive-report  
📚 **Welive 프로젝트 회고록**  

- **배포 링크:** [https://www.welive-test.online](https://www.welive-test.online)  
- **Swagger:** [https://api.welive-test.online/api/docs/](https://api.welive-test.online/api/docs/)

---

## 📅 프로젝트 소개  

### 개발 기간  
> **2025.09.15 ~ 2025.11.03**

**Welive**는 입주민∙관리자∙슈퍼 어드민의 역할에 따라 맞춤형 기능을 제공하는 **스마트 아파트 운영 시스템**으로,  
주민들과 관리 단체를 위한 상호 관리 플랫폼입니다.  

- 입주민 명부 관리, 민원 처리, 주민 투표, 공지사항 등록 등 관리 기능을 통합 제공  
- 실시간 알림 및 자동 승인 시스템을 통해 관리 효율성 향상  
- 복잡한 아파트 관리 업무를 간편하고 자동화된 방식으로 개선  

---

## ⚙️ 기술 스택 및 개발 환경  

| 항목 | 기술 |
|------|------|
| **Runtime** | Node.js |
| **Language** | TypeScript |
| **Framework** | Express.js |
| **ORM** | TypeORM |
| **Database** | PostgreSQL |
| **Validation** | Zod |
| **Testing** | Jest + Supertest |

**기타 개발 환경**  
- Version Control : Git & GitHub  
- CI/CD : GitHub Actions  
- API Testing : Postman  
- Scheduler : node-cron  
- Code Style : ESLint + Prettier  

---

## 💡 담당 기능: 입주민 명부 + 입주민 계정 + Swagger 문서화

### 🧾 입주민 명부  

**명부 등록**
- 개별 등록과 파일 등록(csv) 두 가지 방식 지원  
- 개별 등록 시: 이름, 세대구분(세대원/세대주), 연락처, 동, 호수 정보 필요  
- CSV 업로드 시, 템플릿 파일 양식 다운로드 기능 제공  

**명부 조회**
- 등록된 입주민 정보 조회 (동, 호수, 이름, 연락처, 세대구분, 가입 여부 포함)  
- 필터링 (동/호/거주 여부/가입 여부) 및 검색 기능 제공  
- 전체 명부를 `.csv` 파일로 다운로드 가능  

**명부 수정**
- 기존 입주민 정보 수정 가능  

**명부 삭제**
- 명부 삭제 시, 해당 명부와 연결된 계정도 자동 삭제  

---

### 👤 입주민 계정  

- 관리자는 위리브 가입 입주민의 계정 관리 가능  
- 회원가입 신청 승인/거절 기능 제공  
- 신청 정보와 명부 정보가 일치하면 자동 승인  
- 계정 수정 및 삭제 가능  

**거절 계정 일괄 정리**
- 권한별 거절 계정 일괄 삭제 가능  
  - 슈퍼관리자: “관리자 계정 신청” 거절 목록 정리  
  - 관리자: “입주민 계정 신청” 거절 목록 정리  

---

## 🧩 트러블 슈팅  

### 1️⃣ CSV 업로드 시 대용량 데이터 삽입 성능 저하 문제  

**문제점**  
- CSV 파일 업로드 과정에서 각 행마다 `Resident` 존재 여부를 `findOne()`으로 개별 조회하면서 **N+1 쿼리 문제** 발생  
- CSV 1,000행 업로드 시 DB 요청도 1,000회 발생 → 서버 부하 증가  

**원인 분석**  
- 각 행 단위로 DB를 조회하는 구조로 인해 데이터 양이 많을수록 트래픽 선형 증가  
- DB Connection Pool 포화 및 응답 지연 문제 발생  

**해결 방법**  
- CSV의 모든 `(building, unitNumber, name)` 조합을 한 번에 추출  
- IN 조건으로 한 번에 DB 조회  
- 이미 존재하는 레코드 제외 후 남은 데이터만 **bulk insert (일괄 삽입)**  
- 단일 트랜잭션으로 처리해 일관성과 안정성 확보  

**적용 후 효과**  
- DB 요청이 “행 수만큼 → 단 2회(조회 1회 + 삽입 1회)”로 감소  
- 대용량 CSV 업로드 속도 대폭 향상  
- 코드 유지보수성 및 확장성 향상  

---

### 2️⃣ 파일 다운로드 시 `Invalid character in header content ["Content-Disposition"]` 오류  

**문제점**  
- Node.js에서 **한글 파일명**을 그대로 `Content-Disposition` 헤더에 넣을 경우  
- `Invalid character in header content` 오류 발생  

**원인 분석**  
- HTTP 헤더는 **ASCII 문자만 허용**  
- 한글, 공백, 특수문자 등의 비ASCII 문자가 포함되면 Node.js가 에러 발생  

**해결 방법**  
기본적인 영문 파일명만 사용할 경우 아래와 같이 처리해도 정상 동작함:
```ts
const timestamp = dayjs().format('YYYYMMDD_HHmmss');
const filename = `residents_${timestamp}.csv`;

res.setHeader('Content-Type', 'text/csv; charset=utf-8');
res.setHeader('Content-Disposition', `attachment; filename="${filename}"`);
res.status(200).send(csvData);
```

### 3️⃣ Docker 환경에서 컨테이너 접속 실패 및 포트 점유 문제  

**문제점**  
- `localhost:8080` 접속 불가, 컨테이너 비정상 상태 발생  
- 로컬 PostgreSQL 서비스가 도커의 `5432` 포트를 점유하는 경우 존재  

**원인 분석**  
- 로컬 PostgreSQL 서비스가 이미 실행 중  
- 비정상 종료된 컨테이너가 네트워크 충돌을 유발  

**해결 방법**  
1. **로컬 PostgreSQL 서비스 중지**  
   ```bash
   sudo systemctl stop postgresql
   ```

도커 컨테이너 재시작

```
docker compose down  # 기존 컨테이너 정리  
docker compose up -d # 백그라운드 재실행
```

* 브라우저에서 접속 확인 http://localhost:8080
* 접속하여 정상 동작 확인

**적용 후 효과**
* 포트 충돌 문제 해결
* 정상적인 컨테이너 재실행 및 네트워크 안정성 확보
  
### 4️⃣ 팀원이 구현한 공지사항 문제 해결

**문제점**:
- 기존 코드에서 공지사항 생성 시 boardId를 프론트에서 직접 전달받아 프론트엔드 연동 시 공지사항 목록조회, 생성이 어려움.
- boardId 누락 시 서버에서 오류 발생

**해결 방법** :
  
- 게시판 ID 자동 설정 로직 추가
- 사용자 조회 → 아파트 ID 확인 → 해당 아파트의 게시판 ID 자동 조회 후 설정
- DTO 수정
- boardId를 optional/nullable로 변경
- 프론트에서 전달하지 않아도 오류 발생하지 않도록 개선

**적용 후 효과** :
  
- 공지 생성/수정/삭제 시 boardId 누락 오류 방지
- 사용자 기반 아파트 자동 매핑으로 사용성 향상

#### 🧪 단위 & 통합 테스트

| 항목            | 설명                                                                                                                                     |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **테스트 프레임워크** | Jest + Supertest                                                                                                                       |
| **테스트 범위**    | 유닛 테스트 + 통합 테스트                                                                                                                        |
| **주요 시나리오**   | 슈퍼 관리자가 관리자를 승인하면 아파트 자동 연결 → 관리자의 입주민 명부 CRUD 기능 검증 → 입주민 목록 CSV 업로드/다운로드 테스트 → 사용자 기반 입주민 등록 테스트 → 예외 케이스(존재하지 않는 userId, 동/호 누락) 검증 |

#### 폴더 구조(입주민)
```
residents/
├── assets/
│   └── residents-template.csv
├── dtos/
│   ├── create-resident.dto.ts
│   ├── resident-csv.dto.ts
│   ├── resident-filter.dto.ts
│   └── update-resident.dto.ts
├── test/
│   ├── resident.integration.test.ts
│   └── resident.service.test.ts
├── utils/
│   ├── resident-csv.util.ts
│   └── resident.util.ts
├── resident.constants.ts
├── resident.controller.ts
├── resident.router.ts
└── resident.service.ts
```
💬 종합 회고
* 대용량 데이터 처리 → 쿼리 구조 개선과 일괄 트랜잭션 처리의 중요성 체감
* 서버-클라이언트 통신 → 인코딩 규격과 헤더 제약의 중요성 학습
* Docker 환경 관리 → 로컬 서비스 충돌 및 네트워크 구조 이해 강화
* 협업 경험 → 공통 DTO 관리 및 오류 원인 공유 프로세스의 필요성 인식
