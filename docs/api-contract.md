# API Contract

FE와 BE가 공유하는 API 스펙. 변경 시 이 문서를 먼저 수정한다.

## 공통
- Base URL: dev `http://localhost:8000` (FE 는 `VITE_API_URL` 로 지정)
- 인증: **세션 쿠키** (`session`, HttpOnly). `POST /auth/login` 이 발급하고 BE 만 읽는다 — FE 는 저장하지 않고 `credentials: 'include'` 로 보낸다.
  - 로그인 유지(`remember: true`): 쿠키 7일, **로그인이 필요한 요청마다 7일로 다시 연장** (슬라이딩).
  - 로그인 유지 안 함(`remember: false`): 브라우저 세션 쿠키 (브라우저를 닫으면 사라짐). 서버 쪽 유효기간은 똑같이 7일 슬라이딩.
  - production: `SameSite=None; Secure` (FE·BE 도메인이 다르므로 HTTPS 필수). dev: `SameSite=Lax`.
  - 요청마다 DB 에서 사용자를 다시 읽는다 → **비활성화·역할 변경·비밀번호 변경이 다음 요청부터 바로 반영**된다 (비활성화·비밀번호 변경 시 기존 세션은 401).
- 인증 (자동화용): **API 키** — 헤더 `X-API-Key: agc_...`. 리서처 skill 같은 프로그램이 쓴다. 쿠키·세션을 만들지 않는다.
  - 키는 사용자 1명에 묶인다 (보통 리서처 전용 `member` 계정). 그 사용자가 비활성화되면 키도 바로 401.
  - **키로 쓸 수 있는 것은 `로그인` · `research` 권한 엔드포인트뿐**이다. 그 밖(`account_view`, `user_manage` 등)은 사용자 역할과 상관없이 403 — 키가 새도 회사 계정 비밀번호·사용자 관리에는 닿지 않는다.
  - 발급·목록·폐기는 API 가 아니라 **BE PC 에서 스크립트로만** 한다 (`python -m scripts.api_key`, BE `DESIGN.md` §5). 키 원문은 발급할 때 한 번만 보이고, DB 에는 해시만 남는다.
  - 키가 틀렸거나 폐기됐으면 401.
- 삭제는 **소프트 삭제**다 — DB 에서 지우지 않고 `deleted_at` 을 채운다. 삭제된 것은 목록·상세·검색에 나오지 않고(상세는 404), 코드(`PR-`·`RS-`)는 다시 쓰지 않는다. 되살리기 API 는 없다 (DB 에는 남아 있음).
- 권한: 각 엔드포인트의 **권한** 줄. `없음` = 누구나, `로그인` = 로그인만, 그 밖은 필요한 Feature.
  | Role | 이름 | Feature |
  |---|---|---|
  | `admin` | 관리자 | `research`, `account_view`, `account_edit`, `user_manage`, `detail_review` |
  | `member` | 직원 | `research`, `account_view`, `detail_review` |

  Feature 문자열은 FE `constants/permissions.js` · BE `core/permissions.py` 와 같아야 한다.
- 형식: 요청·응답 모두 JSON. 성공 응답은 `{"status": "success", ...}`.
- 에러 형식: `{"detail": "한국어 메시지"}`
  | 코드 | 언제 |
  |---|---|
  | 400 | 로그인 실패 (아이디·비밀번호 틀림) · 규칙 위반 (자기 자신 비활성화 등) |
  | 401 | 로그인 안 됨 · 세션 만료 · 계정이 비활성화됨 · 비밀번호가 바뀜 |
  | 403 | 로그인은 됐지만 권한(Feature) 없음 · 비활성 계정으로 로그인 시도 |
  | 404 | 대상이 없음 |
  | 409 | 코드 발급 충돌이 재시도로도 풀리지 않음 · 하루 발급 한도(FFFF) 초과 · 이미 있는 아이디 |
  | 422 | 입력 검증 실패 — `detail` 이 `[{loc, msg, type}]` 배열 (FastAPI 기본) |
  | 500 | 서버 오류 (내부 메시지는 노출하지 않음) |
- 날짜: `survey_date` 는 `YYYY-MM-DD`. `created_at`·`updated_at` 은 UTC ISO 8601 (FE 에서 KST 로 표시).
- 위안 가격(`price_cny`)은 소수 오차를 막으려고 **문자열**로 주고받는다 (예: `"39.90"`). 요청에는 숫자도 받는다.
- 원화 가격(`*_min_price`)은 정수.
- 목록 조회 공통 쿼리: `page` (기본 1), `size` (기본 20, 최대 100). 응답에 `total` 포함.
- **코드는 BE 가 발급한다** — 요청에 `code` 를 보내도 무시된다.
  | 코드 | 형식 | 날짜 기준 | 예 |
  |---|---|---|---|
  | 제품 코드 | `PR-YYMMDD-XXXX` | 제품 추가일 (KST) | `PR-261018-0001` |
  | 조사 코드번호 | `RS-YYMMDD-XXXX` | 조사일 (`survey_date`) | `RS-261018-000A` |

  `XXXX` = 그 날짜의 순번, 16진수 대문자 4자리 (`0001` ~ `FFFF`, 하루 최대 65,535건).
  입력 화면에서는 `next-code` 로 미리 보여주되, **실제 코드는 등록 응답의 `code`** 를 쓴다 (그 사이 다른 등록이 있으면 달라진다).

---

## 엔드포인트

### GET /health
서버 + DB 연결 확인.
- 권한: 없음
- Response 200: `{"status": "success", "db": "ok"}`
- Response 503: DB 연결 실패

---

### POST /products — 제품 등록
- 권한: `research`
- Request
  ```json
  {
    "photo_url": "https://...jpg",
    "title_cn": "无线蓝牙耳机",
    "title_ko": "무선 블루투스 이어폰"
  }
  ```
  | 필드 | 필수 | 규칙 |
  |---|---|---|
  | `photo_url` | | `http(s)://` 주소 또는 `POST /uploads/photos` 가 준 `/files/...` 경로, 1000자 이하 |
  | `title_cn` | ✅ | 1~300자 |
  | `title_ko` | | 300자 이하 |
  | `photo_hover_url` | | 대표이미지(전환용) — 자사몰 상품 카드에 마우스를 올리면 바뀌는 두 번째 연출컷. 규칙은 `photo_url` 과 같음 (2026-10-27) |
  | `photos` | | 추가 사진(갤러리) 주소 목록 — 각 주소는 `photo_url` 과 같은 규칙, 같은 주소는 한 번, 최대 10장. 대표 사진(`photo_url`)은 넣지 않는다 (2026-10-25) |
  | `manufacturer` | | 제조사(공장 법인명), 300자 이하 (2026-10-27) |
  | `ingredients` | | 원재료, 5000자 이하. 맛마다 다르면 줄마다 `맛: 원재료` (2026-10-27) |
  | `allergens` | | 알레르기 유발 성분 (예: `우유, 대두`), 300자 이하 (2026-10-27) |
  | `shelf_life` | | 소비기한 (예: `12개월`), 100자 이하 (2026-10-27) |
  | `storage` | | 보관 방법, 300자 이하 (2026-10-27) |
  | `category` | | 대분류 `beverage`(음료, 따서 바로 마시는 완제품) · `tea`(차, 우려 마시는 찻잎·티백). 안 보내면 `beverage` (2026-10-29) |
  | `subcategory` | | 소분류 — 대분류마다 정해진 값 (`GET /products/categories`). 보낼 때는 `category` 와 같이 |
  | `tea_form` | | 차 형태 — `tea` 만: `leaf` 찻잎 · `bag` 티백 · `coldbrew` 냉침 티백 · `powder` 가루 |
  | `source_country` | | 구매 국가 `CN` · `US` · `JP` (`GET /products/sources`). 안 보내면 `CN`. 허용 값 밖이면 422 (2026-12-13) |
  | `source_platform` | | 구매 플랫폼 `taobao` · `amazon` · `rakuten` · `other`. 안 보내면 `taobao`. 허용 값 밖이면 422 (2026-12-13) |
  - 제품 정보 5개는 리서치 때 함께 찾아 넣는다. 상세페이지 초안(`build_template`)이 이 값으로 '제품 정보' 표를 채우고, 빈 값만 `[[...]]` 확인 표시로 남는다.
- Response 200: `{"status": "success", "product": Product}`
- Response 409: 코드 발급 충돌 (드묾 — 다시 시도)

### GET /products/next-code — 다음 제품 코드 미리보기
- 권한: 로그인
- Response 200: `{"status": "success", "code": "PR-261018-0001"}`

### GET /products/categories — 분류 코드와 이름 (2026-10-29)
- 권한: 로그인
- Response 200: `{"status": "success", "categories": {"beverage": {"label": "음료", "sub": {"soda": "탄산", …}}, "tea": {"label": "차", "sub": {…}, "forms": {"leaf": "찻잎", …}}}}`. 원본은 BE `utils/category.py` — 자사몰 메뉴도 이 값을 쓴다
- 음료 소분류: `soda` 탄산 · `juice` 주스 · `tea` 차음료 · `milktea` 밀크티 · `coffee` 커피 · `milk` 우유·두유 · `functional` 이온·기능성 · `traditional` 전통음료
- 차 소분류: `green` 녹차 · `black` 홍차 · `oolong` 우롱·암차 · `white` 백차 · `puer` 보이·흑차 · `flower` 꽃차 · `blend` 블렌드·과일차
- 경계: 탄산 차·요구르트맛 탄산 = `soda`, 과즙차 = `tea`, 코코넛워터 = `functional`, 코코넛밀크·유산균 음료 = `milk`, 꿀레몬수·식초 음료·옥수수 주스 = `juice`, 쏸메이탕·녹두탕·크바스 = `traditional`

### GET /products/sources — 구매 국가·플랫폼 코드와 이름 (2026-12-13)
- 권한: 로그인
- Response 200: `{"status": "success", "countries": {"CN": "중국", "US": "미국", "JP": "일본"}, "platforms": {"taobao": "타오바오", "amazon": "아마존", "rakuten": "라쿠텐", "other": "기타"}}`
- 값 목록 정본: BE `core/source_config.py`. 구매 흐름·배송비·가격 계산은 아직 이 값을 보지 않는다 (후속 작업)

### GET /products — 제품 목록
- 권한: 로그인
- Query: `q` (제품 코드·중국어 제목·한국어 제목 부분 검색), `page`, `size`, `category`, `subcategory` (`none` = 소분류 안 정한 것), `source_country`, `source_platform` (2026-12-13)
- 정렬: 최근 추가 순
- Response 200: `{"status": "success", "items": [Product + "survey_count" + "latest_survey" + "priced_platforms"], "total": 12, "page": 1, "size": 20}`
  - `latest_survey`: 최근 가격 조사 요약 `{"id", "code", "survey_date", "option_count", "min_price_cny": "39.90"}` · 조사가 없으면 `null`
  - `priced_platforms`: 판매가를 저장한 판매처 키 목록 (예: `["coupang", "naver"]`). 모든 판매처가 들어 있으면 "가격 책정 완료" (2026-10-20 추가)

### GET /products/{product_id} — 제품 상세
- 권한: 로그인
- Response 200: `{"status": "success", "product": Product, "price_surveys": [PriceSurveySummary]}` (조사일 최근 순)
- Response 404 (없거나 삭제됨)

### PATCH /products/{product_id} — 제품 수정
보낸 필드만 바꾼다. 코드·추가일은 바꿀 수 없다.
- 권한: `research`
- Request: `{"title_ko": "무선 이어폰"}` · `{"photo_url": "/files/..."}` (섞어도 됨)
  | 필드 | 규칙 |
  |---|---|
  | `title_cn` | 1~300자. `null`·빈 값 불가 |
  | `title_ko` | 300자 이하. `null` 이면 지움 |
  | `photo_url` | POST 와 같음. `null` 이면 지움 |
  | `photo_hover_url` | POST 와 같음. `null` 이면 지움 |
  | `photos` | POST 와 같음. 보내면 목록 전체를 바꾼다 (순서 그대로). `[]` 이면 비움 |
  | `manufacturer` · `ingredients` · `allergens` · `shelf_life` · `storage` | POST 와 같음. `null`·빈 값이면 지움 |
  | `category` · `subcategory` · `tea_form` | POST 와 같음. `subcategory` 만 보내면 400 (`category` 와 같이) |
  | `source_country` · `source_platform` | POST 와 같음. `null` 불가 (2026-12-13) |
- Response 200: `{"status": "success", "product": Product}`
- Response 400: 바꿀 필드가 없음 · 404 (없거나 삭제됨)

### DELETE /products/{product_id} — 제품 삭제 (소프트)
- 권한: `research`
- 그 제품의 가격 조사도 함께 목록에서 사라진다 (조사 자체는 그대로 DB 에 남음). 삭제된 제품 코드로는 가격 조사를 등록할 수 없다 (404).
- Response 200: `{"status": "success"}`
- Response 404 (없거나 이미 삭제됨)

**Product**
```json
{
  "id": 1, "code": "PR-261018-0001", "photo_url": null, "photo_hover_url": null, "photos": [],
  "title_cn": "无线蓝牙耳机", "title_ko": "무선 블루투스 이어폰",
  "manufacturer": null, "ingredients": null, "allergens": null, "shelf_life": null, "storage": null,
  "created_at": "2026-10-18T13:00:00+00:00", "updated_at": "2026-10-18T13:00:00+00:00"
}
```
`created_at` = 제품 코드 추가일.

---

### POST /price-surveys — 가격 조사 등록
조사 1건과 옵션 목록을 한 번에 저장한다 (전부 성공 또는 전부 실패).
- 권한: `research`
- Request
  ```json
  {
    "product_code": "PR-261018-0001",
    "survey_date": "2026-10-18",
    "photo_url": "https://...jpg",
    "taobao_url": "https://item.taobao.com/item.htm?id=...",
    "coupang_min_price": 19900,
    "coupang_url": "https://www.coupang.com/vp/products/...",
    "naver_min_price": null,
    "naver_url": null,
    "options": [
      {"option1": "검정", "option2": "L", "price_cny": "39.90", "photo_url": "/files/photos/..."},
      {"option1": "흰색", "option2": null, "price_cny": 42}
    ]
  }
  ```
  | 필드 | 필수 | 규칙 |
  |---|---|---|
  | `product_code` | ✅ | 등록된 제품 코드 (없으면 404) |
  | `survey_date` | ✅ | `YYYY-MM-DD` |
  | `photo_url` | | `http(s)://` 또는 `/files/...` (보통 연결된 제품 사진) |
  | `taobao_url` | ✅ | `http(s)://` |
  | `coupang_min_price` / `naver_min_price` | | 0 이상 정수 (원) |
  | `coupang_url` / `naver_url` | | `http(s)://` |
  | `options` | ✅ | 1개 이상, 같은 (옵션1, 옵션2) 조합 중복 불가 |
  | `options[].option1` | ✅ | 1~200자 |
  | `options[].option2` | | 200자 이하 |
  | `options[].price_cny` | ✅ (미국 제품 제외) | 0 초과, 소수 둘째 자리까지. 제품 `source_country` 가 `US` 면 안 보내도 됨 (0 으로 저장) |
  | `options[].price_usd` | 미국 제품 ✅ | 달러 상품가, 0 초과, 소수 둘째 자리까지 (2026-12-13, migration 70). 응답 옵션 · 요약(`min_price_usd` · `max_price_usd`)에도 문자열로 나온다 |
  | `options[].ship_usd` | | 아마존이 보여 주는 한국행 배송비 (달러, 상품 1개 기준), 0 이상. 비우면 null |
  | `options[].photo_url` | | 옵션별 사진 (예: 맛별 사진). 규칙은 `photo_url` 과 같음 |
  | `options[].barcode` | | 바코드(GTIN). 공백·하이픈을 지운 뒤 숫자 8~14자리만 (중국 상품은 보통 69로 시작하는 13자리). 모르면 비운다 — 임의 번호 금지. 쿠팡 공식 브랜드 상품 등록에 필요 (2026-10-27) |
