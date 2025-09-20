# eduCooN API 명세서

---

## 1. 유저 인증 (Auth)

### 1-1. 카카오 로그인
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | POST /api/auth/login/kakao |
| **Description** | 카카오 OAuth2 인증 후 사용자 로그인/회원가입 처리 |
| **Request Header** | Authorization: Bearer {kakao_access_token} |
| **Request Body** | 없음 (카카오 인증 서버에서 받은 토큰을 헤더에 포함) |
| **Response (성공)** | 200 OK <br>{ "token": "JWT_ACCESS_TOKEN" } |
| **Response (신규 회원 가입 시)** | 201 Created <br>{ "message": "회원가입 완료", "userId": 1 } |
| **Response (실패)** | 401 Unauthorized – 토큰이 유효하지 않음 <br>500 Internal Server Error – 서버 오류 |

---

## 2. 공부방 (StudyRooms)

### 2-1. 공부방 생성
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | POST /api/studyrooms |
| **Description** | 새로운 공부방을 생성한다. |
| **Request Body** | { "title": "스프링 부트 스터디", "state": "Focus", "max_members": 10, "is_public": false, "password": "password123", "can_enter_on_focus": true } |
| **Response (성공)** | 201 Created <br>{ "room_id": 1, "title": "스프링 부트 스터디", "state": "Focus", "max_members": 10, "is_public": false } |
| **Response (실패)** | 400 Bad Request – 요청 파라미터 오류 <br>500 Internal Server Error – 서버 오류 |

---

### 2-2. 공부방 목록 조회
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | GET /api/studyrooms |
| **Description** | 전체 공부방 목록을 페이지네이션하여 조회한다. |
| **Request Param** | ?page=0&size=10 |
| **Response (성공)** | 200 OK <br>{ "totalPages": 5, "currentPage": 0, "rooms": [ { "room_id": 1, "title": "스프링 부트 스터디", "state": "Focus", "is_public": true, "currentMembers": 5, "max_members": 10 } ] } |

---

### 2-3. 공부방 상세 조회
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | GET /api/studyrooms/{room_id} |
| **Description** | 특정 공부방의 상세 정보를 조회한다. |
| **Response (성공)** | 200 OK <br>{ "room_id": 1, "title": "스프링 부트 스터디", "state": "Focus", "host_id": 123, "members": [...] } |
| **Response (실패)** | 404 Not Found – 해당 공부방이 존재하지 않음 |

---

### 2-4. 공부방 수정
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | PUT /api/studyrooms/{room_id} |
| **Description** | 공부방 정보를 수정한다 (방장만 가능). |
| **Request Body** | { "title": "JPA 심화 스터디", "state": "Rest", "max_members": 8 } |
| **Response (성공)** | 200 OK <br>{ "room_id": 1, "title": "JPA 심화 스터디", "state": "Rest", "max_members": 8 } |
| **Response (실패)** | 403 Forbidden – 권한 없음 <br>404 Not Found – 공부방 없음 |

---

### 2-5. 공부방 참여 (RoomMembers)
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | POST /api/studyrooms/{room_id}/join |
| **Description** | 사용자가 공부방에 참여한다 (비공개 방은 비밀번호 필요). |
| **Request Body** | { "password": "password123", "goal": "JPA N+1 문제 해결하기" } |
| **Response (성공)** | 200 OK <br>{ "message": "공부방 참여 성공" } |
| **Response (실패)** | 401 Unauthorized – 비밀번호 오류 <br>409 Conflict – 이미 참여 중 <br>404 Not Found – 공부방 없음 |

---

### 2-6. 공부방 나가기
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | DELETE /api/studyrooms/{room_id}/members/me |
| **Description** | 사용자가 공부방을 나간다. |
| **Response (성공)** | 204 No Content |
| **Response (실패)** | 404 Not Found – 멤버가 아님 |

---

### 2-7. 공부방 멤버 조회
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | GET /api/studyrooms/{room_id}/members |
| **Description** | 해당 공부방 멤버 목록과 목표를 조회한다. |
| **Response (성공)** | 200 OK <br>[ { "member_id": 1, "user_id": 123, "nickname": "방장", "goal": "JPA 프로젝트 완성" }, { "member_id": 2, "user_id": 456, "nickname": "멤버1", "goal": "QueryDSL 마스터" } ] |

---

## 3. 투두리스트 (TodoItems)

### 3-1. 내 투두리스트 조회
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | GET /api/studyrooms/{room_id}/todos/me |
| **Description** | 사용자의 목표 및 투두리스트를 조회한다. |
| **Response (성공)** | 200 OK <br>{ "goal": "JPA N+1 문제 해결하기", "todos": [ { "todo_id": 1, "content": "관련 블로그 3개 읽기", "is_completed": false } ] } |

---

### 3-2. 특정 멤버 투두리스트 조회
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | GET /api/studyrooms/{room_id}/members/{member_id}/todos |
| **Description** | 특정 멤버의 목표 및 투두리스트를 조회한다. |
| **Response (성공)** | 200 OK <br>{ "goal": "QueryDSL 마스터", "todos": [ { "todo_id": 3, "content": "기본 문법 강의 수강", "is_completed": true } ] } |

---

### 3-3. 투두 아이템 생성
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | POST /api/studyrooms/{room_id}/todos |
| **Description** | 새로운 투두 아이템을 추가한다. |
| **Request Body** | { "content": "객체지향의 사실과 오해 1장 읽기" } |
| **Response (성공)** | 201 Created <br>{ "todo_id": 1, "content": "객체지향의 사실과 오해 1장 읽기", "is_completed": false } |

---

### 3-4. 투두 아이템 수정
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | PATCH /api/todos/{todo_id} |
| **Description** | 투두 아이템을 수정한다 (내용/완료 여부). |
| **Request Body** | { "is_completed": true } |
| **Response (성공)** | 200 OK <br>{ "todo_id": 1, "content": "객체지향의 사실과 오해 1장 읽기", "is_completed": true } |

---

### 3-5. 투두 아이템 삭제
| 구분 | 내용 |
| --- | --- |
| **Endpoint** | DELETE /api/todos/{todo_id} |
| **Description** | 투두 아이템을 삭제한다. |
| **Response (성공)** | 204 No Content |

---

## 4. 실시간 학습 관리 (WebSocket / STOMP)

### 4-1. 공부방 상태 구독
| 구분 | 내용 |
| --- | --- |
| **구독 주소** | /topic/studyrooms/{room_id} |
| **Description** | 공부방 내 이벤트를 실시간으로 수신한다. |
| **Payload 예시** | { "eventType": "TIMER_STATE_CHANGE", "data": { "state": "FOCUS", "remainingTime": 1500 } } |

---

### 4-2. 채팅 메시지 전송
| 구분 | 내용 |
| --- | --- |
| **전송 주소** | /app/studyrooms/{room_id}/chat |
| **Description** | 채팅 메시지를 전송한다. |
| **Payload 예시** | { "senderId": 123, "message": "안녕하세요" } |

---

### 4-3. 타이머 상태 변경
| 구분 | 내용 |
| --- | --- |
| **전송 주소** | /app/studyrooms/{room_id}/timer |
| **Description** | 방장이 공부방 타이머 상태를 변경한다. |
| **Payload 예시** | { "state": "FOCUS", "duration": 1500 } |
