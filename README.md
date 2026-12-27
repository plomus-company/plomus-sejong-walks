# 세종 관광 탐험

[**세종에서 플레이하기 ↗**](https://plomus-sejong-walks.just-chord-2350.chatgpt.site/)　·　[장면 제안하기](https://github.com/plomus-company/plomus-sejong-walks/issues/new?template=place.md)　·　[지역 제작 노트](docs/LOCAL_GUIDE.md)　·　[전국 한 바퀴](https://plomus-seoul-walks.just-chord-2350.chatgpt.site/korea/)

세종의 정원과 호수, 둥근 다리에서 반복되는 모양을 찾아 도시의 하루를 게임에 담아 주세요.

## 인공지능 에이전트를 활용해서 우리 지역을 꾸며주세요!!!

동네에서만 볼 수 있는 풍경을 한 문장으로 들려주세요. 그림이나 코드가 없어도 좋습니다. 직접 본 순간을 설명해 주시면, 그 장면을 게임 속에서 어떻게 발견할지 함께 정할 수 있습니다.

아침부터 밤까지 세 장소를 걸어 보세요. 각 장소에서 보석 세 개를 모으고 타이밍을 맞춰 사진을 찍은 뒤 퀴즈에 도전합니다. 내 사진과 최고 별점은 현재 브라우저에 저장됩니다.

| 장소 | 지금 둘러볼 장면 | 함께 만들 아이디어 |
| --- | --- | --- |
| 국립세종수목원 | 아침 · 사계절꽃길 끝에 커다란 유리꽃이 피었어요. 사계절전시온실을 설계할 때 붓꽃에서 모양을 따왔대요. **기념품** 붓꽃 책갈피 | 온실의 꽃잎 |
| 세종호수공원 | 노을 · 호수에 노을이 번져요. 다섯 테마 섬 중 수상무대섬은 금강 물살에 매끈해진 조약돌을 본떴어요. **기념품** 조약돌 자석 | 호수 위의 무대 |
| 금강보행교 | 밤 · 이응다리의 위층에는 산책길이 있어요. 발밑으로는 자전거 전용도로가 이어져요. **기념품** 이응 배지 | 동그란 다리 그리기 |

### 첫 번째 제안 · 국립세종수목원

온실 윤곽과 꽃잎 모양을 나란히 놓고 유리면마다 반사색을 조금씩 달리해 주세요. 겹친 꽃잎 중 온실 지붕과 닮은 모양을 골라 책갈피에 남깁니다.

이 아이디어는 아직 제안 단계입니다. [세 장소의 연출과 완료 기준](docs/LOCAL_GUIDE.md)에서 마음에 드는 장면을 골라 주세요.

1. **주민과 여행자**는 [제안 양식](https://github.com/plomus-company/plomus-sejong-walks/issues/new?template=place.md)에 장소, 시간대, 기억에 남은 디테일을 적어 주세요.
2. **그림과 글을 만드는 분**은 직접 그린 스케치, 짧은 관찰 문장, 정답을 확인할 수 있는 퀴즈를 더해 주세요.
3. **개발자와 AI 에이전트**는 [참여 방법](CONTRIBUTING.md)과 [작업 지침](AGENTS.md)을 읽고 한 장면씩 변경해 주세요.

### AI 에이전트에게 건넬 첫 요청

> 세종 관광 탐험의 AGENTS.md와 docs/LOCAL_GUIDE.md를 읽어 줘. 국립세종수목원의 ‘온실의 꽃잎’ 한 장면을 맡아 줘. 온실 윤곽과 꽃잎 모양을 나란히 놓고 유리면마다 반사색을 조금씩 달리해 주세요. 먼저 관련 코드를 찾고 작은 변경으로 구현해 줘. 꽃과 온실이 한 시야에 들어오고 퀴즈가 장식에 가려지지 않아야 합니다. 기존 기록을 보존하고 빌드와 테스트 결과, 직접 확인하지 못한 부분을 알려 줘. 배포는 하지 마.

## 3D 재질과 모바일 화질

시작 화면의 화질 버튼을 누르면 자동, 절전, 높음 순으로 바뀝니다. 이 선택은 해당 지역의 브라우저에만 저장됩니다. 자동 모드는 그리는 데 걸린 시간에 따라 해상도를 낮추고, 안정된 뒤 천천히 회복합니다. 기기가 뜨겁거나 프레임이 끊기면 절전을 선택하세요.

직접 생성한 AI 재질 원본을 WebP 한 장으로 묶어 배포합니다. assets/surfaces.b64의 4×4 배치는 위에서부터 포장석·데크·흙길·풀, 화강암·현무암·석벽·목재, 기와·회벽·유리·물, 나일론·캔버스·가죽·이끼입니다. WebGL에서는 기본색과 표면 요철, 거칠기를 조절합니다. 소프트웨어 모드에서는 거리에 따라 무늬의 해상도를 조정합니다. 모델과 재질은 게임용으로 재구성했으며 실제 장소를 스캔한 자료가 아닙니다.

## 풍경 촬영

걷다가 카메라 아이콘 또는 P 키를 누르면 잠시 멈추고 보석을 숨깁니다. 화면을 끌어 풍경을 고르고 배율을 1배, 1.5배, 2배로 바꿔 보세요. 흰 셔터를 누른 뒤 미리보기에서 JPEG로 내려받거나 사진을 길게 눌러 저장하세요. 닫기나 Esc로 원래 자리와 시점에 돌아옵니다. 이 사진은 여권 기록과 별개입니다.

## 실시간 3D 산책

눈높이 1.62m에서 출발하는 1인칭 산책입니다. 실사진은 표지와 현장 자료에서 제공하며 실제 탐험에서는 시점에 맞춰 입체 공간을 그립니다. 지역 특색을 살린 게임용 지형과 건물이므로 실제 통행로, 지형 측량, 문화재 복원 자료와는 차이가 있습니다.

왼쪽 원을 움직이거나 WASD와 방향키로 경로 안에서 앞뒤와 좌우로 걸을 수 있습니다. 화면을 끌어서 둘러보세요. Q와 E로 좌우 회전하고 V로 걸음과 고정 모드를 바꿉니다. 고정 모드는 걸을 때의 상하·좌우 흔들림을 없앱니다. 정면 버튼으로 시선을 되돌리고, 자동 걷기 버튼이나 스페이스 키로 이동을 시작하고 멈춥니다. 보석을 수집하고 도착 후 화면을 끌어 촬영 각도를 정하세요. 흰 선이 노란 칸에 올 때 셔터를 누르면 현재 3D 구도가 여권 사진에 담깁니다.

## 내 컴퓨터에서 실행하기

Node.js 22, npm, Python 3, Bash가 있는 환경에서 이 저장소를 복제하고 루트에서 실행하세요.

```sh
npm ci
npm run build
npm test
python3 -m http.server 8000 --bind 127.0.0.1 --directory web
```

[로컬 게임 열기](http://127.0.0.1:8000) · 정적 배포 결과는 `web/`에 만들어집니다. 다른 지역 저장소는 필요하지 않습니다.

- [region.json](region.json)에 장소, 퀴즈, 기념품과 참고 자료가 있습니다. 정답 번호는 0부터 셉니다.
- [landscape.js](landscape.js)에서 모형을, [scene.js](scene.js)에서 장면과 카메라를 다룹니다. [fallback.js](fallback.js)도 함께 확인해 주세요.
- [game.js](game.js)는 이동, 촬영, 퀴즈, 저장을 담당합니다. [check.cjs](check.cjs)에서 플레이 흐름을 검증합니다.

## 운영 범위

이 저장소는 [세종 사이트](https://plomus-sejong-walks.just-chord-2350.chatgpt.site/) 전용입니다. 전국 목록은 사이트 사이를 이동하는 링크입니다. 저장 기록은 브라우저와 사이트별로 관리합니다. 병합한 변경은 운영자가 이 지역의 빌드만 검수해 따로 게시합니다. 자동 배포는 설정하지 않았습니다.

실제 길찾기용 지도가 아닌 탐험 게임입니다. [자료 출처와 창작 원칙](docs/LOCAL_GUIDE.md) · [Three.js 라이선스](THREE-LICENSE.txt)


## 현장 사진과 지형

산책로를 선택한 다음 현장 자료를 열면 실제 사진과 축소 지형, 저작자 정보를 볼 수 있습니다. 현장 사진은 각 장면의 촬영 대상이나 그 주변을 담고 있습니다. 실제 사진은 공공누리 또는 Wikimedia Commons 제공 축소본이며 원본을 열어 확인할 수 있습니다. 게임용 3D 모형과 보행 동선은 창작물입니다. 화면 비율에 맞춰 일부가 잘리거나 크기가 조정될 수 있습니다. JPEG 변환 및 크기 변경본에도 각 사진의 기존 라이선스를 유지합니다.

- 국립세종수목원 · 국립세종수목원4.jpg · 파란색 하늘 · CC BY-SA 3.0
  - https://commons.wikimedia.org/wiki/File%3A%EA%B5%AD%EB%A6%BD%EC%84%B8%EC%A2%85%EC%88%98%EB%AA%A9%EC%9B%904.jpg
  - https://creativecommons.org/licenses/by-sa/3.0/
- 세종호수공원 · Sejong lake park 190609 01.jpg · *Youngjin · CC BY-SA 3.0
  - https://commons.wikimedia.org/wiki/File%3ASejong_lake_park_190609_01.jpg
  - https://creativecommons.org/licenses/by-sa/3.0/
- 금강보행교 이응다리 · 이응다리 · 세종을 담다 2506230008 · 세종시문화관광재단 (2025, www.sjcf.or.kr) · 공공누리 제1유형
  - https://www.sjcf.or.kr/archv/www/view.do?archvSn=2506230008&key=2506240001
  - https://www.sjcf.or.kr/archv/content.do?key=2506230024

## 지형 자료와 이용 조건

### PLOMUS Korea Walks Engine 2.0 · 지형 업데이트

현장 자료에서 회전 막대를 움직이면 지표의 높낮이와 숲, 물, 건물 분포를 확인할 수 있습니다. 초록은 수목과 초지, 청록은 수역, 회갈색은 건물 또는 나지를 나타냅니다. 표시 비율은 65×65 격자점 기준입니다.

30 m 간격으로 1.92 km 사방을 추출해 원경에 적용했습니다. 산지·숲 코스 일부는 중심에서 뻗는 단면을 골라 경사를 줄이고 가상 보행에 반영합니다. 지표에는 수관과 건물이 포함됩니다. 게임의 거리, 고도, 교통수단은 연출이며 실제 길 안내나 출입 판단에 쓸 수 없습니다.

PLOMUS Korea Walks · 지표 및 토지피복 자료 / Terrain & land cover
게임용으로 영역을 잘라 재표본화했습니다. 지표고에는 나무와 건물이 포함됩니다. 실제 보행·항해에 사용할 수 없습니다.
Extracted and resampled for visualisation. Surface heights include trees and buildings. Not for navigation.

Copernicus DEM GLO-30 · 2021 AWS release
produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved.
The organisations in charge of the Copernicus programme by law or by delegation do not incur any liability for any use of the Copernicus WorldDEM-30.
https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/Data/DEM/resources/license/License-COPDEM-30.pdf

© ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium
Zanaga et al. (2022), ESA WorldCover 10 m 2021 v200 · https://doi.org/10.5281/zenodo.7254221
CC BY 4.0 · https://creativecommons.org/licenses/by/4.0/

No institutional endorsement is implied. Redistribution of the data, including modified forms, requires compliance with the respective licences. All subsequent users distributing or publicly communicating the DEM must retain its notices, disclaim liability, avoid implying endorsement and pass on these terms (Art. 6).
재배포하는 경우 각 원본 이용조건과 위 출처·면책 문구를 유지하세요. 공인·후원을 암시하지 말고 후속 배포자에게도 같은 의무를 전하세요.


## 기기에서 성능 확인하기

모바일 성능 검증 중입니다. 30~60 FPS와 초기 로딩 5초는 목표치입니다. 성능 기록의 complete는 모든 측정 구간에 유효한 프레임 표본이 있었다는 뜻입니다. 실제 기기와 네트워크 조건은 따로 기록해 주세요.

코스의 현장 자료를 열고 10초 측정을 누르세요. 첫 1초는 준비 시간이며 전 구간을 1인칭으로 측정합니다. 같은 코스와 화질에서 화면을 켜 둔 채 비교하세요. 다른 앱으로 전환하거나 화면 크기를 바꾸면 측정이 중단됩니다. 측정 중에는 내부 해상도를 유지합니다.

- FPS는 실제 화면 갱신 콜백의 빈도입니다. P95는 측정 구간의 95%가 이 시간 이내였다는 뜻입니다.
- 처리는 프레임을 만들고 그리기를 요청하는 데 쓴 시간의 중앙값입니다. WebGL의 GPU 완료 시간은 포함되지 않을 수 있습니다.
- 그 외는 다음 콜백까지의 나머지 시간에 대한 중앙값입니다. 화면 동기화, 브라우저 스케줄링, GPU 대기 등 여러 요인이 포함됩니다.
- 간격이 지나치게 불규칙하거나 표본이 적으면 경고를 표시하고 측정 결과로 화질을 낮추지 않습니다. 기록을 외부로 전송하지 않습니다.

## 지형에 맞춘 움직임과 경관

오르내리는 길에 맞춰 시선을 조절합니다.

## 여행 여권과 가상 체험

- 일반 산책을 시작하고 길가에 나타나는 붉은 꽃 도장에 다가가세요. 한 지역에서 처음으로 꽃 도장을 받으면 전국 여행 여권의 지역 먹거리 도감이 열립니다. 도감은 게임 속 수집 보상입니다.
- 여권에서 전국 여행 여권을 열고 기록을 가져갈지 선택합니다. 체크한 경우에만 다음 지역 주소의 #walks8= 뒤에 60개 코스의 촬영과 도장 여부를 30자리 16진수로 담습니다. 목적지에서 불러오기를 눌러 기존 기록에 합치세요. 공유한 링크를 가진 사람은 이 표시를 읽을 수 있습니다. 실제 사진과 별점은 원래 기기와 사이트에 남습니다.
- 시작 화면의 현장 자료에서 계절과 하늘, 빛을 조합해 보세요. 자전거와 케이블카, 일부 수변 코스의 유람선은 18초 동안 시점을 움직이는 가상 연출입니다. 해당 장소에서 이용 가능한 실제 교통편을 의미하지 않습니다.
- 구형 기기의 CPU 모드는 색 보정을 사용합니다. 입자 효과는 WebGL 환경과 화질에 따라 달라집니다. 산책 원경의 지표 표본 간격은 30m입니다. 정밀 측량도 또는 길 안내용 지도가 아닙니다.

### 모바일 검증

현장 자료에서 단일 10초, 연속 3회 또는 30분 측정을 선택하세요. 첫 1초를 제외한 후 1인칭 이동을 측정합니다. 측정 중에는 화면을 유지합니다. 다른 앱으로 전환하거나 화면 크기가 달라지면 중단합니다. 결과 저장을 누르면 구간별 FPS, P95 간격, CPU 처리 시간, 플랫폼 분류 및 해상도가 담긴 JSON 파일이 기기에 저장됩니다. 파일을 자동으로 전송하지 않습니다. 플랫폼 분류는 브라우저 정보에 따른 추정입니다. 유효 구간은 측정 간격을 확인하는 기준이며 30FPS를 보장하지 않습니다.

개발자는 [Three.js 인스턴스 처리](https://threejs.org/docs/pages/InstancedMesh.html)와 [WebGL 복구 이벤트](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/webglcontextrestored_event)를 참고하세요. 그림자를 갱신할 때는 원래의 전체 정적 물체를 복원하고 일반 프레임에서는 시야 밖의 물체와 아주 작은 물체를 제외합니다.

## Korea Walks 2.2 · 1인칭 탐험

산책, 사진 촬영, 탑승, 성능 측정에서 인물 모형을 제거했습니다. 산책 중 ◇ 옆 화살표와 거리는 앞으로 만날 보석을 안내합니다. 정면 버튼이나 R 키로 시선을 초기화합니다. 도착 사진은 걷던 자리에서 화면을 끌거나 방향키로 구도를 맞춥니다. 보석은 사진에 나오지 않습니다. 기존 여권, 도장과 사진은 같은 브라우저에서 유지됩니다.

## 2.2.1 · 주변광과 모바일 화질

장면을 만들 때 주변 건축물과 수목이 하늘을 가리는 정도를 계산해 표면 명암에 반영합니다. CPU 대체 화면에서도 태양 방향과 안개 농도를 반영하고, 가까운 표면을 부드럽게 표시합니다. 절전 모드에서는 고비용 필터를 생략합니다.

정지 중 의도적으로 낮춘 화면 갱신 빈도를 자동 화질 하락 판정에서 제외합니다. 시점이 바뀌지 않으면 수목 배치를 재사용합니다. WebGL과 CPU가 각각 필요한 재질 데이터만 유지합니다. 기존 1인칭 조작과 저장 형식은 그대로입니다.