- Response 200: `{"status": "success", "price_survey": PriceSurvey}`
- Response 404: 제품 코드 없음(삭제된 제품 포함) · 409: 코드 발급 충돌 (드묾 — 다시 시도)

### GET /price-surveys/next-code — 다음 조사 코드번호 미리보기
- 권한: 로그인
- Query: `survey_date` (필수, `YYYY-MM-DD`)
- Response 200: `{"status": "success", "code": "RS-261018-0001"}`

### GET /price-surveys — 가격 조사 목록
- 권한: 로그인
- Query: `product_code` (해당 제품만), `page`, `size`
- 정렬: 조사일 최근 순
- Response 200: `{"status": "success", "items": [PriceSurveySummary], "total": 3, "page": 1, "size": 20}`

### GET /price-surveys/{survey_id} — 가격 조사 상세
- 권한: 로그인
- Response 200: `{"status": "success", "price_survey": PriceSurvey}`
- Response 404 (없거나 삭제됨, 제품이 삭제된 경우 포함)

### PATCH /price-surveys/{survey_id} — 가격 조사 수정
보낸 필드만 바꾼다. `options` 를 보내면 **이 조사의 옵션 목록을 그 내용으로 맞춘다** — 같은 (옵션1, 옵션2)(공백·대소문자 무시)는 옵션 `id` 를 **그대로** 두고 가격·표기만 고친다 (2026-11-18 옵션 구조 정규화).
조사 코드번호가 조사일 기준이라 `survey_date` 와 `product_code` 는 바꿀 수 없다 → 잘못 넣었으면 삭제 후 다시 등록.
- 권한: `research`
- Request: `{"coupang_min_price": 18900}` · `{"options": [...]}` (섞어도 됨)
  | 필드 | 규칙 |
  |---|---|
  | `taobao_url` | POST 와 같음. `null`·빈 값 불가 |
  | `photo_url` · `coupang_min_price` · `coupang_url` · `naver_min_price` · `naver_url` | POST 와 같음. `null` 이면 지움 |
  | `options` | POST 와 같음 (1개 이상, 중복 불가) |
- Response 200: `{"status": "success", "price_survey": PriceSurvey}`
- Response 400: 바꿀 필드가 없음 · 404 (없거나 삭제됨)
- `options` 에서 **빠진 옵션만** 지운다 (소프트 삭제 + 그 옵션 판매가 삭제). 빠진 옵션을 살아 있는 마켓 등록(`items[].option_id`)이 쓰면 **409** — 이름을 바꾸려던 거라면 아래 옵션 단건 수정을 쓴다. 새 조합만 새 `id` 를 받는다.
- (예전 2026-10-25 사고: 옵션 전체를 지우고 새 id 로 만들던 때 판매가 5개 제품이 지워졌다 — 2026-11-18 부터 id 를 다시 만들지 않는다.)

### PATCH /price-surveys/{survey_id}/options/{option_id} — 옵션 1개 제자리 수정
옵션 `id` 와 `price_cny` 는 그대로 두고 이름·사진만 바꾼다 → 저장된 판매가와 마켓 등록 연결이 유지된다. (2026-10-26)
- 권한: `research`
- Request: `{"option1": "서머블랙 포도"}` · `{"option2": "125g×6팩"}` · `{"photo_url": "/files/..."}` (보낸 필드만)
  | 필드 | 규칙 |
  |---|---|
  | `option1` | 1~200자, 비울 수 없음 |
  | `option2` | 200자 이하, `null` 이면 지움 |
  | `photo_url` | POST 의 `photo_url` 과 같음 |
  | `barcode` | POST 의 `options[].barcode` 와 같음. `null`·빈 값이면 지움 (2026-10-27) |
  | `unit_amount` · `unit` · `unit_count` · `count_word` · `pack_count` · `total_count` · `spec_note` | 규격 구조 칸 (2026-11-22). unit = g·kg·ml·L, 개수는 1 이상. 하나라도 보내면 `spec_source='manual'`, `spec_checked=true` 로 저장 (total_count 를 안 보내면 unit_count × pack_count) |
  | `spec_checked` | 사람이 확인함 표시만 바꿈 |
  | `spec_source` | `"auto"` 를 보내면 option2 로 다시 자동 해석 (`utils/option_spec.py`) |
  | (`price_cny` 등 다른 필드) | 무시 — 가격 변경은 판매가 재계산이 필요해서 여기서 받지 않음 |
- Response 200: `{"status": "success", "price_survey": PriceSurvey}`
- Response 400 (바꿀 필드 없음) · 404 (조사 또는 그 조사의 옵션이 아님) · 409 (같은 (옵션1, 옵션2) 조합이 이미 있음)
- option2 의 용량 표기를 바꾸면 규격 구조 칸이 다시 자동 해석되고(spec_source 가 manual 이면 그대로) 배송비 용량(unit_amount × total_count, 비었으면 `utils/volume.py` 글자 해석, g = ml)도 따라 바뀜다.
- 조사 상세의 `options[]` 에는 위 구조 칸과 `spec_checked` · `spec_source` 가 함께 온다 (unit_amount 는 문자열 `"2.8"`).

### DELETE /price-surveys/{survey_id}/options/{option_id} — 옵션 1개 삭제 (2026-10-30)
중복 옵션 정리용. **소프트 삭제** (2026-11-18) — 옵션 `id` 는 남아 옛 주문 SKU 를 계속 찾고, 같은 이름으로 다시 넣으면 그 `id` 가 살아난다. 다른 옵션의 `id`·판매가는 그대로. 지운 옵션의 판매가(OptionPrice)는 함께 지워지고 대표 옵션 지정(base_option)은 비워지며 묶음 채택도 풀린다.
- 권한: `research`
- Response 200: `{"status": "success", "price_survey": PriceSurvey}`
- Response 404 (조사 또는 그 조사의 옵션이 아님) · 409 (마지막 옵션 · 살아 있는 마켓 등록 `items[].option_id` 가 이 옵션을 씀 — 먼저 마켓에서 내리고 등록 기록을 지운다)

### DELETE /price-surveys/{survey_id} — 가격 조사 삭제 (소프트)
옵션(`id`)·판매가는 그대로. 현재 원가(`options[].price_cny`)만 남은 조사 중 최근 조사 값으로 다시 맞춘다 (2026-11-18).
- 권한: `research`
- Response 200: `{"status": "success"}`
- Response 404 (없거나 이미 삭제됨)

**PriceSurvey**
```json
{
  "id": 1, "code": "RS-261018-0001", "survey_date": "2026-10-18",
  "product": {"id": 1, "code": "PR-261018-0001", "title_ko": "무선 블루투스 이어폰"},
  "photo_url": null, "taobao_url": "https://item.taobao.com/...",
  "coupang_min_price": 19900, "coupang_url": "https://...",
  "naver_min_price": null, "naver_url": null,
  "option_count": 2,
  "options": [
    {"id": 1, "option1": "검정", "option2": "L", "price_cny": "39.90", "photo_url": "/files/photos/...", "barcode": "6901234567892"},
    {"id": 2, "option1": "흰색", "option2": null, "price_cny": "42.00", "photo_url": null, "barcode": null}
  ],
  "created_at": "...", "updated_at": "..."
}
```
**PriceSurveySummary** = PriceSurvey 에서 `options` 를 빼고 `min_price_cny` · `max_price_cny` · `min_price_usd` · `max_price_usd` (문자열)를 넣은 것.

미국 제품(`source_country = US`)은 옵션마다 `price_usd` 가 필수(없으면 400)이고 `price_cny` 는 0 으로 저장된다. 위안 제품은 `price_cny` 가 필수(없으면 400). `price_usd` · `ship_usd` 도 위안 가격처럼 최근 조사 값이 옵션의 현재 원가가 된다. PATCH `/price-surveys/{id}` 의 `options[]` 도 같은 칸을 받는다. 쿠팡·네이버 가격 책정 저장(PUT `/products/{id}/pricing/{coupang|naver}`)은 미국 제품이면 400 (미지원).
`option_count` = 옵션 총 종류 (옵션 행 수로 계산).

---

### POST /uploads/photos — 사진 업로드
제품 등록 전에 먼저 올리고, 받은 `url` 을 `photo_url` 로 보낸다.
- 권한: `research`
- Request: `multipart/form-data`, 필드 `file`
  | 규칙 | |
  |---|---|
  | 형식 | JPG · PNG · WEBP · GIF (확장자가 아니라 파일 내용으로 판단) |
  | 크기 | 10MB 이하 |
- Response 200: `{"status": "success", "url": "/files/photos/2026/10/3a66e2fb….png", "size": 69}`
- Response 413: 10MB 초과 · 415: 이미지가 아님

### POST /uploads/photos/from-url — 사진 주소로 저장
인터넷 사진 주소를 주면 **BE 가 직접 받아서** 업로드와 똑같이 저장한다. 외부 주소를 그대로 `photo_url` 로 쓰면 원본이 지워지거나 막혔을 때 사진이 사라지므로, 리서치 사진은 이걸로 저장해서 쓴다.
- 권한: `research`
- Request: `{"url": "https://img.alicdn.com/...jpg"}`
  | 규칙 | |
  |---|---|
  | 주소 | `http(s)://`, 2000자 이하. **사설·내부 주소(127.x, 10.x, 192.168.x, 169.254.x 등)는 거부** — 서버 내부를 들여다보는 요청 차단 |
  | 리다이렉트 | 최대 3번, 옮겨 간 주소도 같은 규칙으로 검사 |
  | 시간 | 15초 안에 다 받아야 함 |
  | 형식·크기 | `POST /uploads/photos` 와 같음 (내용으로 판단, 10MB 이하) |
- Response 200: `{"status": "success", "url": "/files/photos/2026/10/….jpg", "size": 48213, "source_url": "https://img.alicdn.com/...jpg"}`
- Response 400: 주소 형식이 틀림 · 내부 주소 · 413: 10MB 초과 · 415: 이미지가 아님 · 502: 원본 서버에서 받지 못함 (응답 오류·시간 초과)

### GET /files/{path} — 올린 사진 보기
- 권한: 없음
- 위 `url` 그대로 요청하면 사진 파일이 내려온다 (인증 없음).
- **`url` 은 `/files/...` 상대 경로다.** FE 는 API 주소를 앞에 붙여 띄운다 (`api/client.js` 의 `fileUrl()`).
- 저장 위치: BE 를 돌리는 PC 의 `BE/uploads/` (백업 대상).

---

### POST /auth/login — 로그인
- 권한: 없음
- Request: `{"username": "admin", "password": "********", "remember": true}`
  | 필드 | 필수 | 규칙 |
  |---|---|---|
  | `username` | ✅ | 앞뒤 공백 제거 |
  | `password` | ✅ | |
  | `remember` | | 기본 `false`. `true` = 로그인 유지 (7일 슬라이딩) |
- Response 200: `{"status": "success", "user": AuthUser}` + `Set-Cookie: session=...`
- Response 400: 아이디나 비밀번호가 맞지 않음 (어느 쪽이 틀렸는지 알려주지 않는다)
  — 401 이 아닌 이유: FE `client.js` 는 401 을 받으면 로그인 화면으로 보내고 메시지를 덮어쓴다.
- Response 403: 비활성 계정 (비밀번호가 맞을 때만 알려준다)

### POST /auth/logout — 로그아웃
- 권한: 없음 (로그인 안 된 상태로 불러도 200)
- Response 200: `{"status": "success"}` — 세션 쿠키 삭제

### GET /auth/check — 로그인 확인
- 권한: 없음
- Response 200: `{"status": "success", "user": AuthUser}` (remember 세션이면 쿠키 연장)
- Response 401: 로그인 안 됨 · 세션 만료 · 비활성화됨

**AuthUser**
```json
{"id": 1, "username": "admin", "name": "관리자", "role": "admin"}
```

---

### GET /users — 사용자 목록
- 권한: `user_manage`
- 정렬: 먼저 만든 순
- Response 200: `{"status": "success", "items": [User]}`

### POST /users — 사용자 추가
- 권한: `user_manage`
- Request: `{"username": "kim", "name": "김직원", "password": "********", "role": "member"}`
  | 필드 | 필수 | 규칙 |
  |---|---|---|
  | `username` | ✅ | 3~50자, 영문·숫자·`_`·`.`·`-`. 대소문자 구분 없이 저장 (소문자로 바꿈) |
  | `name` | ✅ | 1~50자 |
  | `password` | ✅ | 8자 이상, UTF-8 72바이트 이하 (bcrypt 한계 — 영문이면 72자) |
  | `role` | ✅ | `admin` · `member` |
- Response 200: `{"status": "success", "user": User}`
- Response 409: 이미 있는 아이디

### PATCH /users/{user_id} — 사용자 수정
보낸 필드만 바꾼다.
- 권한: `user_manage`
- Request: `{"active": false}` · `{"role": "admin"}` · `{"password": "********"}` (섞어도 됨)
  | 필드 | 규칙 |
  |---|---|
  | `active` | `false` = 사용 중지 → 그 사용자의 세션은 다음 요청부터 401 |
  | `role` | `admin` · `member` |
  | `password` | 규칙은 POST 와 같음. 바꾸면 그 사용자의 기존 세션은 모두 401 (다시 로그인) |
- Response 200: `{"status": "success", "user": User}`
- Response 400: 자기 자신을 비활성화하거나 자기 역할을 바꾸려 함 · 마지막 활성 관리자를 비활성화하거나 직원으로 바꾸려 함 · 바꿀 필드가 없음
- Response 404

