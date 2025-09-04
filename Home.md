# Welcome to the eduCooN-main wiki!

## ERD
User
| 컬럼명      | 타입     | 키  | 설명  |
| -------- | ------ | -- | --- |
| ID       | int    | PK | 아이디 |
| Nickname | string |    | 닉네임 |
| Role     | string | FK | 권한  |

Role
| 컬럼명  | 타입     | 키  | 설명 |
| ---- | ------ | -- | -- |
| Role | string | PK | 역할 |


## API 명세서
| 구분                        | 내용                                                                                                                                                                               |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Endpoint              | POST /api/auth/login/kakao                                                                                                                                                     |
| Description           | 카카오 OAuth2 인증 후 사용자 로그인/회원가입 처리                                                                                                                                                  |
| Request Header        | Authorization: Bearer {kakao_access_token}                                                                                                                                     |
| Request Body          | 없음 (카카오 인증 서버에서 받은 토큰을 헤더에 포함)                                                                                                                                                   |
| Response (성공)         | 200 OK <br>json 자체 JWT 토큰                                                   |
| Response (신규 회원 가입 시) | 201 Created <br>json { "message": "회원가입 완료", "userId": 1 }                                                                                                                   |
| Response (실패)         | 401 Unauthorized – 토큰이 유효하지 않음 <br>500 Internal Server Error – 서버 오류                                                                                                         |
| Flow                  | 1. 프론트에서 카카오 로그인 → 카카오 인증 서버에서 access_token 발급 <br>2. 발급받은 토큰을 서버 /api/auth/login/kakao에 전달 <br>3. 서버에서 사용자 정보 조회 후 DB 검증 <br>4. 신규면 회원가입, 기존이면 로그인 처리 <br>5. JWT 토큰 발급 후 반환 |