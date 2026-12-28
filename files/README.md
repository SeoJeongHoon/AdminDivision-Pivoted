# 행정구역 데이터 목록

행정구역 데이터가 정리된 `.csv` 및 `.tsv` 데이터 파일 모음입니다.

## 기준 안내

- **단위 (`O` / `X`):**
  - `O`: 하위항목에 행정구역 단위(`시`, `군`, `구`, `읍`, `면`, `동`, `리` 등)가 포함된 경우
  - `X`: 하위항목에 행정구역 단위가 포함되지 않은 경우
- **갱신 (`O` / `X`):**
  - `O`: 행정구역 개편·변경 사항이 생기면 최신 기준으로 갱신하는 데이터
  - `X`: 생성 시점 기준을 유지하며, 행정구역 개편이 아닌 오탈자·오류 정정만 반영하는 데이터
- **종류 (`ct` / `t`):**
  - `ct`: `.csv`와 `.tsv`가 한 세트로 제공되는 경우
  - `t`: 값에 쉼표(`,`)가 포함되어 `.tsv` 단독으로 제공되는 경우

## 파일 목록

| 파일명 | 단위 | 설명 | 갱신 | 종류 |
| :--- | :---: | :--- | :---: | :---: |
| `CHN_Prefecture_latest` | O | 중국 지급 행정구역 | O | ct |
| `DEU_Kreisebene_latest` | O | 독일 군급시와 군 | O | ct |
| `ESP_Provincia_latest` | X | 스페인 도 | O | ct |
| `FRA_Departement_latest` | X | 프랑스 데파르트망 | O | ct |
| `GBR_CeremonialCounty_latest` | X | 영국 의전주 | O | ct |
| `ITA_Provincia_latest` | X | 이탈리아 도 | O | ct |
| `JPN_Municipality-SiKuChoSon_latest` | O | 일본 시구정촌 | O | ct |
| `JPN_Ryoseikoku_1869` | O | 일본 오기팔도 율령국 | X | ct |
| `JPN_Submunicipality-Ku_latest` | O | 일본 행정구 | O | ct |
| `KOR_Municipality-BuGun_1914` | O | 한국 1914년 개편 직후 부군 | X | ct |
| `KOR_Municipality-BuGun_1914_hanja` | O | 한국 1914년 개편 직후 부군 한자로  | X | ct |
| `KOR_Municipality-Gun_1895` | O | 한국 23부제 시행 직후 군 | X | ct |
| `KOR_Municipality-SiGunGu_latest` | O | 한국 기초자치단체 | O | ct |
| `KOR_Municipality-SiGunGu_latest_latin` | O | 한국 기초자치단체 로마자로 | O | ct |
| `KOR_NpMunicipality-SiGun_latest` | O | 한국 이북5도 시군 | O | ct |
| `KOR_NpTownship-EupMyeonDong_latest` | O | 한국 이북5도 읍면동 | O | ct |
| `KOR_Submunicipality-SiGu_latest` | O | 한국 행정시와 일반구 | O | ct |
| `KOR_Township-EupMyeonDong_latest` | O | 한국 읍면동 | O | ct |
| `KOR_Township-Myeon_1914` | O | 한국 1914년 개편 직후 면 | X | ct |
| `KOR_Village-DongRi_latest` | O | 한국 동리 | O | ct |
| `MNG_Sum_latest` | O | 몽골 솜 | O | ct |
| `RUS_FederalSubject_latest` | O | 러시아 연방주체 | O | ct |
| `TWN_Township-ShihCyuJhenSiang_latest` | O | 대만 시구진향 | O | ct |
