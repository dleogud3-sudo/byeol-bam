# Star Eater Night 무기별 효과음 설계표 (2027-01-02)

대표님 지시: 기체마다 뽑아준 무기 이미지마다 효과음도 다 다르게, 레이저는 지직거리는 전기음. Claude는 아래 표 그대로 구현하고, 동봉 MP3 27종은 방향 확인용 샘플이다. 포털 제출본은 코드 합성음 반려 가능성을 피하려면 실제 오디오 파일(mp3/ogg)로 넣고, 공개 링크/미니앱은 WebAudio 합성으로 같은 파라미터를 재현해도 된다.

## 공통 규칙
- 동시 재생 상한: 일반 무기 6, 합체 3, 궁극기 1. 같은 소리 쿨다운 45~90ms, 피치 랜덤 ±4%로 반복 피로 감소.
- 볼륨: 일반 발사 0.16~0.24, 합체 0.26~0.34, 궁극기 0.38~0.48, 블랙홀 방어막 루프 0.10~0.14. BGM 덕킹은 궁극기/무전 때 0.08.
- 레이저 계열은 고주파 피크를 낮추고 중음역 배음 + 미세 크랙클(지직)로 선명하게. 뿅뿅 금지.
- M 음소거 시 BGM·효과음·무전 전부 차단. 적 탄 소리는 아군과 확실히 다르게 낮고 둔탁하게.

## 기체 5종 전용 무기
| 파일 | 무기 | 길이 | 소리 설계 (WebAudio 재현 파라미터) |
|---|---|---|---|
| ship1_pulse_dart_laser.mp3 | #1 스텔스 쌍열 펄스 다트 | 0.22s | saw 2400→700Hz + square 4800→1400Hz, 노이즈 25%, 크랙클 8%, 빠른 감쇠. 지직거리는 고속 레이저 |
| ship2_crescent_blade.mp3 | #2 델타 공전 초승달 날 | 0.38s | tri 900→2600Hz 상승 스윕 + sine 1800→5200Hz, 노이즈 35%. 베는 휘익 |
| ship3_prism_beam.mp3 | #3 코어 링 프리즘 빔 | 0.55s | sine 1320Hz 고정 + 1980→2640Hz + 660→990Hz 화음, 크랙클 2%. 맑은 공명 빔 |
| ship4_rail_slug.mp3 | #4 트윈 레일 슬러그 | 0.48s | sine 180→45Hz 저음 펀치 + 30ms 뒤 saw 3000→500Hz, 노이즈 50%. 묵직한 레일건 |
| ship5_phoenix_feather.mp3 | #5 피닉스 불꽃 깃털 | 0.58s | tri 700→1800Hz + 80ms 뒤 sine 1050→2200Hz, 노이즈 45%. 불꽃 휘날림 |

## 증강·공통 무기
| 파일 | 무기 | 길이 | 소리 설계 |
|---|---|---|---|
| weapon_spread_shot.mp3 | 확산탄 | 0.22s | square 1600→500Hz 2연발 40ms 간격, 크랙클 6% |
| weapon_homing_missile.mp3 | 유도탄 | 0.70s | saw 300→900Hz + sine 90→160Hz, 노이즈 65%. 추진 연기감 |
| weapon_lantern_wave.mp3 | 등불 파동 | 0.60s | sine 520→780Hz 부드러운 파동 |
| weapon_mirror_clone_shot.mp3 | 거울 분신 사격 | 0.32s | tri 2000→900Hz + 70ms 뒤 2400→1100Hz 에코 |
| weapon_carrier_fighter.mp3 | 등불 함재기 출격 | 0.45s | saw 800→1600Hz + 100ms 뒤 1000→1800Hz, 노이즈 50% |
| weapon_gravity_well.mp3 | 중력 우물 | 0.90s | sine 220→55Hz 하강 + tri 440→110Hz. 빨려드는 저음 |
| weapon_ion_storm.mp3 | 이온 폭풍 | 0.60s | saw 2800→900Hz + square 5600→1800Hz, 크랙클 18%. 강한 지직 |
| weapon_dark_matter_veil.mp3 | 암흑물질 장막 | 0.70s | sine 330→165Hz, 노이즈 35%. 어둡고 먹먹하게 |
| weapon_solar_wind.mp3 | 항성풍 항해 | 0.65s | tri 600→1200Hz + sine 1200→2400Hz, 노이즈 60%. 바람 궤적 |
| weapon_overload_core.mp3 | 과부하 코어 | 0.50s | saw 140→70Hz + square 2800→700Hz, 크랙클 10~12%. 반응로 과열 |

## 합체·초월
| 파일 | 무기 | 길이 | 소리 설계 |
|---|---|---|---|
| fusion_galaxy_fireworks.mp3 | 은하수 불꽃놀이 | 0.80s | tri 900→2400Hz 상승 + 180ms 뒤 sine 150→60Hz 폭발 |
| fusion_moonhalo_blackhole.mp3 | 달무리 프리즘/블랙홀 | 1.10s | sine 440→55Hz + tri 880→220Hz 긴 하강. 중력 붕괴 |
| fusion_thunder_meteor.mp3 | 천둥 유성우 | 0.72s | saw 2000→300Hz 크랙클 20% + 120ms 뒤 sine 120→50Hz |
| fusion_supernova_lantern.mp3 | 초신성 등불 | 1.00s | sine 523→1046Hz + 150ms 뒤 sine 90→40Hz 대폭발 |
| fusion_mirror_legion.mp3 | 거울 군단 | 0.48s | tri 사격 4연발 60ms 간격, 피치 점층 |
| fusion_starlight_fleet.mp3 | 별빛 함대 | 0.62s | saw 출격음 4연발 90ms 간격 |

## 필살기·빅뱅·방어막
| 파일 | 무기 | 길이 | 소리 설계 |
|---|---|---|---|
| ult_solar_explosion.mp3 | 태양 폭발 | 1.20s | sine 160→35Hz + saw 2400→400Hz 크랙클 8% |
| ult_comet_bombardment.mp3 | 혜성 폭격 | 1.02s | saw 1200→300Hz 낙하음 5연발 130ms 간격 |
| ult_galaxy_beam.mp3 | 은하 빔 | 1.00s | saw 110Hz 고정 + square 2200Hz + sine 4400Hz, 크랙클 6~10%. 지속 지직 빔 |
| ult_big_bang.mp3 | 빅뱅 | 1.60s | sine 90→28Hz + saw 3000→300Hz + sine 523→2093Hz 상승 화음 |
| ult_supermassive_blackhole.mp3 | 초거대 블랙홀 | 1.50s | sine 330→40Hz + tri 660→80Hz 긴 흡입 |
| blackhole_shield_loop.mp3 | 최종 합체 블랙홀 방어막 | 1.20s 루프 | sine 196Hz + tri 392Hz + sine 98Hz, 약한 감쇠로 루프 가능. 회전 애니메이션과 동기화, 적 흡입 시 피치 +10% |

## Claude 구현 메모
1. 카드 아이콘/발사체 이미지와 파일명을 1:1로 매핑할 것. 무기 레벨이 오르면 피치 +2%/레벨, 합체 시 저음 레이어 추가, 초월 시 크랙클/화음 레이어 추가.
2. 발사 순간(머즐), 비행, 적중을 분리하면 더 좋다: 적중음은 같은 파일의 마지막 30% + 짧은 노이즈 버스트로 재사용 가능.
3. 실제 폰 스피커에서 저음(45Hz 이하)은 안 들리므로 90~180Hz 배음을 항상 함께 넣을 것 (위 표에 반영됨).
