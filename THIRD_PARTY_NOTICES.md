# Third-party notices

스나이퍼 듀얼은 아래 외부 구성 요소를 사용합니다. 이 구성 요소들은 각자의 라이선스를 따르며, 저장소의 LICENSE(모든 권리 보유)는 이 구성 요소들에는 적용되지 않습니다.

## three.js (r128)
- 용도: 3D 렌더링 엔진 (cdnjs에서 불러옴, 파일을 저장소에 포함하지 않음)
- 라이선스: MIT License (Copyright © 2010-2021 three.js authors)
- 출처: https://github.com/mrdoob/three.js
- MIT 라이선스 전문: https://github.com/mrdoob/three.js/blob/r128/LICENSE

## three.js GLTFLoader, SkeletonUtils (r128)
- 용도: 사람 모델 불러오기와 복제 (jsDelivr에서 불러오고, 연결이 안 될 때를 위해 assets/lib에 사본 포함)
- 라이선스: MIT License (three.js와 동일)

## MakeHuman 저격수 모델 (assets/sniper_m.glb, assets/hero_m.glb, assets/hero_f.glb, 초상화 assets/hero_m.png, assets/hero_f.png)
- 용도: 적 저격수의 몸, 그리고 고를 수 있는 두 주인공(케인, 스칼렛)의 몸, 얼굴, 머리카락, 옷, 신발과 시작 화면 초상화
- 주인공은 이 게임을 위해 새로 만든 캐릭터로, 옷 색(가죽 재킷, 위장복)·머리색·수염·모자·탄창 주머니는 직접 칠하고 만든 것입니다
- 제작: MakeHuman 커뮤니티의 MPFB(Blender 확장)로 생성, makehuman_system_assets_cc0 자료 사용
- 라이선스: MakeHuman으로 만든 모델과 CC0 자료집은 CC0 1.0 (상업적 사용 가능) — https://www.makehumancommunity.org/content/license_explanation.html
- 작업복 색은 위장 무늬로 다시 칠했습니다. MPFB 프로그램 자체(GPL)는 게임에 포함되지 않습니다.

## 마켓 장비 사진 (assets/market/*.webp)
- 용도: 마켓과 시작 화면 화기 카드의 장비 사진. 흰 촬영 배경을 지우고 크기를 줄였습니다(게임 속 이름은 가상의 이름입니다)
- 라이선스: 모두 퍼블릭 도메인(미국 연방정부 직원이 업무로 찍은 사진 등) — Wikimedia Commons
- 레인저 M7 (bolt): XM2010 November 2010 — https://commons.wikimedia.org/wiki/File:XM2010_November_2010.jpg
- 섀도우 S9 (supp): M110 Semi-Automatic Sniper System, Thomas Alvarez (U.S. National Guard) — https://commons.wikimedia.org/wiki/File:191004-Z-XK920-1023_-_M110_Semi-Automatic_Sniper_System_(Image_1_of_12).jpg
- 타이탄 50 (heavy): M107/M82A1 Long Range Rifle, U.S. Air Force — https://commons.wikimedia.org/wiki/File:M107-M82A1_Long_Range_Rifle_(7414625614).jpg
- ATLAS HD 스코프 (scope): M107 사진에서 스코프 부분만 잘라냄, Thomas Alvarez (U.S. National Guard) — https://commons.wikimedia.org/wiki/File:191003-Z-XK920-1047_-_M107_.50_Caliber_Sniper_Rifle_(Image_5_of_14).jpg
- IR-7 망원경 (ir): Land Warrior PVS-14 Night Vision Device — https://commons.wikimedia.org/wiki/File:Land_Warrior_PVS-14_Night_Vision_Device.jpg
- 방탄조끼 (vest): MultiCam IOTV — https://commons.wikimedia.org/wiki/File:MultiCam_IOTV.jpg
- 헬멧 (helmet): Ops-Core FAST helmet, Jane Benson (U.S. Army) — https://commons.wikimedia.org/wiki/File:Ops-Core_FAST_helmet.jpg

## Barlow Condensed (글꼴)
- 용도: 숫자·나침반·조준경 표시 글꼴 (Google Fonts에서 불러옴, 파일을 저장소에 포함하지 않음)
- 라이선스: SIL Open Font License 1.1
- 출처: https://fonts.google.com/specimen/Barlow+Condensed

## Noto Sans KR (글꼴)
- 용도: 본문·버튼 글꼴 (Google Fonts에서 불러옴, 파일을 저장소에 포함하지 않음)
- 라이선스: SIL Open Font License 1.1
- 출처: https://fonts.google.com/specimen/Noto+Sans+KR

SIL Open Font License 1.1 전문: https://openfontlicense.org/open-font-license-official-text/

그 밖의 그래픽(도시, 건물, 물탱크, 게임 속 저격총, 쌍안경, 총알, 하늘, 효과음, 아이콘)은 코드로 직접 만든 것으로, 위의 마켓 사진 말고는 외부 이미지, 3D 모델, 음원 파일을 쓰지 않습니다.
