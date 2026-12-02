# 근대 문인 독서 이력 데이터베아스

이 문서는 근대 문인의 독서 이력을 데이터베이스로 구조화하기 위한 **RDF/Turtle(`.ttl`) 데이터셋**을 공개한 저장소입니다.

## 1. 데이터셋 개요

본 데이터셋은 원본 데이터인 `ReaidngList_Kimgirim.xlsx` 와 전체 스키마를 보여주는 `00_Schema.ttl`, 그리고 총 **7개 시트(5,434개 레코드)**를 변환한 **7개의 Turtle(`.ttl`) 파일**로 구성되며, 전체 트리플(Triple) 규모는 **총 27,760개**입니다. 

| 구분 | 대상 클래스 / 구문 | 개체·진술 수 | 트리플 수 | 주요 내용 |
| :--- | :--- | :---: | :---: | :--- |
| **인물** | `foaf:Person` (`mkl:P000001`~`P000513`) | 513건 | 5,814개 | 김기림 및 독서·비평 대상 국내외 문인·사상가 서지 정보 (ISNI, 생몰년, 원어명, 이칭, 주요 장르 등) |
| **개념체 문헌** | `mkl:DocumentWork` (`mkl:Document`) | 882건 | 5,017개 | 특정 판본으로 한정되지 않는 추상적 저작 단위 문헌 (제목, 원제, 국내/국외 구분, 장르, 최초 발표일 등) |
| **표현형 문헌** | `mkl:DocumentExpression` (`mkl:Document`) | 132건 | 975개 | 특정 언어·번역·판본 형태로 실현된 표현형 문헌 (번역문, 연재본 등) |
| **실물형 문헌** | `mkl:DocumentItem` (`mkl:Document`) | 461건 | 3,768개 | 국립중앙도서관 URI, 신문 지면, 잡지 호수 등 물리적·서지적 실체가 확정된 실물형 문헌 |
| **독서이력** | `rdf:reifies <<( S P O )>>` (`mkl:rei-000001`~`rei-001730`) | 1,730건 | 10,470개 | 독서(`read`), 비평(`criticize`), 번역(`translate`), 추천(`recommend`), 인용(`cite`), 언급(`referTo`) 진술 및 태도 점수·근거 문헌·추정 상태 메타데이터 |
| **문헌-인물 관계** | `mkl:Document` → `foaf:Person` | 1,281건 | 1,281개 | 문헌별 저자(`author` 1,214), 참여자(`participant` 36), 편자(`editor` 18), 역자(`translator` 10), 발행인(`publisher` 3) 기여 관계 |
| **문헌-문헌 관계** | `mkl:Document` → `mkl:Document` | 435건 | 435개 | 수록(`relation.hasPart` 357), 판본 계승(`relation.isVersionOf` 66), 구현(`isEmbodiedIn` 9), 번역(`isTranslationOf` 3) 관계 |
| **합계** | - | **5,434건** | **27,760개** | - |

  * **FRBR 기반 문헌 계층화:** 개념체(`mkl:DocumentWork`) – 표현형(`mkl:DocumentExpression`) – 실물형(`mkl:DocumentItem`)으로 문헌 개체를 구분하여 표현합니다.


## 2. 전체 데이터셋 구조 다이어그램
(추후 보충)

## 3. 네임스페이스 (Prefixes)

```
@prefix mkl:     <http://mkliterati.kr/> .
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:    <http://xmlns.com/foaf/0.1/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix nlon:    <http://lod.nl.go.kr/ontology/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>

```

## 4. 파일별 매핑 및 클래스·프로퍼티 명세

### 4.1. 인물 (`1. Person` → `foaf:Person`)

* **URI 패턴:** `mkl:P000001` \~ `mkl:P000513`

* **프로퍼티:**
  * `mkl:ISNI` (`IRI`): 인물의 국제표준이름식별자(ISNI)의 URL
  * `foaf:name` (`xsd:string`): 통용되는 이름 혹은 필명
  * `mkl:nameForeignCharacter` (`xsd:string`): 통용되는 이름 혹은 필명의 원어 표기 (한국인의 경우 한자 표기)
  * `mkl:realName` (`xsd:string`): 인물의 본명
  * `mkl:realNameForeignCharacter` (`xsd:string`): 본명의 원어 표기 (한국인의 경우 한자 표기)
  * `nlon:birthYear` / `mkl:deathYear` (`xsd:string`): 출생년도 / 사망년도 (기원전 연도는 `"B.C. 496"` 형식으로 통일)
  * `mkl:birthPlace` (`xsd:string`): 출생지 (한국인은 시/군 단위, 외국인은 출생국 기재)
  * `foaf:gender` (`xsd:string`): 성별 (`"남"`, `"여"`, 미상 `?`은 생략)
  * `dcterms:alternative` (`xsd:string`): 이칭. 통용되는 이름 외의 다른 필명 등
  * `mkl:genre` (`xsd:string`): 주요 장르. ISNI 직업 또는 백과사전 자료 참조 
  * `mkl:contributor.approver` (`xsd:string`): 해당 개체를 작성·검수한 작업자
  
### 4.2. 문헌 (`2-1` \~ `2-3` → `mkl:Document` 하위 클래스)

* **URI 패턴:** `mkl:D000001` \~ `mkl:D001475`

* **계층 구분:**
  * `mkl:DocumentWork` (개념체): 추상적 저작 단위 (`2-1. DocumentWork` 시트, 882건)
  * `mkl:DocumentExpression` (표현형): 번역, 판본, 연재 등 특정 텍스트 실현 형태 (`2-2. DocumentExpression` 시트, 132건)
  * `mkl:DocumentItem` (실물형): 국립중앙도서관 소장본, 신문·잡지 호수 등 물리적·서지적 실체가 있고 온라인에서 확인 가능한 단위 (`2-3. DocumentItem` 시트, 461건)
  
