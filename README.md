# Spring Boot 웹 서비스 + AWS 무중단 배포

Spring Boot로 게시판 웹 서비스를 만들고, AWS에 CI/CD와 무중단 배포까지 구성한 학습 프로젝트입니다.
『스프링 부트와 AWS로 혼자 구현하는 웹 서비스』 실습을 따라가며 직접 구성했습니다. (2022)

## 구성

```
GitHub push ─▶ Travis CI (빌드·테스트) ─▶ S3 (배포 묶음 업로드) ─▶ CodeDeploy ─▶ EC2
                                                                          │
                                                Nginx ─▶ Spring Boot :8081 / :8082 (번갈아 교체)
                                                                          │
                                                                       MariaDB
```

## 구현한 것

**애플리케이션**
- 게시글 등록·조회·수정·삭제 REST API와 Mustache 화면
- Spring Data JPA, `BaseTimeEntity`로 생성·수정 시각 자동 기록(JPA Auditing)
- Spring Security + OAuth2 로그인(Google, Naver), 커스텀 `@LoginUser` 인자 리졸버로 세션 사용자 주입
- Spring Session JDBC로 세션을 DB에 저장해 서버를 재시작하거나 교체해도 로그인이 유지되게 함
- 컨트롤러·리포지토리·DTO 단위 테스트, `@WithMockUser` 보안 테스트

**배포**
- Travis CI: `master` push 때 빌드·테스트 후 jar와 배포 스크립트를 zip으로 묶어 S3에 업로드, CodeDeploy 호출
- CodeDeploy `appspec.yml`: `stop.sh` → `start.sh` → `health.sh` 순서로 배포 훅 실행
- 무중단 배포: 실행 중이 아닌 포트(8081/8082)에 새 버전을 띄우고 헬스 체크(`/profile`)가 통과하면 Nginx 프록시 대상을 바꿔 reload (`switch.sh`)
- 운영 비밀값(OAuth 키, DB 접속 정보)은 저장소에 두지 않고 EC2의 별도 properties 파일을 `spring.config.location`으로 읽음

## 기술

Java 8 · Spring Boot 2.1 · Spring Data JPA · Spring Security OAuth2 · Spring Session JDBC · Mustache · Gradle · H2(테스트) · MariaDB · AWS EC2 / S3 / CodeDeploy · Travis CI · Nginx

## 배운 것

- 배포를 사람이 하지 않고 push 하나로 끝나게 만드는 흐름(CI → 저장소 → 배포 도구 → 서버)
- 포트 두 개와 리버스 프록시만으로 중단 없이 버전을 교체하는 방법
- 세션을 서버 밖(DB)에 두어야 서버 교체·확장 때 로그인이 끊기지 않는다는 점
