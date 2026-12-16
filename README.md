## Hello Imhwan

<!-- Header -->

![Waving](https://capsule-render.vercel.app/api?type=waving&height=200&text=Keep%20Coding%20Consistently!&fontAlign=40&fontAlignY=40&fontSize=35&color=gradient)


### 🙇 안녕하세요, 개발자 임태환입니다!

웹 서비스를 **설계 · 구현 · 배포 · 운영**까지 한 흐름으로 다룹니다.
지금은 **루멘타보**에서 메이커 교육 플랫폼의 백엔드와 운영 환경(AWS, CI/CD, DB 마이그레이션)을 만들고 있습니다.
데이터 구조와 권한, 배포 안전장치처럼 **한 번 정하면 오래 가는 것**을 신중하게 다루는 편입니다.

## 📫 Contact 📫
<a href="https://velog.io/@lth0112/posts">
    <img src="https://img.shields.io/badge/Velog-1EBC8F?style=for-the-badge&logo=velog&logoColor=white"/>
</a>
<a href="mailto:ynw2341@naver.com">
    <img src="https://img.shields.io/badge/ynw2341@naver.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>

<!-- Body -->

### 🏢 Experience
#### 루멘타보 (Lumentavo) · 메이커 교육 플랫폼
<!-- 직함과 재직 기간은 여기에 직접 적어 주세요. 예: 2026.NN ~ 현재 · 직함 -->
메이커 스쿨(학습), 키트·부품 스토어, 커뮤니티, 보호자 연결을 한 곳에서 제공하는 교육 플랫폼입니다.

**Stack** · Python(FastAPI) · PostgreSQL 17 · React/TypeScript · Docker · Nginx · AWS · GitHub Actions · Terraform

**한 일**
- **운영 환경 구축과 이전**: 기존 호스팅 플랫폼 의존을 걷어내고 AWS(EC2 + RDS)에서 직접 운영하는 구조로 전환했습니다. Terraform(IaC)기반으로 인프라 일관성을 유지 중입니다.
- **백엔드 설계**: 헥사고날 구조(ADR)로 계층 경계를 `import-linter`로 CI에서 강제하고, 권한은 PostgreSQL RLS와 유스케이스로 이중화했습니다.
- **안전한 배포 파이프라인**: `main` 병합이 곧 배포이고, GitHub Actions OIDC로 장기 키 없이 AWS에 접근합니다. 이미지는 digest로 배포하고, 마이그레이션은 additive 여부를 자동 판정하며 사전 스냅샷을 뜹니다. 실패하면 자동으로 이전 버전으로 되돌립니다.
- **저장소 분리와 계약 관리**: 백엔드, 프런트, 인프라를 나누고 OpenAPI 스냅샷으로 API 계약을 CI에서 검증합니다.
- **테스트**: pgTAP(DB 권한 계약), 백엔드 단위 테스트 1,900+개, 프런트 1,000+개, Playwright E2E, 로컬에서 CI 전체를 재현하는 Local CI.
- **퍼널 분석 (방문 → 상품 조회 → 쿠팡 이동)**: 사이트 방문, 상품 페이지 조회, 쿠팡 이동 클릭을 날짜별로 집계하고 관리자 화면에서 단계별 수치와 상품 조회 대비 쿠팡 이동 비율, 유입 경로(직접·검색·SNS), 많이 본 페이지·상품을 볼 수 있게 했습니다.

### 🦾 Skills
**🧑‍💻 Languages and Frameworks**
![java](https://img.shields.io/badge/java-ffffff.svg?&style=for-the-badge&logo=openjdk&logoColor=black)
![spring](https://img.shields.io/badge/spring-6DB33F.svg?&style=for-the-badge&logo=spring&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-F05032.svg?&style=for-the-badge&logo=Hibernate&logoColor=white)
![python](https://img.shields.io/badge/python-3776AB.svg?&style=for-the-badge&logo=python&logoColor=white)
![fastapi](https://img.shields.io/badge/fastapi-009688.svg?&style=for-the-badge&logo=fastapi&logoColor=white)
![typescript](https://img.shields.io/badge/typescript-3178C6.svg?&style=for-the-badge&logo=typescript&logoColor=white)
![react](https://img.shields.io/badge/react-61DAFB.svg?&style=for-the-badge&logo=react&logoColor=black)

**🗄️ Data**
![postgresql](https://img.shields.io/badge/postgresql-4169E1.svg?&style=for-the-badge&logo=postgresql&logoColor=white)
![mysql](https://img.shields.io/badge/mysql-4479A1.svg?&style=for-the-badge&logo=mysql&logoColor=white)
![elasticsearch](https://img.shields.io/badge/elasticsearch-005571.svg?&style=for-the-badge&logo=elasticsearch&logoColor=white)
![kafka](https://img.shields.io/badge/kafka-231F20.svg?&style=for-the-badge&logo=apachekafka&logoColor=white) 
![logstash](https://img.shields.io/badge/logstash-005571.svg?&style=for-the-badge&logo=logstash&logoColor=white)

**🛠️ Infra and Tools**

![AWS](https://img.shields.io/badge/AWS-FF9900.svg?&style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-007ACC.svg?&style=for-the-badge&logo=Docker&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639.svg?&style=for-the-badge&logo=nginx&logoColor=white)
![linux](https://img.shields.io/badge/linux-FCC624.svg?&style=for-the-badge&logo=linux&logoColor=black)
![githubactions](https://img.shields.io/badge/GitHub%20Actions-2088FF.svg?&style=for-the-badge&logo=githubactions&logoColor=white)
![terraform](https://img.shields.io/badge/terraform-844FBA.svg?&style=for-the-badge&logo=terraform&logoColor=white)
![git](https://img.shields.io/badge/git-F05032.svg?&style=for-the-badge&logo=git&logoColor=white)
![github](https://img.shields.io/badge/github-181717.svg?&style=for-the-badge&logo=github&logoColor=white)

### 🎓 Certifications
![정보처리기사](https://img.shields.io/badge/%EC%A0%95%EB%B3%B4%EC%B2%98%EB%A6%AC%EA%B8%B0%EC%82%AC-Engineer%20Information%20Processing-0A66C2?style=for-the-badge)
![ADsP](https://img.shields.io/badge/ADsP-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B6%84%EC%84%9D%20%EC%A4%80%EC%A0%84%EB%AC%B8%EA%B0%80-00875A?style=for-the-badge)
![리눅스마스터 2급](https://img.shields.io/badge/%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0-2%EA%B8%89-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![SQLD](https://img.shields.io/badge/SQLD-SQL%20%EA%B0%9C%EB%B0%9C%EC%9E%90-E3702D?style=for-the-badge)
![Elastic Certified Engineer](https://img.shields.io/badge/Elastic-Certified%20Engineer-005571?style=for-the-badge&logo=elastic&logoColor=white)

| 자격증 | 발급 기관 |
|---|---|
| 정보처리기사 | 한국산업인력공단 |
| ADsP | 한국데이터산업진흥원 |
| 리눅스마스터 2급 | 한국정보통신진흥협회 |
| SQLD | 한국데이터산업진흥원 |
| Elastic Certified Engineer | Elastic |
<!-- 취득일을 표에 추가하고 싶으면 열을 하나 더 만드세요. -->

<!-- Footer -->

![Footer](https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=gradient)
