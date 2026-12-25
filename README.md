# 🧸 도도형제의 일상

4살·7살 두 아들 아빠가 직접 사보고 다녀온 것만 골라 기록하는 육아템·장난감 큐레이션 사이트 **도도형제의 일상**입니다. (이전 이름 '도도아빠의 일상' → 2026-12-13 '도도형제의 일상'으로 변경)

- 운영 주소: https://kkzon86-code.github.io/dodo-papa-daily/
- 개별 리뷰 페이지 (10개)
  - RC 마스터 팬텀 사이버트럭 (1:18 · 2.4GHz 무선조종 RC카) — https://kkzon86-code.github.io/dodo-papa-daily/items/rc-master-phantom-cybertruck.html
  - 레고 듀플로 10474 나의 첫 자동차 — https://kkzon86-code.github.io/dodo-papa-daily/items/lego-duplo-10474.html
  - 베이블레이드 X BX-34 코발트 드래군 2-60C (스타터) — https://kkzon86-code.github.io/dodo-papa-daily/items/beyblade-x-bx34.html
  - 포켓몬 스핀어택 배틀 슈팅 팽이 세트 (피카츄·이브이) — https://kkzon86-code.github.io/dodo-papa-daily/items/pokemon-spin-attack.html
  - 야야 밸런스 핸들카(블루) — https://kkzon86-code.github.io/dodo-papa-daily/items/yaya-balance-handle-car.html
  - 미미월드 뽀로로 코딩컴퓨터 — https://kkzon86-code.github.io/dodo-papa-daily/items/pororo-coding-computer.html
  - 레프리카 1:12 트레일러 RC — https://kkzon86-code.github.io/dodo-papa-daily/items/replica-heavy-truck-rc.html
  - 후이나 550HD RC 포크레인 — https://kkzon86-code.github.io/dodo-papa-daily/items/huina-550hd.html
  - 브루더 MAN 레미콘(BR02744) — https://kkzon86-code.github.io/dodo-papa-daily/items/bruder-man-mixer.html
  - 브루더 리페르 크레인(LTF 1045-4.1) — https://kkzon86-code.github.io/dodo-papa-daily/items/bruder-ltf1045.html

## 구조 (2026-12-13 개편)

메인은 **요약 카드 목록**, 상품마다 **개별 리뷰 페이지**가 따로 있습니다. 메인 카드의 사진·제목·`리뷰 상세 보기 →` 를 누르면 그 상품의 리뷰 페이지로 가고, `쿠팡 최저가 보기 ↗` 는 쿠팡 상품 페이지로 바로 넘어갑니다.

```
website/
  build_site.py            ★ 내용 원본 — 상품 데이터(ITEMS) + 페이지 생성기
  make_og.py               공유 미리보기(OG) 이미지 1200×630 생성
  index.html               (생성됨) 메인 목록 — 요약 카드 10개, 필터·연령·검색
  items/
    yaya-balance-handle-car.html  (생성됨) 야야 밸런스 핸들카(블루) 리뷰
    huina-550hd.html       (생성됨) 후이나 550HD RC 포크레인 리뷰
    bruder-man-mixer.html  (생성됨) 브루더 MAN 레미콘 리뷰
    bruder-ltf1045.html    (생성됨) 브루더 리페르 크레인 리뷰
  assets/site.css          공용 디자인(따뜻한 베이지·주황 톤, 브랜드 헤더·푸터)
  images/                  대표 사진(900×1200 · 1200×1600)과 640px 축소본, og-*.jpg(1200×630)
  videos/brueder-lt1045.mp4  크레인 실사용 영상 (720×1280 H.264, 11초)
  videos/episodes/         🎬 형제 에피소드 영상 (720×1280 H.264/AAC faststart, 10초)
    flu-shot-episode.mp4   첫 에피소드 '둘째의 독감 주사 대소동' (images/flu-shot-episode-poster.jpg 포스터)
  sitemap.xml, robots.txt  검색엔진용
  test_site.py             검증 697항목
  site_shots.py, make_preview.py, approval_shots.py, check_doc.py   캡처·점검용(사이트 동작과 무관)
```

빌드 도구는 필요 없습니다. 만들어진 HTML 은 CSS·사진 경로가 상대 경로라 `index.html` 을 더블클릭해도 그대로 열립니다.

## 1. 내용 고치기