* **프로퍼티:**
  * `mkl:URI` (`IRI`): 원문 접근이 가능하거나(실물형의 경우) 문헌 정보를 확인할 수 있는 웹상의 URL
  * `dcterms:title` (`xsd:string`): 문헌의 제목(색인명). 외국 문헌의 경우 국내에서 통용되는 번역어를 우선 사용
  * `mkl:titleOriginal` (`xsd:string`): 문헌의 원제 (국내 문헌이라도 원표기가 현대 맞춤법과 다른 경우 기재)
  * `dcterms:language` (`xsd:string`): 국내 문헌과 국외 문헌을 구별하기 위한 속성 (`"국내"`, `"국외"`)
  * `mkl:genre` (`xsd:string`): 해당 문헌의 장르 (예: `"시"`, `"소설"`, `"평론"`, `"신문"`, `"잡지"` 등)
  * `mkl:dateIssued` (`xsd:string`): 해당 문헌의 발행일 (개념체 문헌은 최초 발표일, 구체적 판본이 확정된 경우 해당 판의 발행일 기재. 예: `"1939.10."`, `"1933"`)
  * `dcterms:type` (`xsd:string`): 단일 도서로 출간된 것인지 도서·정기간행물 내 수록된 기사(Article) 형태인지를 구별 (`"책"`, `"글"`)
  * `mkl:link` (`IRI` 또는 `xsd:string`): 원 자료가 아니더라도 텍스트를 열람할 수 있는 온라인 페이지 URL
  * `mkl:contributor.approver` (`xsd:string`): 해당 개체를 작성·검수한 작업자

### 4.3. 독서 및 수용 관계 (`3. ReadingRelation` → RDF 1.2 Reification)

* **Reifier URI 패턴:** `mkl:rei-000001` \~ `mkl:rei-001730`

* **술어(Object Property) 종류** (`Domain: foaf:Person`, `Range: mkl:Document`):
  * `mkl:read`: A가 B를 읽었다.
  * `mkl:criticize`: A가 B를 비평했다.
  * `mkl:translate`: A가 B를 번역했다.
  * `mkl:recommend`: A가 B를 추천했다.
  * `mkl:cite`: A가 B를 인용했다.
  * `mkl:referTo`: A가 B를 언급했다.
  
* **진술에 부가되는 메타데이터 프로퍼티:**
  * `mkl:attitude` (`xsd:integer`): 읽은 문헌에 대한 인물의 평가 태도 점수 (`1`: 매우 부정, `2`: 부정, `3`: 중립, `4`: 긍정, `5`: 매우 긍정, 판정 불가 시 `0`)
  * `mkl:source` (`IRI`, `Range: mkl:Document`): 해당 독서·수용 사실을 확인할 수 있는 근거 문헌
  * `mkl:contributor.presuming` (`IRI`, `Range: foaf:Person`): 작가가 해당 문헌을 읽었음을 판단할 수 있게 해 주는 다른 인물(판단내부저자)
  * `mkl:presumption` (`xsd:string`): 해당 사실에 대한 추정 정도 (`"Confirmed"`: 확실한 경우, `"Presumed"`: 추정되는 경우, `"Suspended"`: 근거가 적어 유보가 필요한 경우)
  * `mkl:presumptionsource` (`xsd:string`): 추정의 근거가 되는 원문 구절
  * `mkl:originaltext` (`xsd:string`): 특정 문헌을 인용한 경우, 그 대상 문헌의 원문 구절
  * `mkl:contributor.approver` (`xsd:string`): 해당 진술을 작성·검수한 작업자

#### 변환 예시 (RDF 1.2 기반)

```
mkl:rei-000001 rdf:reifies <<( mkl:P000359 mkl:read mkl:D000003 )>> ;
    mkl:attitude 5 ;
    mkl:source mkl:D000896 ;
    mkl:presumption "Confirmed" ;
    mkl:presumptionsource "그러기에자네는 그일흠을『모—팟쌍』의작푼에서 독창적(獨創的)으로빌어왓지어대까지든지 독창(獨創)이니까" .

```

### 4.4. 문헌–인물 기여 관계 (`4. Document_Person_Relation`)

문헌(`mkl:Document`)을 주어로, 인물(`foaf:Person`)을 목적어로 연결합니다.

* mkl:contributor.author: A의 저자는 B이다.

* mkl:contributor.editor: A의 편자는 B이다.

* mkl:contributor.translator: A의 역자는 B이다.

* mkl:contributor.publisher: A의 발행인은 B이다.

* mkl:contributor.participant: A의 참여자는 B이다. (좌담회 등의 참석자)

### 4.5. 문헌–문헌 계층·파생 관계 (`5. Document_Document_Relation`)

문헌(`mkl:Document`) 간의 구조적 관계를 표현합니다.

* mkl:hasPart (Domain: mkl:Document, Range: mkl:Document): A는 그 하위에 B를 포함한다. (단행본·잡지·신문 → 수록 글)

* mkl:isVersionOf (Domain: mkl:Document, Range: mkl:Document): A는 B라는 선행 버전을 가진다.

* mkl:isTranslationOf (Domain: mkl:Document, Range: mkl:Document): A는 B의 번역된 문헌이다.

* mkl:isRealizedThrough (Domain: mkl:DocumentWork, Range: mkl:DocumentExpression): A는 B에 의해 실현된다.

* mkl:isEmbodiedIn (Domain: mkl:DocumentExpression, Range: mkl:DocumentItem): A는 B로 구현된다.