**User**
```json
{
  "id": 2, "username": "kim", "name": "김직원", "role": "member", "active": true,
  "created_at": "2026-10-18T13:00:00+00:00", "updated_at": "2026-10-18T13:00:00+00:00"
}
```

---

### 회사 정보 (회사 계정 · API 키 · 기본 정보) → HQ 로 옮김 (2026-10-30)
`/company-accounts` · `/api-credentials` · `/company-info` 는 **없어졌다** (404). 정본은 **HQ** (화면 https://eido-hq.vercel.app, 설명서 `C:\Users\iwill\HQ\docs\svc-api.md`).
- 사람은 HQ 화면에서 보고 고친다 (HQ 로그인 따로). AGC FE `/accounts/…` 는 HQ 안내 화면.
- AGC BE 는 HQ `/svc` 를 서버끼리만 부른다 (`.env` `HQ_URL` · `HQ_SERVICE_KEY`, `services/hq_client.py`)
  - 마켓·통관 키: `GET /api-credentials/by-code/{code}/values` — code `naver_commerce` · `coupang_openapi` · `unipass` (label 은 옛 AGC 와 같음)
  - 상세페이지 S6 등록번호: `GET /company-info/by-link/food_agency_reg_no`
  - 메모리 10분 보관, HQ 실패 시 마지막 값으로 계속 (5분 주문 수집이 멈추지 않게). 디스크·DB 사본 없음

### GET /company-reminders — 홈 할 일용 만료·재인증 날짜 (2026-10-30)
- 권한: 로그인
- HQ 목록(AGC 에 공유된 것)에서 날짜만 — 비밀값·값·파일 없음
- Response 200:
```json
{"status": "success", "hq_url": "https://eido-hq.vercel.app", "ok": true,
 "api_credentials": [{"id": 1, "service": "네이버 커머스API", "expires_on": null, "reauth_from": "2027-02-27", "reauth_to": "2027-03-12"}],
 "company_info": [{"id": 6, "category": "서류", "name": "국세 납세증명서", "expires_on": "2026-10-25", "remind": false}]}
```
- `ok: false` = HQ 에 못 닿음 (마지막 값도 없으면 빈 목록)

---
### 출고지·반품지 주소록 (`/shipping-addresses`) — 2026-10-22
실제 장소 1곳 = 1행. 마켓(네이버·쿠팡) 주소록에서 받은 번호를 `market_codes` 에 묶는다. **상품 등록은 기본 출고지·기본 반품지의 마켓 번호를 쓴다.** 구매대행은 출고지가 해외(배대지)여야 한다 — 쿠팡 '구매대행' 배송, 네이버 해외직구 표시 · 개인통관고유부호 입력창 모두 해외 출고지 기준. 권한: 보기 `research`, 추가·수정·삭제 `account_edit`.

| Method | Path | 설명 |
|---|---|---|
| GET | `/shipping-addresses` | 목록 (기본 출고지 → 기본 반품지 → 나머지). `{"items": [ShippingAddress], "couriers": [Courier]}` |
| POST | `/shipping-addresses` | 추가. `{"address": ShippingAddress}` |
| GET | `/shipping-addresses/{id}` | 한 건 · 404 |
| PATCH | `/shipping-addresses/{id}` | 수정 — 보낸 필드만. 합친 결과를 다시 검사 (422). 400 바꿀 것 없음 · 404 |
| DELETE | `/shipping-addresses/{id}` | 삭제 (소프트, 기본값도 풀림) · 404 |

**ShippingAddress**
```json
{
  "id": 3, "name": "집운 웨이하이 배대지", "country": "CN", "overseas": true,
  "zip_code": "264205", "address": "山东省 威海市 …", "address_detail": "韩国海运集运", "phone": "+86…",
  "uses": ["outbound"], "defaults": ["outbound"],
  "market_codes": [{"market": "쿠팡", "use": "outbound", "code": "25556899", "name": "타오바오 공식 해운 집운 웨이하이"}],
  "route": {
    "forwarder": "차이냐오(菜鸟)", "transport": "sea", "port": null, "courier": "CJGLS",
    "tracking_when": "웨이하이 출고·선적 후", "customs_ref": "H B/L — 집운 物流 상세", "confirmed": false, "note": null,
    "transport_label": "해운", "courier_name": "CJ대한통운", "courier_codes": {"쿠팡": "CJGLS", "네이버": "CJGLS"}
  },
  "memo": null, "created_at": "...", "updated_at": "..."
}
```
**Courier** `{"key": "LOTTE", "name": "롯데택배", "codes": {"쿠팡": "HYUNDAI", "네이버": "HYUNDAI"}}` — BE `core/shipping_config.COURIERS` 가 원천.
| 필드 | 필수 | 규칙 |
|---|---|---|
| `name` · `address` | ✅ | 100자 · 300자 |
| `country` | | 2글자 국가 코드 (기본 `KR`). `KR` 이 아니면 `overseas: true` |
| `uses` | ✅ | `outbound`(출고지) · `return`(반품지) 1개 이상 |
| `defaults` | | `uses` 의 부분집합. **용도마다 기본은 1곳** — 저장하면 다른 주소의 같은 기본값이 풀린다 |
| `market_codes` | | 최대 20개. `market` 자유 입력, `use` 는 `uses` 안에서, 같은 `market`+`use` 중복 불가 |
| `zip_code` · `address_detail` · `phone` · `memo` | | 비우면 `null` |
| `route` | | 배송 경로 (해외 출고지 → 해운/항공 → 통관 → 국내 택배). `null` = 없음/지움. 아래 표 |

**route** (2026-10-24) — 마켓 발송처리(송장 업로드)는 **국내 택배사 + 국내 송장번호**. 주문 발송처리는 `route.courier_codes[마켓]` 을 택배사 코드로 쓴다.
| 필드 | 규칙 |
|---|---|
| `forwarder` | 국제 물류사 (집운 업체) 100자 |
| `transport` | `sea`(해운, 기본) · `air`(항공) |
| `port` | 입항 항구 50자 |
| `courier` | 국내 택배사 — `couriers[].key` 중 하나 (아니면 422). 응답에 `courier_name` · `courier_codes`(마켓별 택배사 코드) 가 붙는다 |
| `tracking_when` | 국내 송장번호가 나오는 시점 200자 |
| `customs_ref` | UNI-PASS 통관 조회 번호(H B/L 등)와 확인 위치 200자 |
| `confirmed` | 배대지에 확인했는지 (기본 false — FE 점검에서 경고) |
| `note` | 2000자 |
- 응답 전용: `transport_label` · `courier_name` · `courier_codes` (요청에 보내도 무시).
- PATCH 로 `uses` 를 줄이면(그리고 `defaults` · `market_codes` 를 안 보내면) 빠진 용도의 기본값·마켓 번호도 같이 빠진다.
- **FE 는 주소 하나만 쓴다** (구매대행은 출고지·반품지 모두 배대지): 기본 출고지 주소를 골라 `uses`·`defaults` 를 둘 다로 저장한다. BE 는 여러 주소를 받을 수 있게 그대로 둔다.
- 점검(해외 주소인지, 마켓별 출고지·반품지 번호가 있는지)은 FE `utils/shippingAddress.addressChecks`.
- 마켓 주소록 직접 변경: 네이버 커머스API 는 주소록 조회만 있고 등록·수정·삭제 API 가 없다 (스마트스토어센터에서만). 쿠팡은 출고지·반품지 생성·수정 API 가 있다 (반품지는 굿스플로 택배사 계약 정보 필수).

---

### GET /products/{product_id}/pricing — 가격 책정 화면 데이터
제품 1개의 기준 옵션(최신 가격 조사)과 판매처별 가격 설정을 한 번에 준다.
- 권한: `research`
- 기준 조사 = 그 제품의 살아 있는 조사 중 `survey_date` 최근 → `id` 큰 순 1건. 조사가 없으면 `survey: null`, `options: []`.
- 판매처 설정이 아직 없으면 기본값으로 채워서 주고 `saved: false` (DB 에 만들지 않는다).
  기본값: `fx_rate` 200 · `fx_markup_pct` 0 · `shipping_fee` 10000 · `payment_fee_rate` 0 · `platform_fee_rate` `null` (사용자가 넣어야 함) · 판매가 전부 `null`.
- Response 200
  ```json
  {
    "status": "success",
    "product": Product,
    "survey": {"id": 3, "code": "RS-261018-0003", "survey_date": "2026-10-18"},
    "options": [{"id": 11, "option1": "복숭아", "option2": "480ml×12", "price_cny": "39.90", "photo_url": null}],
    "pricings": {"coupang": Pricing, "naver": Pricing}
  }
  ```
- Response 404 (제품이 없거나 삭제됨)

- **옵션 = 제품 옵션 (2026-11-18)** — `options[].id` 는 제품 단위로 고정된 옵션 id (`product_option`). 가격 조사를 새로 해도 같은 (옵션1, 옵션2)면 id 가 그대로라 판매가·묶음·마켓 SKU 가 끊기지 않는다. `options[].price_cny` = 현재 원가 (최근 조사 값). 응답 모양은 예전과 같다.
- **묶음 판매 (2026-10-26)** — 판매 옵션 = 제품 옵션 × 묶음 수(`bundle_qty`). 묶음 1 = 옵션 그대로 (`option_prices`, 지금까지와 같음).
  - 응답 `bundles`: 묶음 판매 옵션 = **10kg 제안**(`suggested`) + 어느 판매처든 판매가가 저장된 묶음(`saved`). 각 줄은 옵션 모양(`price_cny` · `volume_ml` · `weight_g` · `billable_kg` · `shipping_cny` · `over_limit` 모두 **묶음 전체 기준**, 박스 1개) +
    `key`("66x2") · `option_id` · `bundle_qty` · `market_option1`/`market_option2`(마켓에 올릴 이름, 개수 N배 "330ml×48캔") · `pack_note`("24캔×2") · `total_count`(48) · `over_duty_free`(상품가 > $150, 위안→달러 7.1 근사) · `sku`(`PR-…-66x2`).
  - 제안 규칙 (`core/shipping_config` 묶음 판매): 제품에서 가장 무거운 옵션(같은 용량이면 맛별 전부)도 `BUNDLE_TARGET_KG`(10kg) 미만이면, 10kg 이상이 되는 가장 작은 N (2~`BUNDLE_MAX_QTY` 10). 30kg 초과 · 면세 초과면 제안하지 않는다.
  - `Pricing.bundle_prices`: 묶음 2 이상 판매가 `[{option_id, bundle_qty, sale_price, listing_group, is_base}]`. `option_prices` 의 각 줄에도 `bundle_qty: 1` 이 붙는다.
  - **채택** (`product_bundle`, migration 26): 묶음을 판매 옵션으로 넣는 결정은 판매가와 따로 남긴다 (판매가는 사람이 정함). 응답 `bundles[].adopted`.
    `POST /products/{id}/pricing/bundles` `{option_id, bundle_qty(2~10)}` — 이 제품의 살아 있는 옵션만, 30kg 초과면 400. 다시 넣으면 같은 줄을 살림.
    `DELETE /products/{id}/pricing/bundles/{option_id}/{bundle_qty}` — 채택만 풂 (저장된 판매가는 가격 책정 저장으로 지움). 제품 목록 `bundle_unpriced` = 채택한 묶음 중 판매가 빈 칸 수 (판매처 × 묶음).
    2026-10-26 가격 책정 끝난 제품의 10kg 제안을 일괄 채택 (`source=rule`, 105개 제품 · 215묶음, 판매가 없음).
  - 마켓 판매자 코드(쿠팡 `externalVendorSku`) = `{제품 코드}-{옵션 id}` · 묶음이면 `{제품 코드}-{옵션 id}x{N}`. 쿠팡에서 불러오기와 주문 → 타오바오 구매 연결이 이 코드를 읽는다.
### PUT /products/{product_id}/pricing/{platform} — 판매처 가격 저장
`platform` = `coupang` | `naver`. 그 판매처 설정과 옵션 판매가를 **통째로 바꾼다** (전부 성공 또는 전부 실패). 다른 판매처 값은 건드리지 않는다.
- 권한: `research`
- Request
  ```json
  {
    "survey_id": 3,
    "fx_rate": "200", "fx_markup_pct": "0",
    "shipping_fee": 10000,
    "platform_fee_rate": "10.8", "payment_fee_rate": "0",
    "option_prices": [{"option_id": 11, "sale_price": 19900, "listing_group": null, "is_base": false}]
  }
  ```
  | 필드 | 필수 | 규칙 |
  |---|---|---|
  | `survey_id` | ✅ | 이 제품의 살아 있는 조사 (아니면 400) |
  | `fx_rate` | ✅ | 0 초과, 소수 4자리까지 (원/위안) |
  | `fx_markup_pct` | | 0~100, 소수 2자리. 기본 0 |
  | `shipping_fee` | ✅ | 0 이상 정수 (원) |
  | `platform_fee_rate` | ✅ | 0~100, 소수 2자리 (%) |
  | `payment_fee_rate` | | 0~100, 소수 2자리. 기본 0 |
  | `option_prices` | ✅ | 그 조사의 옵션만, 같은 (옵션, `bundle_qty`) 중복 불가 (아니면 400). `bundle_qty` 1~10, 기본 1 (묶음 판매). `sale_price` 는 1 이상 정수 (원). 빠진 옵션은 판매가 없음으로 저장 |
  | `option_prices[].listing_group` | | (네이버) 이 옵션을 넣을 상품 번호 1~50 — 사람이 직접 옮긴 것만. `null`(기본) = 자동 (FE `naverListingPlan`: 한 상품에 다 들어가면 1개, 아니면 용량·입수별 → 가격으로 나눔) |
  | `option_prices[].is_base` | | (네이버) 그 상품의 대표 옵션(추가금 0원)으로 직접 지정. 기본 `false` = 자동 (한도 안에 드는 가장 싼 옵션) |
  | `base_option_id` | | **예전 방식 (2026-10-20 부터 안 씀 — 옵션별 `is_base`)** 대표 옵션 (네이버 추가금 0원). `option_prices` 에 판매가가 있는 옵션이어야 함 (아니면 400). `null`(기본) = 자동 — FE 가 추가금 한도를 만족하는 가장 싼 옵션을 고른다 |
- `fx_date` 는 환율 API 연동 전까지 `null` 로 저장한다.
- Response 200: `{"status": "success", "pricing": Pricing}`
- Response 400 (조사·옵션이 안 맞음, 옵션 중복) · 404 (제품 없음, 알 수 없는 `platform`) · 409 (같은 판매처 첫 저장이 동시에 겹침 — 다시 시도)
- 응답 `pricing` 은 GET 과 같은 규칙으로 만든다 (옵션 순서 = 현재 기준 조사 `options`, 기준 조사가 아닌 조사로 저장했으면 판매가 전부 `null`).

**Pricing**
```json
{
  "platform": "coupang", "saved": true, "survey_id": 3,
  "fx_rate": "200.0000", "fx_date": null, "fx_markup_pct": "0.00",
  "shipping_fee": 10000, "platform_fee_rate": "10.80", "payment_fee_rate": "0.00",
  "option_prices": [{"option_id": 11, "sale_price": 19900, "listing_group": null, "is_base": false}],
  "base_option_id": null,
  "updated_at": "2026-10-19T01:00:00+00:00"
}
```
- 소수 값은 `price_cny` 처럼 **문자열**. `updated_at` 은 `saved: false` 면 `null`.
- `base_option_id` = 저장한 대표 옵션 (없으면 자동). 그 옵션이 지워졌으면 `null`.
- 저장 뒤 새 조사가 생겨도(`survey_id` ≠ 응답 `survey.id`) 판매가·`listing_group`·`is_base`·`base_option_id` 는 그대로 낸다 (옵션 id 고정, 2026-11-18 — 예전엔 전부 `null`). FE 는 이때 "새 조사" 로 다시 저장하라고 알린다 (원가가 바뀌었을 수 있음).
  네이버 옵션가 한도 (할인 전 대표가 기준, 2026-10-20 확인): 1만 원 이상 −50%~+50% · 2천~1만 원 −50%~+100% · 2천 원 미만 0~+100%. FE `NAVER_ADDON_LIMITS`.
- `option_prices` 는 응답의 `options` 순서·개수와 같다 (판매가 없으면 `sale_price: null`).
- `option_prices[].listing_group` · `is_base` = 저장한 직접 지정값 (없으면 `null` · `false`). 네이버 상품 나눠 등록.
- 저장된 설정의 `survey_id` 가 기준 조사와 다르면(새 조사가 생김) 판매가는 옛 옵션 기준이라 전부 `null` 로 주고, `survey_id` 는 저장된 값 그대로 준다 → FE 는 "새 조사 기준으로 다시 저장" 안내.
- **차익 · 마진율은 BE 가 주지 않는다** — FE 가 계산한다 (BE `DESIGN.md` §6.3 공식).

---

### GET /exchange-rate — 환율 (현재 + 최근 기록 + 추이)
가격 책정 · 배송비가 같이 쓰는 위안 환율. BE 가 매일 오전 9시 자동으로 받아 저장한다 (아래 '자동 받기').
- 권한: `research`
- Query: `days` (선택, 1~400) — 주면 `trend` 도 내려준다
- 현재 환율 = 날짜(KST) 최근 기록. 기록이 없으면 기본값 200 (`source: "default"`, `date: null`).
- Response 200: `{"status": "success", "current": FxRate, "history": [FxRate], "trend": [FxPoint]}`
  - `history`: 날짜 최근 순 최대 30건 (하루 1건, 기본값은 들어가지 않음)
  - `trend` (`days` 를 줬을 때만): 최근 `days` 일 동안 **서버가 저장한 기록**, 오래된 → 최근. 외부 과거 데이터는 넣지 않는다. 31일보다 길면 하루 마지막 값 하나씩.
  - FxPoint: `{"at": "2026-10-21T00:14:54+00:00", "cny_krw": "198.5400", "source": "hana"}` — `at` = 저장 시각

- 달러 · 엔화 (2026-12-13, migration 70): `FxRate` 에 `usd_krw` (1달러당 원) · `usd_source` · `jpy100_krw` (**100엔당 원** — 하나은행 고시 표기 그대로, 1엔 기준 아님) · `jpy_source` 가 같이 나온다. `current` 는 값이 있는 가장 최근 날 것으로 채우고 `usd_date` · `jpy_date` 로 기준일을 준다. 달러를 한 번도 못 받았으면 임시값 1,325.5 (`usd_source: "default"`), 엔화는 null. `history` 의 날짜 행은 그날 받은 값 그대로(못 받은 날은 null). 매일 오전 9시 위안과 같은 때 함께 받는다 (하나은행 → open.er-api, 하나가 실패해도 위안·다른 통화는 그대로 저장). 엔화는 수집 · 저장 · 조회까지만 — 가격 계산에는 아직 안 쓴다.

### POST /exchange-rate/refresh — 지금 받아오기
환율을 바로 받아와 오늘(KST) 값으로 저장한다. **오늘 직접 입력한 값이 있어도 받은 값으로 바꾼다.**
- 권한: `research`
- 출처: 하나은행 고시 매매기준율(네이버 금융 데이터) → 안 되면 open.er-api. BE `core/pricing_config.FX_*`
- Response 200: `{"status": "success", "current": FxRate, "history": [FxRate], "fetched": {"cny_krw": "198.4400", "source": "hana", "observed_at": "2026-10-21T08:50:32+09:00"}}`
- Response 502: 모든 출처에서 못 받음 (마지막 저장값은 그대로)

**자동 받기**: BE 가 매일 오전 9시(KST)에 같은 출처에서 받아 오늘 값으로 저장한다 (실패하면 10분 간격 6번까지 다시). 서버가 켜질 때 오늘 값이 없고 9시가 지났으면 바로 받는다. 단 그날 직접 입력(`manual`)한 값이 있으면 자동으로는 덮어쓰지 않는다.
저장할 때마다(매일 9시 자동 · 지금 받아오기 · 직접 입력) `trend` 기록이 한 줄씩 쌓인다.

### PUT /exchange-rate — 오늘 환율 직접 입력
오늘(KST) 날짜로 저장한다. 같은 날 다시 넣으면 덮어쓴다 (하루 1건). 바로 현재 환율이 된다.
- 권한: `research`
- Request: `{"cny_krw": "201.35"}` — 0 초과 10000 이하, 소수 4자리까지 (원/위안). 숫자도 받는다
- Response 200: `{"status": "success", "current": FxRate}`

**FxRate**
```json
{"cny_krw": "201.3500", "date": "2026-10-20", "source": "manual", "updated_at": "2026-10-20T03:00:00+00:00"}
```
- `source`: `hana` (하나은행 고시, 자동) · `open_er_api` (open.er-api, 자동 예비) · `manual` (직접 입력 — 그날은 자동으로 안 바뀜) · `default` (기록이 없어 기본값 — DB 에 없는 값).

### GET /shipping-fees/rule — 배송비 요금표 (무게 구간별)
배송비 화면이 쓴다. 제품과 상관없이 요금 규칙 + 무게 구간별 위안 요금 + 현재 환율만 준다. 원화 환산은 FE 가 `fx` 로 한다 (환율을 바꾸면 원화도 바뀐다).
- 권한: `research`
- `brackets`: 첫 무게(1kg)부터 소형 한도(30kg)까지 0.5kg 단위. `max_volume_ml` = 이 구간에 들어가는 최대 용량 (`billable_kg` × 1000 − 박스 500g, 1ml = 1g)
- Response 200
  ```json
  {
    "status": "success",
    "fx": FxRate,
    "rule": {"service": "타오바오 집운-해운", "category": "식품", "first_kg": "1.0", "first_cny": "33.00", "step_kg": "0.5", "step_cny": "2.00", "max_kg": "30.0", "box_weight_g": 500,
             "eta": "합포장 후 6~7일 도착 …",
             "rates": [{"name": "식품 소형", "cn": "食品敏货", "range": "0~30kg", "price": "첫 1kg ¥33 · 0.5kg마다 ¥2", "applied": true}],
             "billable_rule": "실제 무게와 부피 무게 중 큰 값", "rounding": ["…"], "size_limits": ["…"],
             "tax_note": "…", "notes": ["…"],
             "volumetric": {"divisor": 6000, "applies_to": "tea", "box_cm": [30, 20, 15], "box_weight_g": 1500, "source_url": "…", "source_note": "…"},
             "source_url": "https://world.taobao.com/wow/z/oversea/rule-guide/hFXyydtteWSdFtTPjENn", "source_checked": "2026-10-29"},
    "brackets": [
      {"billable_kg": "1.0", "max_volume_ml": 500, "shipping_cny": "33.00"},
      {"billable_kg": "1.5", "max_volume_ml": 1000, "shipping_cny": "35.00"}
    ]
  }
  ```

### GET /shipping-fees — 배송비 (제품별 기준 조사 옵션)
> 2026-10-20 부터 배송비 화면은 위 `/shipping-fees/rule` 을 쓴다. 이 API 는 남겨 두지만 FE 화면에서는 쓰지 않는다 (옵션별 배송비는 가격 책정 응답에 들어 있다).
옵션 이름의 용량으로 무게를 잡고 집운 식품 요금표로 계산한 배송비. 원화 환산은 FE 가 `fx` 로 한다.
- 권한: `research`
- Query: `page`, `size` (공통)
- 정렬: 제품 최근 추가 순. 기준 조사 = 가격 책정과 같은 규칙 (조사일 최근 → id 큰 순). 조사가 없는 제품은 `survey: null`, `options: []`.
- Response 200
  ```json
  {
    "status": "success",
    "fx": FxRate,
    "rule": {
      "service": "타오바오 집운-해운", "category": "식품",
      "first_kg": "1.0", "first_cny": "33.00", "step_kg": "0.5", "step_cny": "2.00",
      "max_kg": "30.0", "box_weight_g": 500
    },
    "items": [{"product": Product, "survey": {"id": 12, "code": "RS-261019-0006", "survey_date": "2026-10-19"}, "options": [ShippingOption]}],
    "total": 8, "page": 1, "size": 20
  }
  ```

**ShippingOption** (가격 책정 `options` 와 같은 모양)
```json
{
  "id": 32, "option1": "코코넛밀크", "option2": "245ml×24팩", "price_cny": "88.80", "photo_url": null,
  "volume_ml": 5880, "weight_g": 6380, "billable_kg": "6.5", "shipping_cny": "55.00", "over_limit": false
}
```
- 계산 규칙 (BE `core/shipping_config.py`, 2026-10-20 타오바오 집운-해운 식품 요금표 확인)
  - `volume_ml` = 옵션1 + 옵션2 이름에서 읽은 총 용량 (`245ml×24팩` → 5880, `1L×6팩` → 6000, 개수 없으면 1개). g·kg 로 적힌 옵션은 1g = 1ml 로 본다 (`205g×10팩` → 2050, 2026-10-24)
  - `weight_g` = `volume_ml` × 1g + 박스 500g
  - `billable_kg` = 1kg 미만은 1kg, 넘는 무게는 0.5kg 단위 올림
  - `shipping_cny` = 33 + (`billable_kg` − 1) ÷ 0.5 × 2 (위안)
  - `over_limit` = `billable_kg` 가 30kg 초과 (소형 한도 — 이 요금표로 못 보냄)
- 용량을 못 읽으면 `volume_ml` · `weight_g` · `billable_kg` · `shipping_cny` 가 `null` → 옵션 이름에 `245ml×24` 나 `205g×10` 처럼 적어야 계산된다.
- 관세는 반영하지 않는다.
- 부피 무게 (2026-10-29): 대분류 `tea`(차) 제품만 계산 무게 = max(`weight_g`, `dim_weight_g`). `dim_weight_g` = 상자 30×20×15cm ÷ 6000 × 묶음 수 (상자 크기는 상세에 없어서 보수적으로 잡음). 차는 용량을 못 읽어도 부피 무게로 계산된다. 음료는 `dim_weight_g: null`.
- `rule` 의 `eta`·`rates`·`rounding`·`size_limits`·`tax_note`·`notes`·`source_*` 는 타오바오 공식 집운 안내(2026-10-29 확인) 표시용이다. 계산은 `applied: true` 요율(식품 소형)만 쓴다.
---

## 상세페이지 (디자인) · 휴먼 체크 — 2026-10-21

가격 책정이 끝난 제품의 상세페이지(S1~S6 템플릿, 폭 860px)를 만들고 **사람이 한 번 확인(휴먼 체크)해서 승인**한다. 상품 등록은 승인된 상세페이지만 받는다. 규칙: BE `DESIGN.md` §6.4.
- 상태 `status`: `draft` 초안 · `review` 검수 대기 · `approved` 승인 · `changes` 수정 필요. 목록 필터에는 `none`(상세페이지 없음)도 쓴다.
- 확인 표시: 문자열 안의 `[[...]]` — 사람이 채우거나 확정해야 하는 자리. 남아 있어도 승인은 되고 FE 가 경고만 보여준다 (이미지에 그대로 나감).
- 문구 표기: 줄바꿈 = 줄 · `*글자*` = 파란 강조(헤드라인) · `_{글자}` = 아래첨자 (예: `VB_{6}`, 2026-10-22).
- **휴먼 체크 = 사람이 미리보기를 보고 '확인' 한 번** (2026-10-22 사용자 결정, 5개 체크리스트 폐지). '확인' = `approve` (상태 이름은 그대로 `approved` 승인).

### GET /detail-pages — 상세페이지 목록
가격 책정 완료(모든 판매처 판매가 저장) 제품 + 상세페이지 상태.
- 권한: `research`
- Query: `status` (`none` · `draft` · `review` · `approved` · `changes`, 없으면 전체 — 그 밖은 400), `q` (코드·한국어·중국어 이름 검색)
- 정렬: 제품 최근 추가 순. 페이지 넘김 없음 (FE 가 나눈다).
- Response 200: `{"status": "success", "items": [{"product": Product, "page": DetailPageSummary | null}], "total": 20, "counts": {"none": 19, "draft": 0, "review": 1, "approved": 0, "changes": 0}}` — `counts` 는 필터와 상관없이 전체 기준 (홈 진행 단계 숫자)

**DetailPageSummary**
```json
{
  "status": "review", "created_at": "…(디자인 시작 = 첫 저장, 2026-10-24 추가)", "updated_at": "…", "updated_by": {"id": 3, "name": "리서처 skill"},
  "reviewed_at": null, "reviewed_by": null, "review_note": null
}
```

### GET /detail-pages/{product_id} — 상세페이지 편집 화면 데이터
- 권한: `research`
- Response 200
  ```json
  {
    "status": "success",
    "product": Product,
    "page": DetailPage | null,
    "template": DetailContent,
    "photos": [{"url": "/files/photos/…", "label": "대표"}],
    "common": DetailCommon
  }
  ```
- `page: null` = 아직 없음. `template` = 제품 이름 · 최근 가격 조사 옵션(option1 = 맛, option2 = 용량·입수) · 옵션별 사진으로 채운 처음 값 (저장 안 된 상태, 사람이 쓸 칸은 `[[...]]`). 페이지가 있어도 준다 ("템플릿으로 다시 채우기"용).
- `photos` = 고를 수 있는 사진 (대표 사진 + 최근 조사 옵션 사진, 같은 파일 한 번).
- Response 404 (제품 없음)

**DetailPage** = DetailPageSummary + `{"id", "content": DetailContent, "review_checks": [..], "marker_count": 1, "content_hash": "sha256 hex", "exports": {"naver": DetailExport|null, "coupang": DetailExport|null}, "reviews": [{"action": "submit|approve|changes|reset", "user": {"id","name"}|null, "note", "checks": [], "created_at"}]}` (`reviews` 최근 10건, 최근 순)

**DetailContent** (모르는 키는 버리고 빠진 칸은 빈 값으로 저장)
```json
{
  "hero": {"eyebrow": "", "headline": "첫 줄\n*강조* 둘째 줄", "name": "", "name_sub": "", "badges": [{"value": "0kcal", "label": "무설탕"}], "photo_url": "/files/…"},
  "points": {"title": "", "lead": "", "items": [{"title": "", "desc": "", "big": "0", "big_unit": "kcal / 병", "photo_url": null}]},
  "flavors": {"title": "맛을 골라주세요", "lead": "", "items": [{"name": "라임", "name_cn": "青柠口味", "desc": "", "chips": ["상큼"], "photo_url": "/files/…"}], "notes": [""],
              "gallery": {"title": "이렇게 보내드려요", "items": [{"photo_url": "/files/…", "caption": ""}]}},
  "info": {"title": "제품 정보", "rows": [{"label": "원재료", "value": ""}], "nutrition": [{"value": "0kcal", "label": "열량"}], "note": "",
           "label_photo_url": null, "label_caption": ""},
  "howto": {"title": "이렇게 드세요", "items": [{"icon": "cold", "title": "", "desc": ""}]}
}
```
- 줄바꿈 `\n` = 줄, `*글자*` = 파란 강조 (headline). 개수 한도: badges 4 · points 4 · flavors 12 · chips 4 · notes 4 · info rows 15 · nutrition 6 · howto 4 · gallery 4. `icon`: `cold` · `run` · `bottle` · `cup` · `clock` · `sun`.
- 사진 칸 (2026-10-25, 모두 선택 — 비면 안 그림, 값은 GET 의 `photos[].url` 중 아무거나):
  - `hero.photo_url`: S1 대표 사진. 원래 비율로 860 폭, 1100px 넘는 세로 사진만 위 기준으로 자른다.
  - `points.items[].desc`·`flavors.items[].desc` 는 사실만 명사로(예: '무화과잼 8% 이상 함유'). '판매처 사진에/포장에 ~ 표기', '(판매처 표기)' 같은 출처 표현·중국어 인용 금지 (2026-12-31).
- `flavors.notes` 는 명사 종결(예: '증정품은 구성에 미포함', '사진 속 중국어는 현지 포장 인쇄'), '다를 수 있음' 류는 '○○이 상이할 수 있음'. 맨 앞 ※·끝 마침표 없음 (2026-12-29).
- `points.title` 은 비운다(비면 화면에 안 나옴). `points.lead` 는 제품 설명 명사구 하나(예: '무화과 잼과 크림이 든 부드러운 파이'). '~분께 맞아요'·'~하고 싶은 분' 같은 권유 문장 금지 (2026-12-29).
- `points.items[].photo_url`: 있으면 S2 사진 카드. 사진은 자르지 않고(contain) 비율로 배치 — 가로는 위 전체 폭, 세로·정사각은 글 옆 (2026-10-25b). 다른 사진 칸도 모두 자르지 않는다.
  - `flavors.items[].photo_url`: 맛 카드 사진 — 그 옵션 사진이 아니어도 된다. 없으면 글만 있는 카드.
  - `flavors.gallery`: S3 끝 구성·포장 사진 0~4장 (1장 = 전체 폭 원래 비율, 2장 이상 = 2열). `caption` 선택.
  - `info.label_photo_url` · `info.label_caption`: S4 정보 표 위 '현지 라벨 원본' 사진.
- 새 페이지 템플릿: `hero.photo_url` = 제품 대표 사진, 맛 카드 = 옵션별 사진, 포인트 사진은 비워 둔다(null — 자동으로 채우지 않음, 2026-10-25b).

### PUT /detail-pages/{product_id} — 저장 (없으면 초안으로 만든다)
- 권한: `research`
- Request: `{"content": DetailContent, "submit": false}` — `submit: true` 면 저장 후 검수 요청 (초안 · 수정 필요 → 검수 대기)
- **승인된 페이지의 content 가 바뀌면 검수 대기로 돌아간다** (`reset` 기록). 내용이 같으면 상태를 바꾸지 않는다.
- Response 200: `{"status": "success", "page": DetailPage}` · 404 (제품 없음) · 409 (첫 저장이 동시에 겹침)

### POST /detail-pages/{product_id}/approve — 확인 (휴먼 체크 = 승인)
- 권한: `detail_review` — **API 키 불가 (사람만)**
- Request: `{"note": null}` — `checks` 는 예전 호환용으로 받기만 하고 무시한다 (2026-10-22)
- `draft` · `review` · `changes` 어디서든 바로 `approved`. 등록번호 미입력은 막지 않는다 (FE 경고만).
- **409: 확인 표시 `[[...]]`가 내용 · 공통 안내(등록번호 칸 제외)에 남아 있음** — 메시지에 남은 칸 수와 자리(최대 8개)를 적는다 (2026-10-26 사용자 요청. 10-22 에 풀었던 조건을 다시 건다 — 그 사이 API 일괄 승인으로 표시가 남은 채 승인된 페이지가 이미지로 나갔음). `DetailPage.markers` = `[{path, where, text}]` (예: `S4 제품 정보 · 원재료`). 이미 승인된 페이지 상태는 바꾸지 않는다.
- 400: 이미 승인됨 · 404: 상세페이지 없음
- Response 200: `{"status": "success", "page": DetailPage}` — `reviewed_by` · `reviewed_at` 가 채워진다 (`review_checks` 는 예전 기록용, 새로는 null)

### POST /detail-pages/{product_id}/exports — 상세 이미지 조각 저장 — 2026-10-22 (형식 2026-10-24: 네이버 PNG · 쿠팡 JPG)
- 권한: `detail_review` — **API 키 불가 (사람만)**
- Request: `multipart/form-data` — `platform` (`naver` | `coupang`), `content_hash` (그릴 때의 `page.content_hash`, 64자), `template` (FE 템플릿 버전, 선택), `files` (네이버는 PNG · 쿠팡은 JPG 여러 개, 위에서부터 순서대로). 판매처 하나씩 올린다.
- 검사: 형식 = 판매처 형식 (`naver` PNG · `coupang` JPEG, 파일 내용으로 판단) · 조각 폭 = 판매처 폭 (`naver` 860 · `coupang` 780) · 높이 1~3000 · 장당 `naver` 20MB · `coupang` 10MB 이하 · `coupang` 높이 합계 30,000px 이하 · 1~20장 · 합계 45MB 이하.
- 400: 승인(`approved`) 아님 · 폭/높이/개수 안 맞음 · 409: 확인 표시 `[[...]]`가 남음 (approve 와 같은 검사, 2026-10-26) · `content_hash` 가 지금 내용과 다름(그 사이 바뀜) 또는 동시 저장 겹침 · 413: 장당/합계 크기 초과 · 415: 판매처 형식 아님 · 404
- Response 200: `{"status": "success", "export": DetailExport}`

**DetailExport** = `{"platform": "naver", "version": 1, "content_hash": "…", "current": true, "template": "s1-s6@2026-10-24", "files": [{"url": "/files/detail/PR-261019-0005/v1/PR-261019-0005_naver_01.png", "width": 860, "height": 2890, "size": 512345, "sha256": "…"}], "created_at", "created_by": {"id","name"}|null}`
- `current` = 이 이미지가 지금 content + 공통 안내로 그린 것. 판매처마다 마지막 버전만 `page.exports` 에 온다. 상품 등록은 `approved` + `current` 인 것만 쓴다.

### POST /detail-pages/{product_id}/request-changes — 수정 요청
- 권한: `detail_review`
- Request: `{"note": "원재료를 라임 라벨로 다시 확인해 주세요"}` (필수 — 비면 422)
- 검수 대기 · 승인 상태에서만 (아니면 400). 상태 → `changes`.
- Response 200: `{"status": "success", "page": DetailPage}`

### GET /detail-pages/common — S6 공통 안내 · 등록번호
- 권한: `research`
- Response 200: `{"status": "success", "common": DetailCommon}`

**DetailCommon**
```json
{
  "reg_no": "", "seller": "이도식품", "notice_title": "해외구매대행 상품 안내",
  "notice": [{"title": "배송 기간", "body": "결제 후 약 7~14일 [[가안]]"}],
  "reg_no_ready": false, "marker_count": 4, "updated_at": "…"
}
```
- `reg_no_ready` = 실제 등록번호가 들어 있음 (비었거나 `0`·`-` 만이면 false → FE 가 '등록번호 미입력' 경고, 승인은 됨). `marker_count` = 공통 안내에 남은 `[[...]]` 수.

### PUT /detail-pages/common — 공통 안내 저장
- 권한: `detail_review` (모든 상세페이지 · 등록번호에 걸려 있어 사람만)
- Request: `{"reg_no": "", "seller": "", "notice_title": "", "notice": [{"title": "", "body": ""}]}` (notice 최대 10)
- **값이 바뀌면 승인된 상세페이지를 전부 검수 대기로 되돌린다.**
- Response 200: `{"status": "success", "common": DetailCommon, "reset_count": 0}`

### 마켓 등록 (`/listings`) — 2026-10-24
제품을 판매처(쿠팡·네이버)에 올린 상품 1건 = 1행. 제품 1 : N (맛별로 나눠 올리면 여러 건). 판매 › 상품 › 상품 상세의 '마켓 등록'·'진행 기록(업로드 일시)'이 쓴다.

**Listing**
```json
{
  "id": 1, "product_id": 38, "platform": "coupang", "market_product_id": "16425945667",
  "title": "북빙양 귤맛 탄산음료 330ml x 6캔", "url": "https://www.coupang.com/vp/products/9790651423?vendorItemId=96228038011",
  "status": "승인완료", "listed_at": "2026-10-24T18:05:42+09:00",
  "items": [{"option_id": 63, "bundle_qty": 1, "name": "330ml×6캔", "sale_price": 18400, "market_sale_price": 18400, "market_item_id": "96228038011", "sku": "PR-261020-0007-63"}],
  "source": "api", "synced_at": "…", "memo": null, "created_at": "…", "updated_at": "…"
}
```
- `market_product_id` = 쿠팡 sellerProductId · 네이버 원상품번호. (`platform`, `market_product_id`) unique.
- `items[].sale_price` = **가격 책정 판매가** (`option_price`, 같은 판매처·옵션·묶음 — 없으면 저장된 값). `items[].market_sale_price` = 마켓에서 불러온 시점 값 (복사본, 참고용 — 마켓 실제 가격과 가격 책정이 다르면 여기서 보인다). (2026-11-18)
- `listed_at` = 업로드 일시 (쿠팡은 셀러 상품 `createdAt`, KST). `status` = 마켓이 준 상태 그대로 (직접 입력이면 null).
- `source`: `api` (마켓에서 불러옴) · `manual` (직접 입력).

#### GET /listings — 목록
- 권한: 로그인. Query `product_id` (없으면 전체, 삭제 안 된 제품만)
- Response 200: `{"status": "success", "items": [Listing]}` — 제품 · 판매처 · 업로드 일시 순

#### POST /listings — 직접 추가
- 권한: `listing` (API 키 불가)
- Request: `{"product_id": 38, "platform": "naver", "market_product_id": "123", "title": null, "url": null, "listed_at": "2026-10-24T18:00:00+09:00", "memo": null}` — `market_product_id` 필수(공백 제거), url 은 http(s) 만
- 같은 번호가 살아 있으면 409, 지웠던 번호면 그 행을 살려 덮어쓴다.
- Response 200: `{"status": "success", "listing": Listing}`

#### PATCH /listings/{id} — 수정
- 권한: `listing`. Request: `title` · `url` · `listed_at` · `memo` 중 보낸 칸만. 판매처·상품번호는 못 바꾼다.

#### DELETE /listings/{id} — 삭제 (소프트)
- 권한: `listing`. AGC 기록만 지운다 (마켓 상품은 그대로). 지운 번호는 불러오기가 다시 살리지 않는다.

#### POST /listings/sync/coupang — 쿠팡에서 불러오기
- 권한: `listing`. Query `dry_run=true` 면 저장하지 않고 결과만.
- 쿠팡 셀러 상품 목록(`seller-products`, 100개씩) → 상품마다 상세 → 옵션 `externalVendorSku` 가 `{제품 코드}-{옵션 id}` (예: `PR-261020-0007-63`)이면 그 제품에 붙인다. 쿠팡 등록 때 SKU 를 이 모양으로 넣는다.
- url = `https://www.coupang.com/vp/products/{productId}?vendorItemId={첫 옵션}`.
- Response 200: `{"status": "success", "total": 3, "created": 3, "updated": 0, "skipped_deleted": 0, "unmatched": [{"market_product_id": "…", "title": "…"}], "items": [...]}`
- 쿠팡 호출 실패 502.

#### 상품 등록 배송 조건 (2026-10-25) — 등록 API 를 만들 때 적용
- **모든 등록은 무료배송** (배송비는 판매가에 포함). 쿠팡 `deliveryChargeType=FREE`, `deliveryCharge=0`, `freeShipOverAmount=0`, `deliveryChargeOnReturn=0`, `remoteAreaDeliverable=N`. 네이버 `deliveryInfo.deliveryFee.deliveryFeeType=FREE`, `baseFee=0`, 제주·도서산간 추가비 없음.
- 반품·교환비는 단순변심 실비만: 쿠팡 `returnCharge` 대표가 ≤ 20,000원 5,000 · 초과 10,000. 네이버 `claimDeliveryInfo.returnDeliveryFee` 같은 금액, `exchangeDeliveryFee` 는 2배(왕복).
- 자세한 표: BE DESIGN §6.7.

### 주문 (`/orders`) — 2026-10-24
마켓(네이버·쿠팡) 주문을 받아 저장하고, 새 주문·수취인 정보가 바뀐 주문은 **바로 통관부호를 검증**한다 (UNI-PASS API028). 권한 `order` (관리자·직원, API 키 불가). 수취인 전화·주소·통관부호와 마켓 원본 응답은 암호화 저장, 응답에는 가린 값만.

**고객 주문 번호 = 두 가지** — ① **자사 주문 코드** `code` = `OR-YYMMDD-XXXX` (날짜 = 마켓 주문일 KST, 16진 순번, `utils/code_gen`). 수집해서 새 주문을 만들 때 발급하고 `OrderEvent(kind=code_issued)` 를 남긴다. ② **마켓 주문번호** `order_no` (네이버 orderId · 쿠팡 orderId) + 줄 번호 `line_no`.

**추적성** — 주문에 무엇이 일어나든 `OrderEvent` 한 줄: `actor_type`(system 폴링 · agent API 키 · user 로그인) · `via` · `kind`(collected · changed · pccc_check …) · `summary` · `data`(보낸 값·받은 값, 개인정보는 가림). 지우거나 고치지 않는다. 수집 1번은 `OrderSyncRun`(구간 · 받은/새/변경/검증 건수 · 성공 여부).

| Method | Path | 설명 |
|---|---|---|
| GET | `/orders?stage=received&market=&pccc=&q=&page=&size=` | 목록 + `pccc_counts` + 마켓별 `last_runs` + `poll_minutes`. `q` = 자사 코드(`OR-…`) · 마켓 주문번호 · 줄 번호 검색 |
| POST | `/orders/collect` | 지금 가져오기. body `{"markets": ["naver","coupang"], "since_hours": null}` — 비우면 지난 수집 끝 −10분부터(처음이면 3일). 409 = 이미 수집 중 |
| GET | `/orders/sync-runs?market=&limit=` | 수집 기록 |
| GET | `/orders/{id}` | `{"order": Order, "events": [OrderEvent], "raw_masked": {...}, "receiver_full": ReceiverFull}` (events 최신 먼저) |
| POST | `/orders/{id}/pccc-check` | 통관부호 다시 검증 (사람) → 위와 같은 응답 |

- 마켓 → 줄: 네이버 = `productOrderId` 1개 (변경 상품 주문 조회 → 상세 조회), 쿠팡 = `shipmentBoxId` 안 옵션 1개 (발주서 목록, 상태 ACCEPT·INSTRUCT).
- 검증 입력: 이름 = 수취인, 전화 = 쿠팡 `overseaShippingInfoDto.ordererPhoneNumber`(안심번호 아님) · 네이버 `shippingAddress.tel1`, 우편번호 = 수취인 5자리. 옛 6자리 우편번호·휴대폰 아님·일회용 부호(인증번호 없음)는 `missing`.
- `pccc_status`: `ok` 일치 · `mismatch` 불일치(사유 `pccc_message`) · `missing` 자동 검증 못 함 · `error` 관세청 장애 · `pending`.
- **전화번호 두 가지 (2026-10-25, 덮어쓰지 않고 따로 저장)** — ① **통관용** `customs_phone` = 구매자가 통관 정보로 넣은 번호 (쿠팡 `overseaShippingInfoDto.ordererPhoneNumber` · 네이버 `shippingAddress.tel1`). 통관부호 검증·타오바오 한국 주소에 쓴다. ② **쇼핑몰 연락처** `contact_phone` = 쿠팡 `receiver.receiverNumber` → 없으면 `safeNumber`(안심번호 050…) · 네이버 `tel1`(없으면 `tel2`). 고객 연락·국내 배송용. UNI-PASS API028 은 일치 여부(`tCnt`)만 돌려주고 전화번호를 주지 않는다 — 두 번호 모두 마켓 주문 API 에서 온다.
- `Order.receiver` (목록·상세, 가린 값) `{name, phone(통관용), contact_phone, zip, address(앞 2단어), pccc}`.
- **ReceiverFull** (상세 전용, 원본 — 타오바오 주문·배송에 씀) `{"name", "zip", "address", "customs_phone", "contact_phone", "pccc"}`. 목록 응답에는 넣지 않는다.
- 자동 수집은 `ORDER_POLL_MINUTES`(기본 0 = 꺼짐).
#### GET /orders/{id} — `sourcing` (2026-10-26)
타오바오에서 살 것. 판매자 코드 `PR-…-{옵션 id}[x{N}]` → 없으면 마켓 등록 기록(`market_listing.items`)의 마켓 옵션 id → 제품 코드만 있으면 제품까지.
`{product_id, product_code, product_title, taobao_url, option_id, option1, option2, price_cny, bundle_qty, taobao_qty(= 주문 수량 × 묶음), matched_by(sku·listing·product_code)}` · 못 찾으면 `null`.
타오바오 구매기록 추가 화면이 옵션 이름 · 개수 · 단가 · 상품 링크를 미리 채운다.
#### GET /orders/updates — 새 주문·클레임 알림 (2026-10-27)
- 권한: `order`. Query `after` (OrderEvent id). 없으면 기준만: `{"last_event_id": 76, "new_orders": [], "claims": []}`.
- 있으면 그 뒤의 `collected`(새 주문) · `claim`(새 클레임·클레임 상태 변화) 기록 (최대 100): 항목 `{event_id, order_id, code, market, product_name, summary, at, auto}` — `auto` = 자동 수집(poller)으로 들어옴.
- 주문 접수 화면이 자동 수집 주기마다 부른다 (화면 위 '알림' 섹션 + 화면이 안 보이면 브라우저 알림).

**주문 응답 추가 칸** (2026-10-27): `claim_type` (CANCEL · ADMIN_CANCEL · RETURN · EXCHANGE · STOP_SHIPPING …) · `claim_status` (마켓 원래 값) · `claim_at`.
- 네이버: 주문 응답의 `productOrder.claimType · claimStatus` (수집 때 같이).
- 쿠팡: 수집 때 반품/취소 요청 목록 `GET /v6/vendors/{vendorId}/returnRequests` (timeFrame) — `cancelType=CANCEL` → CANCEL(단계도 취소) · `status=RU` → STOP_SHIPPING(출고중지 요청) · `status=UC` → RETURN.
- 쿠팡 완료 (2026-10-27): `status=CC` 도 조회 — 판매자가 상품준비중에서 취소한 건은 여기로만 나온다 (receiptType=RETURN · RETURNS_COMPLETED). `returnItems.releaseStatus=S`(출고중지완료 = 출고 전) → CANCEL, 아니면 RETURN · 단계 취소. 사유 `claim_reason` (예: '판매자 취소 · 재고연동오류' — cancelReason 에 '파트너' 가 있으면 판매자 취소, cancelReasonCategory2), 원본 사유는 OrderEvent claim 의 data.detail.
- 쿠팡 발주서 단건 조회가 400 "해당 주문이 취소 또는 반품되었습니다." 면 그 주문을 취소로 바꾸고 반품/취소 목록에서 사유를 채운다 (타오바오 구매 등록 직전 다시 보기 때).
- 주문 응답에 `claim_reason` 추가.
- 클레임이 새로 생기거나 바뀌면 OrderEvent `claim`.

**주문 단계 `stage` 판정** (2026-10-27): 취소·반품(마켓 상태 또는 끝난 클레임) > 배송완료(`done`) > 배송중 또는 **살아 있는 타오바오 구매 기록**(취소·환불 상태 제외)이 있으면 `processing` > 그 외 `received`. 수집 · 타오바오 구매 등록·수정·삭제 때 다시 판정, 바뀌면 OrderEvent `stage` (data.stage {from,to} · reason).
- 목록 항목에 `progress`: `{step 0~3, label, total 4}` — 타오바오 구매(ordered) / 판매처 발송(shipped) / 집운 입고(arrived 또는 집운 배송 요청) / 국제 발송(집운 출고 dispatched) 중 가장 앞선 칸. 구매·집운 기록이 없으면 null.

**주문 금액 칸 `amount`** (2026-10-27, 목록·상세 모두 — 저장된 마켓 원본에서 계산, 새 호출 없음):
`{"total", "discount", "discount_market", "discount_seller", "paid", "fee", "fee_detail": [{"label","amount"}], "fee_rate", "settlement", "estimated", "actual"}`
- 네이버: total = totalProductAmount · discount = productDiscountAmount + deliveryDiscountAmount · discount_seller = sellerBurdenProductDiscountAmount + sellerBurdenStoreDiscountAmount · discount_market = discount − seller · paid = totalPaymentAmount · fee = paymentCommission + knowledgeShoppingSellingInterlockCommission (+ sale · channel) · settlement = expectedSettlementAmount (estimated false).
- 쿠팡 (orderItems 중 이 줄의 vendorItemId): total = orderPrice · discount = discountPrice · discount_market = coupangDiscount · discount_seller = instantCouponDiscount + downloadableCouponDiscount · paid = total − discount · fee = round(total × 11.66%) (fee_rate, core/pricing_config 쿠팡 기본) · settlement = total − fee − seller (estimated true). 매출내역이 오면 settlement = 실제 정산액, actual true.
- 11번가 (2026-12-29 확인): total = ordAmt · discount = ordAmt − ordPayAmt · paid = ordPayAmt · fee = totSelFee(= 판매가×15% − 할인×80%) · settlement = stlPlnAmt(= total − discount − fee, 할인의 20% 만 실제로 깎임). 이익은 settlement 로만 계산하고 discount 를 또 빼지 않는다. 화면은 할인 금액만 보여 주고 부담 구분은 표시하지 않는다.
- `settlement_date`: 쿠팡 매출내역의 정산일.
- 쿠팡 실제 정산액: 수집 때 `GET /v2/providers/openapi/apis/api/v1/revenue-history` (recognitionDate 31일 · 어제까지, 자동 수집이면 6시간에 한 번) → `market_order.settlement_actual` + OrderEvent `settled`.

**수집 기록 이벤트의 실행 정보** (2026-10-27): `collected` · `changed` · `claim` 의 `data.run = {id, trigger, auto}` (OrderSyncRun id · manual/poller), 요약 끝에 '· 자동 수집' / '· 수동 수집'. `sync_run_id` 도 그대로.

#### POST /orders/{id}/confirm — 발주확인 (2026-10-25)
- 권한: `order`. 마켓에 '주문 확인'을 보낸다 → 고객 화면 결제완료 → **상품준비중** (즉시 취소가 막히고 취소 요청 → 판매자 승인으로 바뀜).
  - 쿠팡: `PUT /v2/providers/openapi/apis/api/v4/vendors/{vendorId}/ordersheets/acknowledgement` `{"vendorId", "shipmentBoxIds": [ship_unit_no]}` — `market_status = ACCEPT` 일 때만 (아니면 409 "먼저 다시 수집").
  - 네이버: `POST /v1/pay-order/seller/product-orders/confirm` `{"productOrderIds": [ship_unit_no]}` (30건씩).
- 성공: 같은 `market + ship_unit_no` 의 주문 줄 모두 `confirmed = true` (쿠팡은 `market_status = INSTRUCT`), 줄마다 OrderEvent `market_confirmed` (data.sent · received · changes).
- 이미 확인된 주문: 마켓에 다시 보내지 않고 200 + `"already": true`.
- 실패(취소 요청됨 · 상태 다름 · 마켓 오류): 409 + 마켓이 준 이유, OrderEvent `market_confirm_failed`. 취소된 주문은 409.
- Response 200: `GET /orders/{id}` 와 같은 모양 (+ `already`).

### 타오바오 구매 · 중국 내 배송 (`/taobao-purchases`) — 2026-10-24
- **등록(POST)은 발주확인된 주문만** (2026-10-25): `confirmed = false` 면 409 "먼저 마켓에 발주확인을 보내 주세요", 취소된 주문도 409. 수정·삭제는 그대로.
고객이 마켓에서 주문 → 우리가 타오바오에서 구매 → 판매처가 **집운 창고**까지 보내는 구간. **타오바오 주문번호 하나로 식별**하고, **고객 주문(MarketOrder) 1건에 붙는 기록**이다. 기본은 고객 주문 1건 = 타오바오 주문 1건 (같은 고객 주문에 여러 개 붙는 것은 막지 않음). 권한 `order`. 집운 쪽 매칭(입고 번호 등)·국제 발송은 범위 밖 — 나중에 따로.

**추적성** — 추가·수정·삭제마다 그 고객 주문의 `OrderEvent` 한 줄: `kind` = `purchase_created` · `purchase_changed` · `purchase_deleted`, `data.changes` = `{칸: {"from": 이전값, "to": 새값}}` (개인정보 없음). 값이 그대로면 기록하지 않는다.

| Method | Path | 설명 |
|---|---|---|
| GET | `/taobao-purchases?order_id=&cn_status=&q=&limit=` | 목록 (최근 먼저) `{"items": [Purchase], "cn_status": {키: 이름}}` — `q` = 타오바오 주문번호 검색 |
| POST | `/taobao-purchases` | 추가 `{"purchase": Purchase}` · 404 (없는 고객 주문) · 409 (같은 타오바오 주문번호가 이미 있음) |
| GET | `/taobao-purchases/{id}` | 한 건 · 404 |
| PATCH | `/taobao-purchases/{id}` | 수정 — 보낸 칸만 (붙은 고객 주문은 못 바꿈, 잘못 붙였으면 삭제 후 다시) · 400 · 404 · 409 |
| DELETE | `/taobao-purchases/{id}` | 삭제 (소프트, 기록은 남음) · 404 |

**Request (POST)** — `order_id` · `taobao_order_no` 만 필수, 나머지는 선택
```json
{
  "order_id": 2, "taobao_order_no": "4123456789012345678",
  "shop_name": "元气森林旗舰店", "item_url": "https://detail.tmall.com/item.htm?id=...",
  "items": [{"name": "라임 600ml×15", "qty": 1, "price_cny": "39.90"}],
  "paid_cny": "35.50", "purchased_at": "2026-10-24T18:00:00+09:00",
  "cn_status": "ordered", "shipped_at": null, "cn_courier": null, "cn_tracking_no": null, "arrived_at": null,
  "memo": null
}
```
| 필드 | 필수 | 규칙 |
|---|---|---|
| `order_id` | ✅ | 고객 주문 id |
| `taobao_order_no` | ✅ | 40자, 공백 제거. 살아 있는 구매끼리 겹치면 409 |
| `items` | | 0~30줄 `{name, qty 1~9999, price_cny}` — 옵션(맛·용량)·수량·단가 |
| `paid_cny` | | 실제 결제 위안 (할인·배송비 반영 합계) |
| `cn_status` | | `ordered` 주문함 · `shipped` 판매처 발송 · `arrived` 집운 창고 입고 · `problem` 문제 · `cancelled` 취소·환불. **`shipped`·`arrived` 로 바꿀 때 시각이 비어 있으면 지금 시각** |
| `cn_courier` · `cn_tracking_no` | | 중국 택배사 · 운송장 (운송장은 공백 제거) |

**Purchase** — 위 칸 + `id` · `order` `{id, code, market, order_no, line_no, product_name, option_name, quantity}` · `purchased_by` `{id, name}`(등록한 사람) · `status_source` (`manual` · 나중에 폴링이 채우면 `poll`) · `status_checked_at` · `created_at` · `updated_at`.

### 집운 기록 (`/jiyun-shipments`) — 2026-10-25
집운(배대지)에 배송 요청하고 배송비를 낸 기록 — 집운 번호(배송 요청 번호) 1개 = 1건, 고객 주문(MarketOrder) 1건에 붙는다 (여러 건 가능). 권한 `order`. 바꿀 때마다 그 고객 주문의 추적 기록 `jiyun_created` · `jiyun_changed` · `jiyun_deleted` (data: `jiyun_id` · `step: 국제 발송` · `refs`(집운 번호·H B/L·국내 택배·송장) · `values`/`changes` 이전값→새값).

| Method | Path | 설명 |
|---|---|---|
| GET | `/jiyun-shipments?order_id=&status=&q=&limit=` | 목록 (최신 먼저). `q` = 집운 번호 |
| POST | `/jiyun-shipments` | 추가 — `order_id` · `jiyun_no` 필수. 같은 집운 번호가 살아 있으면 409. 취소된 주문 409 |
| GET · PATCH · DELETE | `/jiyun-shipments/{id}` | 조회 · 보낸 필드만 수정 · 소프트 삭제 (기록은 남음) |

칸: `status`(requested 배송 요청 · dispatched 출고 · problem · cancelled — 출고로 바꾸고 출고 시각이 비면 지금) · `packages`(묶인 중국 운송장) · `weight_kg` · `fee_cny` · `transport`(sea·air) · `requested_at` · 실제 결제 `pay_method`·`pay_currency`·`pay_amount`·`charged_krw`·`charged_status`(none 미확인·approved·settled)·`charged_at`·`charged_source` (타오바오 구매기록과 같은 규칙) · `dispatched_at` · `hbl`(통관 조회 번호) · `kr_courier`(`core/shipping_config.COURIERS` 키) · `kr_tracking_no`(마켓 발송처리용) · `memo`.

### 국내 배송 기록 (`/domestic-shipments`) — 2026-11-03

국내 택배 송장 1개 = 1건, 고객 주문 1건에 붙는다. 타오바오 구매기록 → 집운 기록 → **국내 배송 기록**. 권한 `order`. 화면: 판매 › 국내 배송 기록 (`/domestic`, 개발자 모드).

- **자동 생성**: 집운 기록에 `kr_tracking_no` 가 들어가면 (`source=jiyun`), 마켓 원본(네이버 `delivery.trackingNumber` · 쿠팡 `invoiceNumber`)에 송장이 보이면 (`source=market`). 지운 송장은 다시 만들지 않는다.
- **자동 갱신**: 주문 자동 수집(5분) 끝에 `refresh_domestic` — 마켓 발송처리(`market_courier` · `market_tracking_no` · `market_sent_at` · `market_wrong`), 배송 조회 tracker.delivery (`core/shipping_config.COURIERS[*].tracker`, 송장마다 30분에 한 번, 배송 완료 · 30일 지나면 그만).
- **상태** (`core/domestic_config.DOMESTIC_STATUS`): 배송 완료 > 배송 중(조회 단계 있음) > 마켓 발송처리 > 송장 나옴. `problem` · `cancelled` 는 사람이 정하고 자동 갱신이 덮지 않는다. PATCH 로 그 밖의 값을 보내면 자동 판정으로 돌아간다.
- **추적 기록**: OrderEvent `domestic_created` · `domestic_changed` · `domestic_deleted` (data.domestic_id, step `국내 배송`). 배송 조회 단계 자체는 남기지 않는다.

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/domestic-shipments?order_id=&status=&q=&limit=` | 목록 (`items`, `status`) — q 는 송장 |
| POST | `/domestic-shipments` | 직접 추가 `{order_id, courier?, tracking_no, memo?}` · 같은 주문 같은 송장 409 |
| GET | `/domestic-shipments/{id}` | 1건 (`domestic`) |
| PATCH | `/domestic-shipments/{id}` | `{courier?, tracking_no?, status?, memo?}` — 송장 · 택배사를 바꾸면 조회를 처음부터 |
| POST | `/domestic-shipments/{id}/refresh` | 지금 마켓 발송처리 · 배송 조회 |
| DELETE | `/domestic-shipments/{id}` | 소프트 삭제 (추적 기록은 남음) |

응답 `domestic`: `id, order{id, code, market, order_no, market_status, product_name, option_name, quantity}, jiyun_id, courier, courier_name, tracking_no, tracking_url, status, source, source_label, market_courier, market_courier_name, market_tracking_no, market_sent_at, market_wrong, market_match, track_state, track_state_id, track_location, track_last_at, track_events[{time, status, status_id, location, description}], track_error, tracked_at, delivered_at, memo, created_at, updated_at`


### 자사몰 분석 (`/shop-analytics`) — 2026-11-15

자사몰(eidofood.com) 방문 기록 + 결제 주문. 권한 `order`. 화면: 판매 › 자사몰 분석 (`/shop-analytics`).
- 방문 기록: SHOP-FE `src/lib/track.js` → SHOP-BE `POST /shop/track` → `shop.shop_event` (page_view · product_view · add_to_cart · begin_checkout · purchase). 봇 버림, IP 는 날짜별 소금 해시 16자만, 방문자 id 는 브라우저 무작위 값.
- 주문·매출은 `shop.shop_order` (status=paid, test=false) 가 원본.

| 메서드 | 경로 | 설명 |
| --- | --- | --- |
| GET | `/shop-analytics/digest?hours=6` | 최근 N시간(1~168) 유입 요약 (2026-11-18). 응답 `window{hours,from,to}, notable(둘러본 손님 · 바깥 유입 · 결제 있음), real{visitors, sessions, engaged, outside, product_views, carts, checkouts, orders, revenue, sources[]}, sessions[{at, source, pages, seconds, products[], cart, checkout, purchase, device, browser}], orders[], excluded{foreign, burst_bot, internal}, server{since_day, valid, crawler, invalid, top_invalid[]}`. 같은 내용을 `python -m scripts.shop_digest --hours 6 [--json]` 으로도 (6시간 점검 루틴) |
| GET | `/shop-analytics?from=&to=&all=` | KST 날짜 (없으면 최근 7일). **기본은 국내 손님만** — 해외 접속(country≠KR, 봇)과 우리 계정(이메일 @eidofood.com · 대표 id 3)으로 한 번이라도 로그인한 브라우저를 뺀다, `all=true` 면 전부 (2026-11-18). 응답 `range, filter{all, excluded_foreign, excluded_internal}, traffic{since, total, kinds{valid,crawler,invalid}, invalid_pct, days[{date,valid,crawler,invalid}], reasons[{key,name,hits}], agents[], crawlers[], paths[{path,hits}], countries[{code,hits}]} (서버가 받은 요청 — SHOP-BE traffic_hit, 필터와 무관, 2026-11-18), live(30분), total{visitors, sessions, views, views_per_session, bounce_pct, median_sec, orders, revenue, conversion_pct}, funnel[{key,label,sessions}], days[{date,visitors,views,orders,revenue}], sources[{name,sessions,visitors,carts,orders}], pages[{name,views}], products[{code,name,views,carts}], devices[{name,visitors}], browsers[...], tracking_since` |


### 최저가 경쟁 확인 대기열 (`/competitor-prices/queue` · `/watch`) — 2026-11-19
매일 점검 루틴이 '무엇을 먼저 볼지'를 DB 에서 읽는다. 루틴은 **queue 읽기 → 마켓 검색 → POST /competitor-prices/bulk 저장**만 한다 (세션 메모에 다음 차례 · 검색어 · 메모를 들고 다니지 않는다).

| 메서드 · 경로 | 권한 | 설명 |
|---|---|---|
| GET `/competitor-prices/queue?platform=coupang&limit=40&include_skipped=false` | 로그인 (API 키 가능) | 확인할 줄을 우선순위대로 |
| GET `/competitor-prices/watch?platform=` | 로그인 | 점검 설정 목록 |
| PUT `/competitor-prices/watch` | research | 점검 설정 넣기 (보낸 칸만) |
| POST `/competitor-prices/bulk` | research | 확인 결과 저장 — 이때 기준값(basis)을 같이 남겨 그 줄의 사유가 풀린다. 항목에 `vendor_ref` (판매자 상품 식별 캐시, 예: 쿠팡 `{productId, vendorItemId}`) 를 넣을 수 있다 |

표시 묶음 (`group` · `rank`, 정렬에는 안 씀): `order`(1, 24시간보다 오래 확인 안 했는데 그 뒤 그 마켓 주문 — 최근 3일) → `changed`(2, 화면 · 라벨 '수정', 확인 때 기준값과 지금 값이 다름: 판매가 · 원가(조사가 · 실구매가 · 운임) · 옵션명 · 상품명, 또는 그 뒤 새 옵션 · 새 마켓 등록 · 손으로 단 확인 필요 표시) → `new`(3, 확인 전) → `retry`(4, 지난번 not_found) → `watch`(5, lose · match) → `stale`(6, 오래된 순). 같은 순위 안에서는 주문 최근 순 / 확인 오래된 순.
기준값이 없는 옛 확인(11-19 이전 저장)은 판매가 · 옵션 수정 시각으로 대신 판정한다 (`detail` 에 '기준값 없는 옛 확인').
`skip_until`(보류)은 retry · watch · stale 에만 적용 — 주문 · 수정 · 신규는 보류 중이어도 올라온다.

**정렬 = 가중치 점수 높은 순 (2026-11-19 변경, 가중치는 BE `core/competitor_config.py` 한 곳)**: 점수 = 사유 + 경과 + 매출 + 경쟁.
- 사유 (확인 뒤 생긴 것, 저장하면 0): 주문 40 · 판매가 수정 35 · 확인 필요 표시 35 · 신규(확인 전·새 옵션·새 등록) 30 · 원가 수정 30 · 옵션·상품명 수정 20 · not_found 재시도 10. 여러 개면 가장 큰 값 + 나머지 각각의 절반.
- 경과 = 마지막 확인 뒤 경과일(소수) × 하루당 점수: match 3 · lose 3 · cheapest 이고 경쟁가와 차이 3% 안 3 · cheapest 2 · only_us 1. 확인 전은 0.
- 매출 = 그 판매처 최근 30일 주문(시험 제외) 1건당 5, 최대 20.
- 경쟁 = match 20 · lose 15 · cheapest(차이 3% 안) 10, + 최근 5회 history 에서 경쟁가 바뀜 10, + 경쟁자 구매대행 5.
- 제외 (`excluded`: `skip` 보류 중 — 새 사유가 없을 때만 · `user_check` 사람 확인 필요 · `fresh` 24시간 안 확인 + 새 사유 없음). 기본 응답에서 빠지고 `skipped` 에 수만, `include_skipped=true` 면 맨 뒤에 붙는다. `total` · `counts` 는 제외 뺀 수.
- 항목에 `score`, `score_breakdown: {reason, aging, sales, competition, total, note}` (note 예: "사유 order 40 + price 35½ · 경과 1.4일×2 · 30일 주문 13건 · 구매대행 +5"). `group` · `rank` 는 표시용으로 남김.
queue 응답:
```json
{"status": "success", "platform": "coupang", "generated_at": "2026-11-19 14:40", "total": 403, "skipped": 0,
 "counts": {"order": 3, "changed": 8, "new": 2, "watch": 25, "stale": 365},
 "order": ["order", "changed", "new", "retry", "watch", "stale"],
 "items": [{"rank": 1, "group": "order", "group_label": "주문 들어옴",
   "reasons": [{"code": "order", "label": "주문 들어옴", "detail": "2건 · 최근 OR-261119-0004 2026-11-19 14:11", "at": "2026-11-19 14:11"},
               {"code": "price", "label": "판매가 수정", "detail": "29,400원 → 27,900원"}],
   "product_id": 24, "code": "PR-…", "title": "…", "platform": "coupang", "option_id": 15, "option": "재스민차 500ml×15병",
   "competitor_id": 31, "query": "동방수엽 재스민 500ml", "query_source": "override|last|title",
   "search_note": null, "user_note": null, "needs_user_check": false, "skip_until": null, "skipped": false,
   "last_status": "found", "last_verdict": "match", "last_checked_at": "2026-11-18T05:12:00+00:00",
   "our_price": 27900, "min_price": 25100, "vendor_name": "…", "vendor_price": 26900, "vendor_ref": null}]}
```
reasons[].code: `order` · `price` · `cost` · `option` · `title` · `new_option` · `listing` · `flag` · `new` · `retry` · `watch` · `stale`

PUT `/competitor-prices/watch` 요청 (제품 × 판매처 × 옵션, 옵션을 비우면 제품 전체):
```json
{"product_id": 385, "platform": "coupang", "option_id": null,
 "query_override": "루이싱 동결건조 커피", "search_note": "원기탄 플랫화이트로는 안 나옴",
 "user_note": "같은 제품인지 확인 필요", "needs_user_check": true,
 "skip_days": 1, "flag_reason": "판매가 인상 — 다시 확인"}
```
- `skip_days` = 오늘(KST)부터 N일 보류, 0 = 해제 (`skip_until` 날짜로 직접 줘도 됨) · `flag_reason` = '확인 필요' 표시, 빈 문자열 = 해제. 표시는 그 뒤 확인 저장되면 저절로 풀린다
- queue 의 `query` 는 `query_override` → 지난번 검색어 → 제품명 순

## 30분 점검 규칙화 — 할 일 · AI 알림 · 소포 · 점검 상태 (2026-11-19, BE migration 50)

원칙: 루틴(AI)이 메모에 들고 다니던 상태('다음 차례', 'max 번호', '보고함·재보고 금지', 메모 태그 [집운결제 안내]·[退款 신청]·[추가 소포])를 DB 로 옮긴다. AI 는 할 일을 읽고 → 일하고 → 결과를 저장만 한다. 화면(오늘 할 일 · AI 알림)도 같은 API.

권한: `/ops/*` 는 order 권한 사용자 + **API 키 허용**(개인정보 없음). 소포 API 는 order(API 키 불가, 다른 주문 API 와 같음).

### GET /ops/tasks?include_test=false
`{generated_at, total, action(알릴 것 남은 action 수), counts:{type:n}, types:{type:{label,group,priority}}, items:[{type, label, group(action|wait), priority, order_ids, order_codes, target:{kind(order|purchase|bundle|jiyun|decl|bl|stock), id, code}, reason, detail, since?, due_on?, stage?, alerted?, seller_code?, stock_ids?}]}` — priority 순.

| type | 조건 (서버 계산) |
|---|---|
| claim | 진행 중 주문에 claim_type |
| confirm | 접수 · 발주확인 전 |
| naver_delay | 네이버 · 발주확인 · delay_requested_at 없음 · 마켓 송장 없음 (원본에 delayedDispatchReason 있으면 서버가 채우고 뺌) |
| import_decl | 수입신고 대기 B/L (`/import-declarations/pending` 과 같음) |
| import_status | 신고 sent · accepted · fix — 접수·수리·오류통보 확인 |
| cancel_followup | 최근 7일 취소 + 살아 있는 구매 + refund_status none + 재고 아님 + memo 에 [退款 없음 |
| purchase | 발주확인 + 구매·집운 기록 없음 (stock_ids = 쓸 수 있는 집운 재고) |
| jiyun_pay_notice | 묶음 open·confirmed · 소포 전부 입고(package_count 포함) · notified_at 없음 · 집운 기록 없음 |
| jiyun_pay_wait | 위와 같은데 안내함(notified_at) — 사용자 결제 대기 |
| invoice | 집운 출고 + 마켓에 국내 송장 없음 |
| deadline | 마켓 송장 없음 + 발송기한 D-3·D-1·지남 (`services/ops/deadline`), alerted = deadline_stage 가 이미 그 단계 이상. 테스트 주문 포함 |
| dispatch_check | 집운 결제됨(requested) · 출고 전 |
| stock_aging | 집운 재고 available 14일 넘음 |
| refund_wait | refund_status requested |
| cn_track | 구매 ordered·shipped (소포 있으면 'n/m 입고 · 남은 운송장'), 묶음 일부 입고 |

### AI 알림 — /ops/alerts
- `POST /ops/alerts {key, kind, title, body?, level?(info|action|blocked), order_codes?, target?, source?}` → `{new, alert}`. 열린 같은 key 면 new:false(count+1, last_at). 해결된 key 면 다시 열고 new:true. **루틴은 new=true 일 때만 사용자에게 보고.**
- key 규칙 `{kind}:{대상}[:{단계/숫자}]` — 예 `deadline_d3:OR-261116-000A`, `bundle_partial:PRE_LP000000001D:1/2`, `card_confirmed:purchase:65`.
- kind: order_new · purchase_blocked · alipay_low · login_needed · jiyun_pay_needed · bundle_partial · package_partial · jiyun_paid · dispatched · invoice_sent · import_sent · import_error · claim · refund · deadline_d3 · deadline_d1 · deadline_over · stock_aging · card_confirmed · other.
- `GET /ops/alerts?kind=&open=true&since=&q=&limit=` → `{items, total, kinds, levels}`. `PATCH /ops/alerts/{id} {resolved}`.
- 서버 코드: `services/ops/alerts.raise_alert(...)` (POST 와 같음), `resolve_key(key)`.

### 점검 상태 표시
- `POST /ops/orders/{id}/mark {delay_requested_at?, deadline_stage?(d3|d1|over|"")}` — 보낸 칸만.
- `POST /ops/bundles/{code}/notified {note?, notified_at?, clear?}` — 집운 결제 안내 보냄 표시 (jiyun_pay_notice → jiyun_pay_wait).

### 미국 구매(아마존) 기록 — /ops/us-purchases (2026-12-19, 테이블 us_purchase)
- `POST /ops/us-purchases {order_code, platform_order_no, asin?, item_usd?, ship_usd?, tax_usd?, total_usd?, eta?, note?}` → `{id, order_code}`. 같은 아마존 주문번호면 409. 기록하면 추적 기록 `purchase_created`(data.step '아마존 구매') + 단계 재판정(처리).
- `GET /ops/us-purchases?order_code=&order_id=` → `{items:[{id, order_id, order_code, platform, platform_order_no, asin, item_usd, ship_usd, tax_usd, total_usd, status(ordered|shipped|delivered|cancelled), eta, tracking_no, purchased_at}]}`. 주문 상세 금액 탭(구매 = item_usd + tax_usd, 운임비 = ship_usd, 달러 × 원/달러 × 1.015 추정)이 쓴다.
- 주문 `progress` (GET /orders · /orders/{id}): 미국 구매가 있고 집운 기록이 없으면 `{step 0~2, label(아마존 구매|아마존 배송|배송 완료), total 3, us: status, decl_missing, tracking, kr_courier, kr_tracking_no}`.
- `GET /orders` 목록 항목에 `source_country`(US·CN) · `source_platform`(amazon·taobao) — 판매자 코드 앞부분(제품 코드)으로 찾음, 못 찾으면 없음 (2026-12-19).
- `PATCH /ops/us-purchases/{id} {status?, carrier?, tracking_no?, hbl?, eta?, kr_courier?(COURIERS 키), kr_tracking_no?, note?}` → `{purchase, changed}`. 보낸 칸만. shipped/delivered 면 shipped_at·delivered_at 자동, 추적 기록 purchase_changed(step '아마존 배송' 또는 '국내 배송'), kr_tracking_no 가 들어오면 국내 배송 기록(source us) 생성. GET 응답에도 carrier · hbl · shipped_at · delivered_at · customs_status · customs_cleared_at · kr_courier · kr_tracking_no · note (migration 81).
- 통관: 서버 통관 조회(30분)가 발송된 미국 구매를 hbl → tracking_no → kr_tracking_no 순으로 UNI-PASS 조회, 잡힌 번호를 hbl 로. `GET /import-declarations/pending` 에 미국 B/L 도 (source amazon, us_purchase_ids, bl_confirmed, orders[].shipper_urls).
- 할 일(GET /ops/tasks): `us_track`(아마존 발송 전 · 국내 송장 없음), 국내 송장이 있고 마켓 송장 없으면 `invoice`(target.kind us_purchase).

### 구매 소포 · 환불 칸
- `GET /taobao-purchases/{id}/packages` → `{items, gate:{packages, arrived, need, complete}}`
- `POST /taobao-purchases/{id}/packages {tracking_no, courier?, status(shipped|arrived|problem), shipped_at?, arrived_at?, last_text?, memo?}` — 첫 추가면 구매의 기존 운송장도 소포 1 로 같이 남김.
- `PATCH /taobao-purchases/packages/{pid}` · `DELETE /taobao-purchases/packages/{pid}`.
- 규칙: 소포가 기록돼 있으면 **전부 입고 + 입고 수 ≥ package_count** 일 때만 구매가 arrived(서버가 맞춤). 일부만이면 shipped → 묶음 ready 안 됨. `PATCH /taobao-purchases/{id} {cn_status:"arrived"}` 는 덜 들어왔으면 409.
- 구매 새 칸(PATCH 가능): `cn_last_text`(마지막 물류 문구), `package_count`, `refund_status`(none·requested·success·rejected, requested/success 로 바꾸면 시각 자동), `refund_no`, `refund_cny`, `refund_requested_at`, `refund_done_at`. 응답에 `packages` 배열.
- 주문 새 칸: `delay_requested_at`, `deadline_stage`. 묶음 새 칸: `notified_at`, `notice_note`.

### 집운 동기화 (결제 후) — POST /ops/jiyun-sync (2026-11-19, migration 52 jiyun_trade)
- 권한 `/ops/*` 와 같음(API 키 허용). 루틴이 결제용 타오바오 탭에서 받은 JSON 을 그대로 넘긴다: `{orders: consolidationOrderList.json 의 data.secondConsoOrders, details: {tradeId: orderDetail.json 의 data}, traces: {tradeId: trace_detail.htm 글자}}`.
- 응답: `{seen, need_detail[tradeId], need_trace[tradeId], dispatched[{trade_id, lp_no, hbl, orders}], new_paid[{trade_id, lp_no, orders, receiver_check}], mismatch[...], unchanged, errors}` — 받는 사람 원본 없음.
- 서버 판단: 최근 30일 집운 주문 → LP(상세 lpNo · 묶음 jiyun_trade_id)로 우리 집운 기록과 맞춤. 已出库 + 우리 기록 requested → `jiyun_bundle_service.update_bundle(status dispatched, dispatched_at=트레이스 '包裹已出库' 시각(중국시), hbl=mailNos[0])` + 알림 `dispatched:{LP}`. 우리 기록 없음(닫힘·취소·환불 제외) → firstStageOrders 로 구매·주문 찾고 받는 곳(이름 + 주소 앞 두 토막) 비교 → `jiyun_trade.receiver_check` match·mismatch·unknown, 알림 `jiyun_paid:{LP}`(action) · `jiyun_paid:{LP}:mismatch`(blocked).
- 할 일 `jiyun_record`(action, 55): jiyun_trade 중 최근 14일 · 우리 집운 기록 없음. check-mode 급한 할 일에 포함.
- 집운 결제 전(판매처 발송 · 창고 입고 · 待集运)은 PC JSON 이 없어(mtop 서명 · 앱 전용) 물류 화면으로 본다.

## 알리페이 잔액 장부 — /alipay-balance (2026-11-20, migration 53)
- 목적: 즈푸바오(알리페이) 잔액에 위안을 충전한 환율을 적어 두고, 잔액 결제는 **선입선출**(오래된 충전부터)로 깎아 그 환율로 원화를 계산. 두 충전에 걸치면 깎은 위안 비율대로 (¥40×202 + ¥23×201).
- 권한 order + API 키 허용. `GET /alipay-balance` → `{start, balance_cny, balance_krw, avg_rate, lots[{id, topped_at, cny, krw, rate, is_opening, memo, left_cny}], items[{id, spent_at, cny, kind(purchase|jiyun|other), ref_id, label, krw, rate, allocations[{topup_id, cny, rate, krw}], short_cny}]}`.
- `POST /alipay-balance/topups {topped_at, cny, krw, is_opening?, memo?}` · `PATCH/DELETE /alipay-balance/topups/{id}` · `POST /alipay-balance/spends {spent_at, cny, memo}`(구매·집운 아닌 잔액 지출) · `DELETE /alipay-balance/spends/{id}`(직접 기록만) · `POST /alipay-balance/recompute`.
- 자동: 구매·집운 중 `pay_method=alipay` + `charged_source` 에 '잔액' + 결제 시각 ≥ 장부 시작(기초 잔액) → 결제 기록. 다시 계산하면 그 기록의 `charged_krw`·`charged_source`("알리페이 잔액 선입선출 ¥…×…")·`charged_status=settled` 를 고치고 FIN 지출을 다시 보냄. 구매·집운 저장 때마다 뒤에서 다시 계산(`alipay_ledger.kick`).
- 결제 시각보다 늦게 들어온 충전은 그 결제에 못 씀. 모자라면 `short_cny` + 마지막 충전 환율(없으면 202)로 임시 계산.
- 장부 시작: 2026-11-20 22:34 KST 기초 잔액 ¥639.72 (1위안 202원 가정). 그 전 결제는 예전 202원 규칙 그대로.

## 데이터베이스 — /product-db (2026-12-18, migration 76)
- 목적: 제품마다 업로드에 쓰는 자료(매입 링크 · 기록가격 · 실매입가 · 상표 · 바코드 · 고시정보 · 상세)가 있는지, 판매처(쿠팡 · 네이버 · 11번가 · G마켓·옥션 · 자사몰)마다 어디까지 올라갔고 왜 막혔는지 한 번에. 판정은 BE 요건표 `core/listing_requirement_config.py` 하나 (`services/product/readiness.py` 가 계산).
- 권한 research. 읽기 전용 화면 — 마켓에는 아무것도 보내지 않는다.
- `GET /product-db` → `{items[], counts{total, missing{자료 코드: 개수}, channels{판매처: {상태: 개수}}}, channels[{key,label}], materials[{key,label}], states[{key,label}]}`
  - `items[]`: `{id, code, title_ko, title_cn, photo_url, country, platform, link{url, platform, shop}|null(1순위 매입 링크), link_count, options, priced, price{currency, min, max}|null, costed(실매입가 있는 옵션 수), cost_diff_pct(기록가와 가장 큰 차이 %), last_cost_at, barcodes, measured, brand{id, name, tm_no, tm_office, tm_status, coupang_status} | {id:null, text(상세페이지 표기)} | null, detail(approved·review·null), notice_missing[], missing[자료 코드], channels{판매처: {state, reasons[]?, notes[]?, listed?, counts?}}}` — 빈 값은 빼고 보낸다.
  - 판매처 `key`: `coupang` · `naver` · `11st` · `esm`(G마켓·옥션 한 칸) · `shop`. `state`: `selling` · `pending` · `rejected` · `stopped`(올라가 있음) / `ready`(올릴 수 있음) / `blocked`(자료가 빠져 못 올림, `reasons`) / `na`(대상 국가 아님).
  - 자료 코드: `link1` · `link2` · `price` · `cost` · `brand` · `tm` · `barcode` · `notice` · `detail` · `measure`.
- `GET /product-db/{product_id}` → `{item}` — 위 항목 + `links[{survey_id, code, priority, url, platform, shop, date, prices{옵션 id: {currency, price}}}]` · `option_rows[{id, option1, option2, price{currency, price}, barcode, measures, last_cost, last_cost_currency, last_cost_at, last_purchase_id}]` · `listings{platform: [{id, no, status, url, title, listed_at, source, memo}]}` · `prices{platform: {n, min, max, in_band}}` · `blocks[{platform, option_key, reason, detail, source, seen_at}]` · `exports[platform]` · `brand` 전체(`name_zh, name_en, text, tm_app_no, tm_reg_no, tm_url`). 없는 제품 404.
- `POST /product-db/sync` → `{result}` — 다시 맞추기: 등록 장부 파일(`/private/market/st_sent.json` · `esm_sent.json` · `esm/prep.json` · `esm/prepopt.json`) → `market_listing(source='ledger')` · `listing_block`, 상표 연결(`product.brand_id`, 이름 정확 일치만), 최근 실매입가(`product_option.last_cost`), 조사 매입처 빈 칸. 우리 DB 만 고친다. 10분마다 자동(`auto_loop` 의 `product_db`, 장부가 바뀌었을 때만 · 실매입가는 6시간마다).
- 가격조사(`/price-surveys`) 칸 추가: `priority`(1~9, 기본 1 — 1 = 지금 사는 곳, 2 이상 = 차순위 매입 링크) · `source_platform` · `shop_name`. POST · PATCH 에서 받는다. 제품의 '최근 조사'(현재 원가 · 구매 링크)는 `priority` 가 작은 것부터 고르므로 차순위 조사는 현재 원가를 바꾸지 않는다. 주문 상세 `sourcing.backup_links[{survey_id, priority, url, shop_name, date, price_cny}]` = 대체 구매처(차순위 조사, 순위 순, price_cny 는 이 주문 옵션 1단위 환산가 · 없으면 null) (2026-12-29).
- (2026-12-18 추가) `channels[]` 에 등록 요건 정의: `{key, label, countries[], needs[](계산하는 요건 사유 글), soft[](알림), script[](등록 스크립트만 아는 요건)}`. 쿠팡 거절 목록(`cp_brand_blocked.txt`)은 `listing_block(source='cp_brand')` 로 들어와 막힌 사유에 보인다. 등록 금지 제품(`EXCLUDED_PRODUCTS`)은 마켓 전부에서 막힘.
- 마켓 등록 기록 `platform` 값에 `11st` · `gmarket` 이 장부에서 들어온다 (`source='ledger'`). G마켓 번호를 아직 모르는 줄은 `market_product_id = 'sent:{제품 id[:옵션 id]}'`.