`build_site.py` 위쪽 **`ITEMS`** 가 사이트 내용의 원본입니다. 고친 뒤 아래를 실행하면 메인·개별 페이지·사이트맵이 한 번에 다시 만들어집니다.

```bash
cd website && python3 build_site.py      # index.html, items/*.html, sitemap.xml 재생성
python3 make_og.py                       # 공유 미리보기 이미지 재생성 (사진·문구 바꿨을 때)
python3 test_site.py                     # 검증 (697/697 PASS 여야 함)
```

상품 하나에 들어가는 값:

```python
{
  "slug": "huina-550hd",              # 주소: items/huina-550hd.html (영문 소문자·하이픈)
  "cat": "toy",                       # 'toy'(장난감) | 'outing'(나들이) | 'gear'(육아템)
  "ages": ["4", "7", "together"],     # '4' | '7' | 'together' — 여러 개 OK
  "title": "상품 이름",                 # 개별 페이지 H1·검색 제목
  "short": "목록·이전/다음 카드에 쓰는 짧은 이름",
  "price": "쿠팡 97,380원 · 와우쿠폰가 78,380원 (2026.12 확인)",
  "verdict": "아빠 한줄평",             # 카드와 개별 페이지 상단에 그대로 나감
  "reason": "왜 추천하냐면",            # 개별 페이지 본문
  "caution": "주의할 점",               # 개별 페이지 본문
  "tags": ["후이나", "포크레인"],        # 검색에도 걸리는 키워드
  "url": "https://link.coupang.com/a/...",   # ★ 쿠팡 파트너스 링크
  "alt": "사진 설명(alt)",              # 접근성·검색
  "media": {"photo": "images/x.jpg", "photo_small": "images/x-640.jpg",
            "note": "2026.12 거실 촬영 · 4살 둘째 실사용",
            "video": "videos/x.mp4", "poster": "images/x-640.jpg", "duration": "11초"},  # video는 없으면 생략
  "specs": [("모델", "Huina 550HD"), ...],   # 6칸 권장
  "seo": {"title": "검색 제목", "desc": "검색·공유 설명", "og_title": "공유 카드 제목"},
}
```

- **새 리뷰 추가**: `ITEMS` 에 항목을 하나 더 넣고 사진을 `images/` 에 넣은 뒤 `make_og.py` 에 카드 한 줄 추가 → 빌드 → 배포. 이전/다음 카드는 자동으로 이어집니다.
- **아직 공개하지 않을 후보**는 `ITEMS` 아래 `DRAFTS` 에 제목만 적어 둡니다(화면에는 나가지 않습니다).
- **공정위 문구**(`DISCLOSURE`)는 메인 카드·개별 페이지 상단·하단·푸터에 자동으로 들어갑니다. **지우지 마세요.**

### 🎬 형제 에피소드 추가하기

아이가 말해준 하루 한 장면을 애니메이션으로 만들어 메인 `#episodes` 코너에 쌓습니다. 리뷰 카드와 별도로 세어집니다(필터·개수에 안 섞임).

1. 영상을 `videos/episodes/<id>.mp4` 로 넣고 웹용으로 맞춥니다.
   ```bash
   ffmpeg -i 원본.mp4 -c:v libx264 -profile:v high -preset veryslow -crf 23 \
     -pix_fmt yuv420p -c:a aac -b:a 128k -movflags +faststart videos/episodes/<id>.mp4
   ```
2. 대표 프레임을 포스터로 뽑습니다 → `images/<id>-poster.jpg` (720×1280).
   ```bash
   ffmpeg -ss 3.2 -i videos/episodes/<id>.mp4 -frames:v 1 -q:v 3 images/<id>-poster.jpg
   ```
3. `build_site.py` 의 `EPISODES` 에 한 건 추가 → `python3 build_site.py` → `python3 test_site.py` → 배포.
   ```python
   {"id": "flu-shot-episode", "no": "EP.01", "title": "둘째의 독감 주사 대소동",
    "age": "4살 둘째", "duration": "10초", "posted": "2026.12",
    "video": "videos/episodes/flu-shot-episode.mp4", "poster": "images/flu-shot-episode-poster.jpg",
    "alt": "…", "comment": "아빠 코멘트", "behind": "만든 방식 한 줄", "tags": ["독감주사", …]}
   ```

영상은 자동재생하지 않고 `controls playsinline preload="metadata"` + 포스터로만 띄웁니다(모바일 데이터 절약).

## 2. 개별 리뷰 페이지 구성

