# 2026 연말정산 환급 시뮬레이터

한국 직장인용 **2026년 귀속 연말정산 예상 환급액(추가납부액) 계산기**.
빌드 도구·외부 CDN 없이 `index.html` 한 파일로 동작하며, GitHub Pages에 그대로 올릴 수 있습니다.

- 라이브(배포 후): https://ehoondev.github.io/year-end-tax-calc/
- 제작: 2026-12-11 · 기준 세법: 2026년 귀속(2027년 1~2월 정산)

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체 (HTML·CSS·JS, 외부 요청 0건) |
| `preview.png` | Open Graph 이미지 1200×630 |
| `sitemap.xml`, `robots.txt` | 검색엔진 등록용 |
| `tests/verify.py` | 계산 엔진 + UI + 반응형 검증 (Playwright) |
| `tests/make_preview.py` | `preview.png` 재생성 |

## 계산 항목

**소득공제** — 근로소득공제(총급여 구간별, 한도 2,000만원), 기본공제(1인 150만원), 연금보험료공제(국민연금), 특별소득공제(건강보험·장기요양·고용보험), 신용카드 등 사용액(15/30/40%, 총급여 25% 문턱, 기본한도 300만·자녀 가산·추가한도), 주택청약(납입액 40%·300만 한도).

**세액공제** — 근로소득세액공제(55%/30%, 총급여별 한도 74만~20만원), 표준세액공제 13만원, 연금계좌(연금저축 600만·합산 900만, 16.5%/13.2%), 월세(총급여 8,000만 이하·연 1,000만, 17%/15%), 의료비(총급여 3% 초과분 15%), 교육비 15%, 기부금(1,000만까지 15%·초과 30%), 자녀세액공제(1명 25만·2명 55만·3명 이상 55만+40만).

**기납부세액** — 근로소득 간이세액표(100% 기준) 방식 자동 추정 또는 직접 입력. 최종적으로 `기납부 − (결정세액 + 지방소득세 10%)`으로 환급/추가납부를 표시합니다.

**12월 절세 액션** — 총급여 25% 문턱 진행률, 신용→체크카드 전환 효과, 연금저축·IRP 추가 납입(100만원·한도 채우기) 효과를 전체 재계산(diff)으로 산출합니다.

### 2026년 귀속 반영 사항
- 신용카드 등 소득공제 기본한도 자녀 가산(7,000만원 이하 300→350·400만원, 초과 250→275·300만원)
- 월세 세액공제 무주택 주말부부 배우자 각각 공제(부부 합산 1,000만원)
- 교육비 세액공제 자녀 소득요건 폐지, 9세 미만·초등 2학년 이하 예체능 학원비 포함
- 자녀세액공제 대상 9세 이상(2017년생 제외)
- 2026-12-02 국회 통과 개정안(월세 한도 1,400만원, 부양가족 소득요건 300만원 등)은 **2027년 귀속부터** 적용되어 계산에 넣지 않음

## 검증

```bash
cd projects/year-end-tax-calc
export PLAYWRIGHT_BROWSERS_PATH=/workspace/.cache/ms-playwright
export LD_LIBRARY_PATH=/workspace/.browserlibs/root/usr/lib/x86_64-linux-gnu:/workspace/.browserlibs/root/lib/x86_64-linux-gnu
python3 tests/verify.py          # 265개 항목
python3 tests/make_preview.py    # preview.png 재생성
```

`tests/verify.py`는 `index.html` 안의 `window.TaxCalc`(순수 계산 함수)를 브라우저에서 호출해, 파일 안에 독립적으로 구현한 파이썬 기준값과 16개 시나리오 × 14개 항목과 무작위 60건을 대조합니다. 이어 프리셋·토글·시뮬레이터·상세표·초기화, 390/768/1280 뷰포트 가로 오버플로, 콘솔 에러 0건을 확인합니다.

## 배포 절차 (GitHub Pages)

Pickle GitHub App에는 저장소 생성·Pages 활성화 권한이 없어 아래 순서가 필요합니다.

1. `github.com/new`에서 빈 Public 저장소 `year-end-tax-calc` 생성
2. 이 폴더(`index.html`, `preview.png`, `sitemap.xml`, `robots.txt`)를 `main` 브랜치로 푸시
3. Settings → Pages → Source `Deploy from a branch` / `main` / `/ (root)` → Save
4. `https://ehoondev.github.io/year-end-tax-calc/` HTTP 200 확인
5. Google Search Console·네이버 서치어드바이저에 사이트맵 제출, 색인 요청

## 주의

계산 결과는 입력값 기반 추정치입니다. 주택자금공제(대출이자), 노란우산공제, 중소기업 취업자 감면, 부녀자·한부모 추가공제, 난임·미숙아 의료비 우대공제 등은 반영하지 않았습니다. 실제 환급액은 회사 연말정산과 홈택스 간소화 자료로 확정됩니다.
