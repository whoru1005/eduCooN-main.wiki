# Welcome to the eduCooN Wiki!

## 1. 프로젝트 개요
eduCooN(Study Co-On)은 온라인 스터디룸 기반 협업 서비스입니다.  
사용자는 스터디룸을 만들고 참여하며, 목표와 TODO를 관리하여 효율적으로 학습할 수 있습니다.  

---

## 2. ERD & 데이터베이스 설계
### ERD 다이어그램

### 주요 테이블 설명
#### Users
| 컬럼명   | 타입   | 키  | 설명   |
| -------- | ------ | --- | ------ |
| id       | Int    | PK  | 사용자 아이디 |
| nickname | String |     | 닉네임 |
| email    | String |     | 이메일 |
| role     | String | FK  | 권한(Role) |

#### Role
| 컬럼명 | 타입   | 키  | 설명 |
| ------ | ------ | --- | ---- |
| role   | String | PK  | 역할 (User, Manager, Admin) |

#### StudyRooms
| 컬럼명          | 타입   | 키  | 설명                  |
| --------------- | ------ | --- | --------------------- |
| room_id         | Int    | PK  | 스터디룸 ID           |
| title           | String |     | 스터디룸 이름         |
| state           | String |     | 상태 (Focus, Rest, Question) |
| max_members     | Int    |     | 최대 인원수           |
| is_public       | Bool   |     | 공개 여부             |
| password        | String |     | 비공개 시 비밀번호     |
| is_active       | Bool   |     | 활성화 여부           |
| can_enter_on_focus | Bool |     | 집중타임 입장 가능 여부 |
| host_id         | Int    | FK  | 방장 ID (Users.id)    |

#### RoomMembers
| 컬럼명   | 타입   | 키  | 설명        |
| -------- | ------ | --- | ----------- |
| member_id| Int    | PK  | 멤버 ID     |
| goal     | String |     | 개인 목표   |
| user_id  | Int    | FK  | 사용자 ID   |
| room_id  | Int    | FK  | 스터디룸 ID |

#### TodoItems
| 컬럼명     | 타입   | 키  | 설명           |
| ---------- | ------ | --- | -------------- |
| todo_id    | Int    | PK  | TODO ID        |
| member_id  | Int    | FK  | 멤버 ID        |
| content    | String |     | 세부 내용      |
| is_completed | Bool |     | 완료 여부      |

---

## 3. API 명세서

### 인증 API
| 구분                        | 내용 |
| --------------------------- | ---- |
| **Endpoint**                | POST /api/auth/login/kakao |
| **Description**             | 카카오 OAuth2 인증 후 로그인/회원가입 |
| **Request Header**          | Authorization: Bearer {kakao_access_token} |
| **Request Body**            | 없음 |
| **Response (성공)**         | 200 OK <br>{ "token": "JWT토큰" } |
| **Response (회원가입)**     | 201 Created <br>{ "message": "회원가입 완료", "userId": 1 } |
| **Response (실패)**         | 401 Unauthorized <br>500 Internal Server Error |

---

### 스터디룸 API
#### 1. 스터디룸 생성
- **POST /api/studyrooms**  
- Request: { "title": "JPA 스터디", "max_members": 10, "is_public": false, "password": "1234" }  
- Response: 201 Created { "room_id": 1, "title": "JPA 스터디" }

#### 2. 스터디룸 목록 조회
- **GET /api/studyrooms?page=0&size=10**  
- Response: 200 OK { "totalPages": 3, "rooms": [...] }

#### 3. 스터디룸 상세 조회
- **GET /api/studyrooms/{room_id}**  
- Response: 200 OK { "room_id": 1, "title": "JPA 스터디", "members": [...] }

#### 4. 스터디룸 참여
- **POST /api/studyrooms/{room_id}/join**  
- Request: { "password": "1234", "goal": "JPA 학습 완료" }  
- Response: 200 OK { "message": "참여 성공" }

#### 5. 스터디룸 나가기
- **DELETE /api/studyrooms/{room_id}/members/me**  
- Response: 204 No Content

---

### TODO API
#### 1. TODO 생성
- **POST /api/todos**  
- Request: { "member_id": 1, "content": "JPA 챕터 5 읽기" }  
- Response: 201 Created { "todo_id": 1, "content": "JPA 챕터 5 읽기", "is_completed": false }

#### 2. TODO 조회
- **GET /api/todos/{member_id}**  
- Response: 200 OK [ { "todo_id": 1, "content": "JPA 챕터 5 읽기", "is_completed": false } ]

#### 3. TODO 완료 처리
- **PUT /api/todos/{todo_id}**  
- Request: { "is_completed": true }  
- Response: 200 OK { "todo_id": 1, "is_completed": true }

---

## 4. 시스템 아키텍처 (초안)
- Frontend: React / Vue (미정)
- Backend: Node.js (Express)
- DB: MySQL
- Auth: JWT + Kakao OAuth2

---

## 5. 개발 가이드
- Git Branch 전략: main / dev / feature/*
- 코드 컨벤션: ESLint + Prettier
- PR 규칙: 최소 1명 이상 리뷰 승인 필요

---

## 6. 향후 계획
- 실시간 채팅 (WebSocket)
- 집중 모드 타이머
- 목표 달성률 대시보드