- 상단: `← 목록으로` · 홈/큐레이션/상품명 브레드크럼
- 좌측: 실사용 사진(크레인은 `📷 사진` ↔ `🎬 영상` 탭)
- 우측: 배지(실사용 리뷰·연령·카테고리) · 상품명 · 가격 · 아빠 한줄평 · 스펙 6칸 · **쿠팡 상품 상세페이지 보기 (최저가 확인)** 버튼
- 본문: 왜 추천하냐면 / 주의할 점 / 태그 / 하단 큰 쿠팡 버튼 + 파트너스 고지
- 하단: 이전·다음 리뷰 카드 2개
- 검색·공유용: `<title>` · `<meta name="description">` · OG/Twitter 카드(`images/og-<slug>.jpg` 1200×630) · 구조화 데이터(Review/Product)
- 모바일: 제목 → 사진 → 스펙 → 버튼 순서, 화면 아래 **쿠팡 최저가 확인** 고정 버튼

## 3. 배포

GitHub Pages(`main` 브랜치 루트)로 배포됩니다. `github-deploy/dodo-papa-daily/` 로 아래 파일을 동기화하고 push하면 1~2분 뒤 반영됩니다.

```bash
cd /workspace
rsync -a website/index.html website/items website/assets website/images website/videos \
      website/sitemap.xml website/robots.txt website/README.md github-deploy/dodo-papa-daily/
cd github-deploy/dodo-papa-daily
git add -A && git commit -m "상품별 개별 리뷰 페이지 3개 + 메인 요약 카드 개편"
git -c user.name=kkzon86-code -c user.email=kkzon86-code@users.noreply.github.com push origin main
```

## 4. 동작 검증 결과 (2026-12-17)

Chromium 실제 렌더링으로 **697개 항목**을 확인했습니다 (`test_site.py`, 697/697 PASS).

- 메인: 요약 카드 7개(사진·배지·가격·한줄평·태그), 카드 사진/제목 클릭 → 개별 페이지 이동(실제 클릭 확인),
  `리뷰 상세 보기 →` · `쿠팡 최저가 보기 ↗` 버튼, 제휴 링크 7개가 서로 다른 실제 `link.coupang.com` 주소
- 필터: 카테고리(전체 7 · 장난감 7, 나들이·육아템 자동 숨김), 연령(4살 7 · 7살 6 · 형제 같이 7), 검색 16종, 0건 빈 상태·초기화
- 개별 페이지 7개: 제목·설명·canonical·OG·구조화 데이터, H1·가격·한줄평·스펙 6칸·본문, 상·하단 제휴 버튼(`target=_blank`, `rel="nofollow sponsored noopener noreferrer"`), 공정위 고지, 이전/다음 카드
- 크레인 페이지: 사진↔영상 탭 전환·영상 로드(`controls playsinline preload=metadata`, poster)
- 링크 점검: 4개 페이지의 내부 링크·이미지·영상·CSS 참조 80개 모두 실제 파일로 연결(404 없음)
- 반응형: 데스크톱 3열 / 태블릿 2열 / 모바일 1열, 세 화면 모두 가로 스크롤 없음, 모바일 하단 고정 버튼이 본문을 가리지 않음
- 콘솔 오류 0건, 외부 네트워크 요청 없음(사이트 자체는 완전 자립형)

> 가격은 2026년 12월에 확인한 값입니다(포크레인 쿠팡 97,380원·와우쿠폰 78,380원, 레미콘 80,000~86,400원, 크레인 174,000원, 야야 밸런스 핸들카 공식몰 61,500원·정가 95,000원).
> 판매처 가격은 자주 바뀌니, 구매 전 링크에서 최종 금액을 확인해 주세요.

> 야야 밸런스 핸들카는 2026-12-22 쿠팡 상품 상세 URL(`https://www.coupang.com/vp/products/8809194216?itemId=25660187659&vendorItemId=92649912696`)을 쿠팡 파트너스 **간편 링크 만들기**로 뽑은 상품 상세 직행 단축 링크(`https://link.coupang.com/a/jF5lYXMq9A`, `lptag=AF1718806`)로 교체했습니다. (2026-12-17~22 사용한 검색 결과 링크 `https://link.coupang.com/a/jyuLHujvoW`와 파트너스 태그 없는 앱 공유 링크 `https://link.coupang.com/a/jF4Pg9J15M`은 대체됨)
> 뽀로로 코딩컴퓨터는 2026-12-22 주원 님이 폰 쿠팡 앱에서 보낸 공유 링크(`https://link.coupang.com/a/jF58tWFUvk`, `lptag=CFM24784750`)의 상품 상세 URL(`https://www.coupang.com/vp/products/7643635904?itemId=23786218947&vendorItemId=73447839194`)을 쿠팡 파트너스 **간편 링크 만들기**로 다시 뽑은 상품 상세 직행 단축 링크(`https://link.coupang.com/a/jF6fIwbXCC`, `lptag=AF1718806`)로 교체했습니다. (2026-12-15~22 사용한 `https://link.coupang.com/a/jvb8exob1M`은 대체됨)

