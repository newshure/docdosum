# [독도-섬ᴷᴿ] 태그 체계

[독도-섬ᴷᴿ] 앱의 태그 체계 화면에서 **[가져오기]** 로 받는 표준 배포용 체계입니다.
받은 체계는 **그대로** 태그로 쓸 수 있고, 필요하면 개념을 **더하거나 고칠** 수 있습니다 (태그 체계 화면).
독도-섬이 외부 표준을 참고해 새로 지었습니다 — 이름과 쓰는 때는 독도-섬이 새로 쓴 것이고, 외부 자료의 글을 옮기지 않았습니다.

| 파일 | 체계 | 개념 | 언어 | 받으면 |
|---|---|---|---|---|
| `industry.ttl` | 산업 분야 | 70 | ko · en | 전부 들여옴 (apply) |
| `doc-type.ttl` | 업무 문서 종류 | 44 | ko · en | 전부 들여옴 (apply) |
| `system-type.ttl` | IT 시스템·솔루션 종류 | 43 | ko · en | 전부 들여옴 (apply) |
| `tech.ttl` | 기술·도구 (Kubernetes·PostgreSQL 등) | 77 | ko · en | 전부 들여옴 (apply) |
| `std-media-type.ttl` | 파일 형식(미디어 유형) | 51 | ko · en | 전부 들여옴 (apply) |
| `std-resource-type.ttl` | 자료 형태 | 12 | ko · en | 전부 들여옴 (apply) |

`std-*` 는 공개·허용형 표준에서 뽑은 코드 어휘로, `scripts/genvocab` 생성기로 만듭니다(손으로 고치지 않음).
`industry` · `doc-type` · `system-type` · `tech` 는 독도-섬이 직접 지은 분류입니다 (`tech` 의 제품명은 각 소유자의 고유 명칭 · 상표).

- 형식: W3C SKOS (Turtle). 개념마다 대표 이름 하나(ko·en), 상위 개념 하나 (ISO 25964 의 원칙).
- 세 체계는 이름이 서로 겹치지 않아, 모두 받아도 한 보관소 안에서 충돌하지 않습니다.
- `catalog.json` 은 앱이 읽는 가져오기 목록이고 ed25519 로 서명합니다. 체계 파일의 SHA-256 이 목록과 같아야 앱이 씁니다.
- `sample.ttl` · `catalog-sample.json` 은 가져오기 동작을 확인하는 예시(시험용)입니다.

## 쓰는 흐름

1. **가져오기**: 태그 체계 화면에서 위 체계를 받습니다 (apply — 개념을 모두 내 태그 체계에 들여옵니다).
2. **그대로 태그**: 들여온 개념을 바로 태그로 씁니다 (바꾸지 않아도 됩니다).
3. **필요 시 추가·변경**: 없는 개념은 새로 만들고, 이름·상위·설명을 고칩니다. 같은 이름은 기존 개념에 이어집니다.

## 범위

- `industry` 산업 분야: 금융(은행·증권·보험) · 제조(화학·전자·전기·기계·자동차·조선·철강·식품·섬유·제약) · 건설 · 유통 · 운수 · 정보통신(SW·IT서비스·통신·플랫폼·게임·미디어·데이터) · 금융 · 부동산 · 전문서비스 · 공공 · 교육 · 보건 · 예술 등.
- `doc-type` 업무 문서 종류: 계약 · 거래 · 회의·보고(회의록·보고서·벤치마크 테스트 보고서) · 기획·결재(기획안·제안서·제안요청서·품의서) · 대외·알림 · 규정·설명(매뉴얼·명세서·요구사항 정의서) · 인사·증빙(이력서·증명서).
- `system-type` IT 시스템·솔루션: 경영관리(ERP·회계·HRM·전자결재·그룹웨어) · 고객·영업(CRM) · 공급망·생산(SCM·MES·WMS·PLM) · 정보·콘텐츠(문서관리·지식관리·CMS·포털) · 데이터·분석(DBMS·DW·BI·ETL·AI) · 협업 · 인프라·운영(클라우드·가상화·모니터링·ITSM·백업·DevOps) · 보안(IAM·네트워크·단말·데이터·관제).

## 참고한 자료

외부 개념과는 같은 뜻의 주소만 `skos:exactMatch` · `skos:closeMatch` 로 잇습니다 (내용은 옮기지 않습니다). 산업 분야의 Wikidata · ISIC IRI 매핑은 다음 판에서 넓힙니다.

| 자료 | 쓴 곳 | 사용권 (공식 표기) |
|---|---|---|
| Wikidata | 분류 체계의 같은 뜻 주소 (`http://www.wikidata.org/entity/Q…`) | CC0 — https://www.wikidata.org/wiki/Wikidata:Copyright |
| IANA Media Types | `std-media-type.ttl` 의 MIME 타입 | 공용 (2021 IANA·IETF 공동성명) — https://www.iana.org/assignments/media-types/ |
| DCMI Type Vocabulary | `std-resource-type.ttl` 의 자료 형태 + exactMatch (`http://purl.org/dc/dcmitype/`) | CC BY 4.0 — https://www.dublincore.org/about/copyright/ |
| 통계청 한국표준산업분류(KSIC) | 산업 분야의 대/중분류 뼈대 (구조만 참고, 해설 옮기지 않음) | 통계청 분류 — 범위 참고용 |
| UN ISIC Rev.4 | 산업 분야 대분류(section A~S) 대응 표기 (구조만 참고) | UN 발행물 — 범위 참고용 |
| 행정업무의 운영 및 혁신에 관한 규정 제4조 | 공문의 쓰는 때 (공문서의 종류) | 법령 |

라이선스 등 이용 조건은 이 저장소의 사용권을 따릅니다. 참고한 자료의 조건은 위 주소에서 직접 확인하세요.
GICS(MSCI·S&P) 등 독점·비오픈 분류는 쓰지 않았습니다.