> 포켓몬 스핀어택(피카츄·이브이 배틀 슈팅 팽이 세트)은 2026-12-23 추가한 7번째 리뷰입니다. `partners.coupang.com` 내부 상품 검색이 0건으로 막혀 **간편 링크 만들기**로 쿠팡 검색 결과 URL(`https://www.coupang.com/np/search?q=포켓몬 스핀어택`)의 파트너스 링크(`https://link.coupang.com/a/jIpy5KSyEC`, `lptag=AF1718806`)를 발급해 걸어 두었습니다. 2026-12-23 주원 님이 폰 쿠팡 앱에서 보낸 상품 공유 링크(`https://link.coupang.com/a/jIrhIyQbx6`, `lptag=CFM24784750`)의 상품 상세 URL(`https://www.coupang.com/vp/products/7490993749?itemId=27309763880&vendorItemId=95149679561`)을 **간편 링크 만들기**에 넣었지만, 쿠팡 파트너스가 “해당 상품은 법적으로 또는 판매자의 요청에 따라 파트너스 링크 생성이 제한된 상품입니다.”라고 거절해 상품 상세 직행 링크를 만들지 못했습니다. 같은 상품의 다른 옵션(`itemId=19585843311`)과 단품 피카츄(`products/7230330852`)도 같은 거절이었습니다. 두 번째 공유 링크(`https://link.coupang.com/a/jIsgip673I`, `lptag=CFM24784750`)도 같은 상품(`products/7490993749`)의 또 다른 옵션(`itemId=28195276769&vendorItemId=95149679564`)이어서 같은 거절이었고, 상품 ID만 넣은 주소도 마찬가지였습니다. 그래서 검색 결과 링크와 ‘검색 결과로 연결’ 안내 문구를 그대로 유지합니다.

> 베이블레이드 X BX-34 코발트 드래군 2-60C(스타터)는 2026-12-25 크리스마스 아침 추가한 8번째 리뷰입니다. 7살 형아가 선물로 받은 사진 4장과 7초 실사용 영상(720×1280, 1.76MB)을 넣었고, 박스 표기(左回転·6才以上·TAKARA TOMY) 기준으로 정리했습니다. 가격은 국내 정가 30,500원(영실업, 2024-09-25 발매) 대비 2026.12 확인 기준 쿠팡 22,680원·옥션 22,870원·가격비교 22,880~22,910원이었고, 롯데ON 38,600~39,600원·G마켓 글로벌매점 58,390원처럼 정가보다 비싼 곳도 있었습니다. `partners.coupang.com` 내부 상품 검색은 이번에도 0건이라 **간편 링크 만들기**로 쿠팡 검색 결과 URL(`https://www.coupang.com/np/search?q=베이블레이드X BX-34 코발트 드래군`)의 파트너스 링크(`https://link.coupang.com/a/jKQPtnpzj2`, `lptag=AF1718806`, 쿠키 `trac_lptag=AF1718806` 확인)를 발급해 걸어 두었습니다. 주원 님이 폰 쿠팡 앱에서 상품 공유 링크를 보내 주시면 상품 상세 직행 링크로 교체할 수 있습니다.

> 레고 듀플로 10474 나의 첫 자동차(LEGO DUPLO My First Creative Vehicles)는 2026-12-25 크리스마스 아침 추가한 9번째 리뷰입니다. 4살 둘째가 은색 캔디케인 선물 상자를 안고 웃는 사진(1200×1600·640×853, 모자이크 없음), 박스 뒷면 사진, 9.9초 실사용 영상(720×1280 H.264/AAC faststart, 2.77MB, 포스터 7.5초 지점)을 넣었습니다. 거실 크리스마스 트리 사진은 8번째 리뷰의 `images/beyblade-x-bx34-gift.jpg`와 같은 사진임을 확인해 그대로 재사용했습니다. 공식 제품명은 레고 듀플로 10474 나의 첫 자동차, 부품 42개·바퀴 베이스 3개, 대상 연령 1½세 이상(만 18개월 이상), 국내 정가 29,900원(2026.01 출시)입니다. 2026.12 확인 기준 쿠팡 23,920원(로켓배송·가격 추적 기준), G마켓 레고공식 26,020원, SSF SHOP 24,200원(쿠폰가·배송비 별도), 마켓컬리 25,415원(쿠폰가), 에누리 최저가 24,610원이었습니다. `partners.coupang.com` 내부 상품 검색은 이번에도 0건이라 **간편 링크 만들기**로 쿠팡 검색 결과 URL(`https://www.coupang.com/np/search?q=레고 듀플로 10474`)의 파트너스 링크(`https://link.coupang.com/a/jKUoOkHR6W`, 쿠키 `trac_lptag=AF1718806` 확인)를 발급해 걸어 두었습니다. 영상에는 4살 둘째만 나와 ‘4살 추천’ 배지만 달았고, 7살 형아와 함께 노는 장면이 없어 ‘형제 같이’ 배지는 붙이지 않았습니다.

> RC 마스터 팬텀 사이버트럭(RC MASTER PHANTOM CYBERTRUCK, 모델명 HAHA-TOY-RC MASTER)은 2026-12-26 오전에 추가한 10번째 리뷰입니다. 실물 구성 사진(IMG_5066, 1200×1600·640×853), 전면 LED 헤드라이트 점등 사진(IMG_5095, 1200×1600·640×853), 박스 사진(IMG_5064, 1200×900·640×480)을 넣었고 모두 모자이크 없음입니다. 영상은 2026-12-25 오후에 보내온 두 클립(IMG_5096 4.43초 + IMG_5099 2.07초)을 이어 붙여 **6.5초**, 720×1280 H.264/AAC faststart, 1.70MB, 회전 메타 제거로 만들었고 포스터는 2.2초 지점입니다. 박스 표기는 1:18 SCALE, 2.4GHz, 8+ AGES, 헤드라이트·리얼사운드·충전소모형, AA 건전지 조종기 2개·차량 3개 별도이며 고시 제조사는 XIANDAHUA TOYS(중국), 수입자는 하하컴퍼니, KC는 본품 CB064R4454-5001·송신기 R-R-HHC-HH-RC-CARTX·수신기 R-R-HHC-HH-RC-CARRX입니다. 가격은 2026.12 확인 기준 정가 32,000원, 쿠팡 24,800원(로켓배송), G마켓·이마트몰·롯데마트 24,900원(이마트몰 쿠폰가 21,920원), 에누리 최저가 23,650원(배송비 3,000원 별도)입니다. `partners.coupang.com` 내부 상품 검색은 `RC 마스터 팬텀 사이버트럭`·`팬텀 사이버트럭`·`사이버트럭 RC카` 모두 0건이었지만, 가격 추적 사이트 여러 곳에서 상품번호가 9268177231로 확인되어 **간편 링크 만들기**에 상품 상세 URL(`https://www.coupang.com/vp/products/9268177231`)을 넣어 상품 직행 파트너스 링크(`https://link.coupang.com/a/jMzn27ppRI`, 쿠키 `trac_lptag=AF1718806`·`trac_ctag=9268177231` 확인)를 발급해 걸어 두었습니다. 처음에는 영상에 나온 아이 한 명만 보고 ‘7살 추천’ 배지만 달았지만, 주원 님이 2026-12-26 오전 “둘째도 같이 놀앗고 둘째 선물이야…7살이 더 좋아한다”고 정정해 ‘4살 추천·7살 추천·형제 같이’ 배지와 본문(둘째 선물로 왔는데 형아가 더 좋아한다는 실사용 포인트)으로 고쳤습니다.

## 5. 다음 단계 아이디어

- 네이버 서치어드바이저에 `sitemap.xml` 제출 (개별 페이지가 검색에 잡히는 입구)
- 리뷰가 5개를 넘으면 장난감·나들이 카테고리 페이지(`/toys/`, `/outing/`)로 목록 분리
- 카카오톡 공유 미리보기는 `images/og-<slug>.jpg`(1200×630)로 이미 맞춰 둠 — 문구만 바꾸려면 `make_og.py`
- 방문자 분석: Google Analytics 또는 네이버 애널리틱스 코드 삽입
