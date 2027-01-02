# Korea Projection

## 📢 Korea Projection 개발을 계속합니다 (2027-01-02)

12월 28일에 개발을 종료한다고 알렸지만, **개발을 계속하기로 했습니다.** 혼란을 드려 죄송합니다.

- **1.8.2를 쓰고 계시면** 그대로 쓰세요. HMG-API도 지우지 마세요. 1.8.2에 필요합니다.
- **USB Wi-Fi 동글을 쓰시면** 다른 무선 패키지로 옮기지 마세요. `wireless.projection`과 `projection.carplay-aa`에는 동글 드라이버가 없어 무선 연결이 안 될 수 있습니다.
- **이미 새 패키지로 옮겨 잘 쓰고 계시면** 되돌리지 않으셔도 됩니다. 새 패키지에 대한 문의는 [NEMESIS](https://github.com/xwtk/hmg_nemesis)에 남겨 주세요.

다음 버전은 **2.0.0**입니다. HMG-API 없이 NEMESIS의 무선 패키지와 함께 쓰고, 한국 차에 필요한 동글 지원과 계기판 길안내를 더하는 방향으로 준비하고 있습니다. 아직 차에서 시험하기 전이라 내용은 바뀔 수 있고, 공개 날짜는 정하지 않았습니다. 1.8.2에서 옮기는 방법은 2.0.0과 함께 안내하겠습니다.

[카카오톡 오픈채팅방](https://open.kakao.com/o/p58zKvWi)은 NEMESIS 한국 사용자 커뮤니티로 계속 운영됩니다. Korea Projection 질문과 제보는 [GitHub 이슈](https://github.com/StopDragon/korea-projection/issues)로 남겨 주세요.

<br>

> [!NOTE]
>
> 동글이 필요하신 분은 [아래 쿠팡 링크](#usb-wi-fi-동글)로 구매해 주시면 일정액을 수수료로 제공받습니다. 개발에 큰 응원이 됩니다.
>
> 퇴근 후와 주말에 만들고 있습니다. [GitHub Sponsors](https://github.com/sponsors/StopDragon) 후원은 시험용 부품을 사는 데 씁니다.
>
> [![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%ED%9B%84%EC%9B%90%ED%95%98%EA%B8%B0-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/StopDragon)

### 후원해 주신 분 💖

아이리어펠님 · Brant님 · 전기차좋아님 · 9c님 · 춘삼님 · 루넨님 · 녹미님 · 부르릉님<!-- sponsors --><!-- sponsors -->

<br>

한국 현대·기아 내비(Gen5W 헤드유닛)에서 **무선 카플레이**와 **무선 안드로이드 오토**를 쓸 수 있게 해 주는 NEMESIS 패키지입니다.

- 한국 5W 펌웨어에서는 wifi 모듈을 사용할 수 없어 무선 카플레이 혹은 무선 안드로이드 오토를 무선으로 사용할 수 없습니다.
- HMG-API 무선 모드와 그 차의 지도도 **자동으로 설치**하므로 HMG-API 앱에서 따로 설정하지 않아도 됩니다.

> ⚠️ 취미 목적으로 개발된 차량 소프트웨어를 바꾸는 일입니다. 모든 책임은 설치하신 차주 본인에게 있습니다.
<br>

## 지원 차량

**✅ 확인 67종** (현대 그랜저·쏘나타·아반떼·싼타페·팰리세이드·투싼·캐스퍼·벨로스터 N·코나·아이오닉·아이오닉 5·아이오닉 6·포터2·베뉴·스타리아, 기아 니로·K5·K7 프리미어·K8·쏘렌토·스팅어·K3·쏘울 부스터 EV·셀토스·스포티지·EV6·카니발·레이·모하비, 제네시스 G70) · **🧪 시험 중 2종**. 연식·동력(가솔린·하이브리드 등)이 다르면 따로 셉니다.

목록에 없는 한국 차(`*.KOR.*`)도 설치하면 **자동으로 시도**합니다. 

<details>
<summary><b>차종별 지원 목록 펼치기</b></summary>

**현대**

| 차종 | 연식·세부 | 코드 | 상태 |
|---|---|---|---|
| 그랜저 | 2021 2.5 가솔린 (IG PE) | `IGPE` | ✅ 확인 ([#70](../../issues/70)) |
| | 2021 3.0 LPI (IG PE) | `IGPE21` | ✅ 확인 ([#71](../../issues/71)) |
| | 2022 하이브리드 (IG PE) | `IGPE21HEV` | ✅ 확인 ([#324](../../issues/324)) |
| | 2020 하이브리드 (IG) | `IGPEHEV` | ✅ 확인 ([#72](../../issues/72)) |
| 쏘나타 | 2021 하이브리드 (DN8) | `DN822HEV` | ✅ 확인 ([#67](../../issues/67)) |
| | 2021 하이브리드 (DN8) | `DN8HEV` | ✅ 확인 ([#515](../../issues/515)) |
| 벨로스터 N | 2021 (JS) | `JSN` | ✅ 확인 ([#73](../../issues/73)) |
| 팰리세이드 | 2019 (LX2) | `LX2` | ✅ 확인 ([#74](../../issues/74)) |
| | 더 뉴 팰리세이드 2023 (LX2 PE) | `LX2PE` | ✅ 확인 (무선 안드로이드 오토, USB Wi-Fi 동글로 무선 카플레이, [#554](../../issues/554), [#736](../../issues/736)) |
| 아이오닉 | 2020 플러그인 하이브리드 (AE PE) | `AEPEPHEV` | ✅ 확인 ([#59](../../issues/59)) |
| | 2019 하이브리드 (AE PE) | `AEPEHEV` | ✅ 확인 (내비 `V038 260404`에서 확인, [#303](../../issues/303)) |
| 아이오닉 5 | 2022 (NE) | `NEEV` | ✅ 확인 ([#301](../../issues/301)) |
| 아이오닉 6 | 2023 (CE) | `CEEV` | ✅ 확인 (무선 안드로이드 오토, [#522](../../issues/522)) |
| 아반떼 | 2021 가솔린 (CN7) | `CN7` | ✅ 확인 ([#124](../../issues/124)) |
| | 2021 하이브리드 (CN7) | `CN7HEV` | ✅ 확인 ([#103](../../issues/103)) |
| | 2022 하이브리드 (CN7) | `CN7HEV22` | ✅ 확인 ([#516](../../issues/516)) |
| | 2023 하이브리드 (CN7 PE) | `CN7HEVPE` | ✅ 확인 (USB Wi-Fi 동글로 무선 카플레이, [#520](../../issues/520)) |
| | 2024 (CN7 PE) | `CN7PE` | ✅ 확인 (USB Wi-Fi 동글로 무선 카플레이·안드로이드 오토, [#519](../../issues/519)) |
| | N 2021 (CN7 N) | `CN7N` | ✅ 확인 ([#299](../../issues/299)) |
| 싼타페 | 2021 (TM PE) | `TMFL` | ✅ 확인 (무선 안드로이드 오토, [#104](../../issues/104)) |
| | 2022 하이브리드 (TM PE) | `TMHEV` | ✅ 확인 ([#513](../../issues/513)) |
| 캐스퍼 | 2021 (AX1) | `AX1` | ✅ 확인 ([#105](../../issues/105)) |
| 쏘나타 | 2021 2.0 가솔린 (DN8) | `DN8` | ✅ 확인 ([#127](../../issues/127)) |
| | 2022 (DN8) | `DN822` | ✅ 확인 ([#233](../../issues/233)) |
| 투싼 | 2021 하이브리드 (NX4) | `NX4HEV` | ✅ 확인 ([#125](../../issues/125)) |
| | 2021 가솔린 (NX4) | `NX4` | ✅ 확인 (순정 핫스팟을 쓰는 차, [#126](../../issues/126)) |
| 코나 | 2021 EV (OS) | `OSEV` | ✅ 확인 ([#227](../../issues/227)) |
| | 2020 하이브리드 (OS) | `OSHEV` | ✅ 확인 (무선 안드로이드 오토, [#304](../../issues/304)) |
| 포터2 | 2022 EV (HR) | `HREV22` | ✅ 확인 (순정 핫스팟을 쓰는 차, [#517](../../issues/517)) |
| | 2024 EV (HR) | `HREV24` | ✅ 확인 (USB Wi-Fi 동글로 무선 카플레이, [#230](../../issues/230)) |
| 베뉴 | 2021 (QX) | `QX21` | ✅ 확인 (내비 `V038 260604`에서 확인, [#658](../../issues/658)) |
| | 2025 (QX) | `QX23` | 🧪 시험 중 ([#307](../../issues/307)) |
| 스타리아 | 2023 카고 (US4) | `US4` | ✅ 확인 (USB Wi-Fi 동글로 무선 안드로이드 오토, [#527](../../issues/527)) |

**기아**

| 차종 | 연식·세부 | 코드 | 상태 |
|---|---|---|---|
| 니로 | 2020 하이브리드 (DE PE) | `DEPEHEV` | ✅ 확인 (개발 차, 무선 안드로이드 오토, [#64](../../issues/64)) |
| | 2020 플러그인 하이브리드 (DE) | `DEPEPHEV` | ✅ 확인 (무선 안드로이드 오토, [#65](../../issues/65)) |
| | 2023 하이브리드 (SG2) | `SG2HEV` | ✅ 확인 ([#78](../../issues/78)) |
| | 2021 EV (DE) | `DE22EV` | ✅ 확인 (무선 안드로이드 오토, [#309](../../issues/309)) |
| | EV (DE) | `DE_E_22` | ✅ 확인 (무선 안드로이드 오토, [#309](../../issues/309)) |
| | 2023 EV (SG2) | `SG2EV` | ✅ 확인 (순정 핫스팟을 쓰는 차, [#128](../../issues/128)) |
| K5 | 2020 하이브리드 (DL3) | `DL3HEV` | ✅ 확인 ([#66](../../issues/66)) |
| | 2020 가솔린 (DL3) | `DL3` | ✅ 확인 (무선 안드로이드 오토, [#130](../../issues/130)) |
| | 2022 하이브리드 (DL3) | `DL3HEV22` | ✅ 확인 (무선 안드로이드 오토, [#135](../../issues/135)) |
| | 2022 가솔린 (DL3) | `DL322` | ✅ 확인 (무선 안드로이드 오토, [#226](../../issues/226)) |
| K7 프리미어 | 2021 (YG) | `YGPE` | ✅ 확인 ([#79](../../issues/79)) |
| | 2019 하이브리드 (YG PE) | `YGPEHEV` | ✅ 확인 ([#80](../../issues/80)) |
| 쏘렌토 | 2022 하이브리드 (MQ4) | `MQ422HEV` | ✅ 확인 ([#76](../../issues/76)) |
| | 2022 디젤 (MQ4) | `MQ422` | ✅ 확인 ([#134](../../issues/134)) |
| | 2021 하이브리드 (MQ4) | `MQ4HEV` | ✅ 확인 (무선 안드로이드 오토, [#97](../../issues/97)) |
| | 2021 가솔린·디젤 (MQ4) | `MQ4` | ✅ 확인 ([#300](../../issues/300)) |
| K3 | BD PE | `BDPE` | ✅ 확인 ([#60](../../issues/60)) |
| K8 | 2023 하이브리드 (GL3) | `GL3HEV` | ✅ 확인 ([#69](../../issues/69)) |
| | 2023 2.5 가솔린 (GL3) | `GL3` | ✅ 확인 (무선 안드로이드 오토, [#68](../../issues/68)) |
| EV6 | 2022 (CV) | `CVEV` | ✅ 확인 ([#63](../../issues/63)) |
| 스포티지 | 2020 가솔린 (NQ5) | `NQ5` | ✅ 확인 (USB Wi-Fi 동글로 무선 카플레이, [#77](../../issues/77)) |
| | 2022 하이브리드 (NQ5) | `NQ5HEV` | ✅ 확인 ([#514](../../issues/514)) |
| | 2022 가솔린 (NQ5) | `NQ5` | ✅ 확인 (내비 `55W_M V039 260902`에서 확인, [#484](../../issues/484)) |
| 스팅어 | 2021 (CK PE) | `CKPE` | ✅ 확인 ([#61](../../issues/61)) |
| | 마이스터 2022 (CK PE) | `CKPE22` | ✅ 확인 ([#228](../../issues/228)) |
| 쏘울 부스터 | 2019 EV (SK3) | `SK3EV` | ✅ 확인 ([#129](../../issues/129)) |
| 셀토스 | 2020 (SP2) | `SP221` | ✅ 확인 ([#229](../../issues/229)) |
| | 2022 (SP2) | `SP222` | ✅ 확인 ([#305](../../issues/305)) |
| | 2023 PE (SP2 PE) | `SP2PE` | ✅ 확인 ([#518](../../issues/518)) |
| 카니발 | 2022 (KA4) | `KA422` | ✅ 확인 ([#232](../../issues/232)) |
| | 2021 (KA4) | `KA4` | ✅ 확인 (무선 안드로이드 오토, [#302](../../issues/302)) |
| 레이 | 2022 (TAM) | `TAM22` | ✅ 확인 (내비 `V038 260604`에서 확인, [#234](../../issues/234)) |
| | 2023 (TAM PE) | `TAMPE` | ✅ 확인 (USB Wi-Fi 동글로 무선 카플레이, [#306](../../issues/306)) |
| 모하비 | 더 마스터 2022 (HM) | `HM22` | 🧪 시험 중 ([#231](../../issues/231)) |
| | 더 마스터 2021 (HM) | `HM21` | ✅ 확인 ([#308](../../issues/308)) |

**제네시스**

| 차종 | 연식·세부 | 코드 | 상태 |
|---|---|---|---|
| G70 | 2021 (IK FL) | `IKFL` | ✅ 확인 (순정 핫스팟을 쓰는 차, [#225](../../issues/225)) |
| | 2024 (IK PE) | `IKPE2` | ✅ 확인 (USB Wi-Fi 동글로 무선 카플레이·안드로이드 오토, [#691](../../issues/691)) |

**상태 뜻**
- ✅ **확인:** 차주 제보로 **무선 카플레이 또는 무선 안드로이드 오토 연결**을 확인한 차입니다. 계기판 안내 같은 부가 기능의 문제는 차종 이슈에서 따로 고칩니다.
- 🧪 **시험 중:** 설치하면 무선 설정을 시도하지만, 아직 무선 카플레이·안드로이드 오토 연결이 확인되지 않은 차입니다. 되든 안 되든 [제보](docs/car-report-guide.md)해 주세요.
- **순정 핫스팟을 쓰는 차:** 내비에 무선 카플레이용 핫스팟이 원래 들어 있어, Korea Projection이 그 핫스팟을 쓰는 차입니다. 순정 상태로 무선 카플레이가 되는 차라는 뜻은 아닙니다.

</details>

내 차에서 되는지 알려 주시면 지원 목록에 추가합니다. [차량 제보 양식](../../issues/new?template=car-report.yml)으로 올리시면 **같은 차종의 [차종별 제보 이슈](https://github.com/StopDragon/korea-projection/issues?q=label%3A%22%F0%9F%93%8C+%EC%B0%A8%EC%A2%85+%EC%9D%B4%EC%8A%88%22)로 자동으로 모입니다.** 설치 방법 같은 질문은 [설치·사용 질문](../../issues/new?template=question.yml)으로 받습니다.

작동 여부를 떠나 꼭 제보를 해주세요.
[내 차 제보 가이드](docs/car-report-guide.md)대로 USB를 꽂고 Launch 화면의 **[제보 파일 만들기]**를 눌러, USB의 `KoreaProjection-report` 폴더 안 **파일 3개**를 내 차종 이슈에 댓글로 보내 주세요. 된다고 알려 주시면 그 차를 **✅ 확인됨**으로 올리고, 안 되면 파일 속 기록으로 원인을 찾습니다.

<br>

### USB Wi-Fi 동글

내비에 Wi-Fi 부품이 없거나 모종의 이유로 Wi-Fi 칩이 켜지지 않는 차는 **USB Wi-Fi 동글로 무선 프로젝션을 쓸 수 있습니다.** 아래 동글만 지원합니다. ipTIME AX900MINI는 1.8.2 베타 2부터 씁니다.
순서는 의미 없습니다. 아무거나 구입하셔도 무방합니다.

- **1.8.0부터** 씁니다. 상태 화면 "고급"에서 **USB Wi-Fi 동글 사용**을 켜고, 시동을 끈 사이에 동글을 꽂아 둔 채 시동하세요. 동글은 꽂아 두고 쓰면 됩니다.
- 동글을 쓰는 동안 유선 프로젝션을 쓰려면 동글 사용을 끄세요.

| A3000MINI | Archer T3U | NX-AC1300 | AX900MINI | Archer T3U Nano |
|:---:|:---:|:---:|:---:|:---:|
| ✅ 지원 | ✅ 지원 | ✅ 지원 | ✅ 지원 | ✅ 지원 |
| <a href="https://link.coupang.com/a/iXNYt01jtk" target="_blank" referrerpolicy="unsafe-url"><img src="https://image12.coupangcdn.com/image/affiliate/banner/cf9de031daec3c9a00fdcb347efbaea8@2x.jpg" alt="ipTIME 내장안테나, A3000mini, 1세트" width="120" height="240"></a> | <a href="https://link.coupang.com/a/iXN1dqkVMa" target="_blank" referrerpolicy="unsafe-url"><img src="https://image7.coupangcdn.com/image/affiliate/banner/69b6862cd8ced409fc2fa16ad3f57934@2x.jpg" alt="티피링크 AC1300 미니 MU MIMO USB 무선 랜카드, 1개, Archer T3U" width="120" height="240"></a> | <a href="https://link.coupang.com/a/iXN7tgiIou" target="_blank" referrerpolicy="unsafe-url"><img src="https://img2c.coupangcdn.com/image/affiliate/banner/b4114151589e2d58e37e4b71dea9654b@2x.jpg" alt="넥시 802.11ac 듀얼밴드 내장안테나 USB 3.0 무선랜카드, NX-AC1300, 1개" width="120" height="240"></a> | <a href="https://link.coupang.com/a/iXNKblfKgu" target="_blank" referrerpolicy="unsafe-url"><img src="https://image5.coupangcdn.com/image/affiliate/banner/2b7c1942b78b15ba5a47df55c914ebd8@2x.jpg" alt="ipTIME 무선랜카드, 1개, AX900MINI" width="120" height="240"></a> | <a href="https://link.coupang.com/a/iXOccLXJf2" target="_blank" referrerpolicy="unsafe-url"><img src="https://image1.coupangcdn.com/image/affiliate/banner/aff79e464105b5aaf675f9d31fa78dcf@2x.jpg" alt="티피링크 AC1300 MU-MIMO USB 어댑터, Archer T3U Nano, 1개" width="120" height="240"></a> |

> 이 링크를 통해 구매하시면, 개발자가 소정의 수수료를 쿠팡에게 제공받습니다. 개발에 큰 도움이 됩니다.

<br>

## 질문·제보는 GitHub에서, 사용자끼리 이야기는 오픈 카톡방에서

- **공식 질문과 차량 제보·버그 신고는 GitHub 이슈로만 받습니다.** [차량 제보](../../issues/new?template=car-report.yml)와 [설치·사용 질문](../../issues/new?template=question.yml) 양식을 써 주세요.
- **사용자끼리 이야기하는 곳:** [NEMESIS 한국 사용자 커뮤니티 오픈 카톡방](https://open.kakao.com/o/p58zKvWi).
- 사용 후기와 팁을 나누는 방입니다. 제작자가 답하는 공식 창구가 아닙니다.
- 카톡방에 올린 질문·제보는 처리하지 않습니다. 기록이 남지 않고 제보 파일을 확인할 수 없기 때문입니다. 도움이 필요하면 GitHub 이슈로 올려 주세요.
<br>

## 필요한 것

1. **NEMESIS** 1.17.2 이상
2. **HMG-API** 1.1.0 (**더 높은 버전으로 올리지 마세요.** HMG-API가 NEMESIS와 함께 쓰는 것을 더는 확인하지 않기로 했습니다([HMG-API 공지](https://github.com/Open-HMG/HMG-API/discussions/444)). 1.1.0 다음 버전은 이 패키지에서 확인하지 않았습니다.)
3. **Korea Projection** (이 패키지)

나머지는 Korea Projection이 알아서 갖춥니다.
- **HMG-API 무선 모드**(1.7.4부터 이름 `Korea Projection: Wireless CarPlay + Android Auto`, 1.7.3까지는 `Wireless CarPlay + Android Auto`로 보입니다. HMG-API 공식 모드와 헷갈리지 않게 이름을 바꿨습니다): 없으면 설치하고, 이 패키지가 넣은 모드가 예전 판이면 새 판으로 바꿉니다. 차주가 일부러 지우거나 꺼 둔 것은 다시 설치하지 않습니다.
- 넣는 무선 모드는 HMG-API 공식 모드에 한국 차를 더한 **"한국 차 빌드"**입니다. HMG-API 공식판에 한국 차 지원이 아직 없기 때문입니다([VysseCodes/HMG-API#22](https://github.com/VysseCodes/HMG-API/pull/22)). 공식판이 지원하면 공식 모드로 옮깁니다.
- Korea Projection을 삭제하면 함께 설치했던 무선 모드도 지웁니다.

`wireless.projection` 패키지는 **필요 없습니다.** 설치되어 있으면 먼저 삭제해 주세요. **1.8.1부터는** `wireless.projection`·`projection.tbt`·`enhanced.projection`이 깔려 있으면 NEMESIS가 영어 한 줄(`install blocked …`)로 설치를 거절합니다. 같은 순정 파일을 서로 바꿔 꼬이는 것을 막으려는 것입니다. 그 패키지를 먼저 지우고 재부팅한 뒤 설치하세요. 거절되면 쓰시던 Korea Projection은 그대로 남습니다.

<br>

## 설치

처음이시면 **[설치 가이드](docs/install-guide.md)**를 따라 하세요. 포맷부터 폰 연결, 잘 안 될 때까지 한 단계씩 적었습니다.

1. USB를 **FAT32**로 포맷합니다(32GB 이하 USB 권장).
2. [릴리스](../../releases/latest)에서 **`korea-projection-가장 최신 버전-usb.zip`**을 받습니다.
3. 압축을 풀고, 풀린 폴더 **안에 있는 것**을 USB **맨 위**에 복사합니다.
   ```
   USB
   ├─ NEMESIS.data
   ├─ README.txt
   └─ packages
       └─ korea.projection.zip   ← 이 파일은 압축을 풀지 마세요
   ```
4. 내비 화면이 다 뜬 뒤 USB를 꽂고, 설치할지 물으면 **예**를 누릅니다.
5. USB를 빼고 **3~5분 기다립니다.** 이 동안 재부팅하지 마세요.
   - NAV 버튼을 3번 연속 눌러 NEMESIS Manager에서 이 패키지(Korea Projection: Wireless for Korean Cars)의 **Launch**를 누르면 설치 진행 막대와 알림이 보입니다(뜰 때까지 약10초 소요).
   - "설정을 마쳤습니다" 알림이 뜨면 **내비를 재부팅합니다**. ([자세히](docs/install-guide.md#내비-재부팅하는-법)). 시동만 끄면 내비가 꺼지지 않을 수 있습니다.
6. 폰에서 무선 카플레이(또는 무선 안드로이드 오토)를 연결합니다.

예전 버전에서 업데이트할 때도 같은 방법으로 설치하면 됩니다. 단 **1.8.2는 1.7.3 이상(1.8.0·1.8.1, 1.8.2 베타 포함)에서만 바로 업데이트**됩니다. 1.7.2 이하는 먼저 삭제 → 재부팅 → 설치하세요([업데이트하는 법](docs/install-guide.md#업데이트하는-법)).

1.8.2에서 1.8.1로 되돌릴 때는 **재부팅한 뒤** 1.8.1을 설치하세요. 동글을 쓰는 차는 재부팅 없이 설치하면 내비 Wi-Fi와 동글이 겹칠 수 있습니다.

NEMESIS Manager의 Package Store에 올라간 버전은 최신이 아닐 수 있습니다. 최신 버전은 위 방법대로 릴리스의 USB 묶음으로 설치하세요.

<br>

## 상태 확인과 제보

NEMESIS Manager → My Packages → **Korea Projection: Wireless for Korean Cars** → **Launch**를 누르세요.

- 내비 화면에 **상태 화면**이 뜹니다. 제목의 숫자가 설치된 판입니다(예: Korea Projection 1.7.3).
  - 맨 위에 한 줄 판정이 색으로 나옵니다(초록: 준비됨/연결됨, 노랑: 확인 필요, 빨강: 문제). 1.7.3부터는 "Wi-Fi를 켜는 중", "Wi-Fi 부품이 없어…", "설치 중입니다" 같은 판정과 남은 재부팅 횟수도 여기에 나옵니다. 준비되면 "무선 카플레이·안드로이드 오토 준비됨.", 연결되면 "무선 카플레이 연결됨, 안드로이드 오토 준비됨"처럼 카플레이와 안드로이드 오토를 한 줄로 알려 줍니다. Wi-Fi는 하나라서 한쪽이 연결되면 다른 쪽은 "준비됨"으로 보입니다.
  - 그 아래에 **요약 3줄**(설치 / 무선 Wi-Fi / 폰 연결)이 나오고, 자세한 상태표는 "자세히(제보용)" 아래에 있습니다.
  - 노란 **알림** 줄에는 설치 중 안내가 나옵니다(이번 부팅, 최근 30분 안의 것). 아이폰이 붙지 않으면 노란 안내 줄에 "아이폰이 차 Wi-Fi에 오지 않습니다…" 또는 "폰이 차 Wi-Fi에 연결됐지만 카플레이가 시작되지 않았습니다. 내비를 재부팅해 주세요."가 나옵니다.
- 오른쪽 **QR을 폰 카메라로 찍으면** 내용이 채워진 [차량 제보](../../issues/new?template=car-report.yml) 양식이 열립니다. 제출하면 같은 차종 이슈로 자동으로 옮겨집니다. 차종과 결과만 고르고 제출하면 됩니다.
  - 설치 중이거나 재부팅이 필요할 때는 QR 대신 "제보 QR은 설정이 끝난 뒤 Launch를 다시 누르면 나옵니다."가 나옵니다.
- **[지금 재부팅]** 버튼은 늘 **[제보 파일 만들기]** 옆에 있습니다. 차를 세운 상태에서만 누르세요. 설치 중이면 "설정을 마무리하는 중입니다. 잠시 뒤 다시 눌러 주세요.", 켜진 지 3분이 안 됐으면 "3분 안에 재부팅을 반복하면 HMG-API가 무선 기능을 끕니다. 내비가 켜지고 3~5분 뒤에 다시 눌러 주세요."가 나옵니다. **재부팅을 짧게 여러 번 하지 말고 3분 넘게 켜 두세요**(HMG-API 부팅 보호, [자세히](docs/install-guide.md#내비-재부팅하는-법)).
- 폴더 안 파일 3개를 [내 차 제보 가이드](docs/car-report-guide.md)대로 내 차종 이슈에 첨부해 주세요.

  
<br>

## 알아 두실 점


- 설치 뒤 약 5분 동안 재부팅하지 마세요.
- 차 설정에서 ADB TCP가 켜져 있으면 HMG-API가 경고를 띄웁니다. 이 패키지는 `192.168.43.x` 대역을 써서 영향이 없었습니다.
- **계기판 안내의 한계:** 계기판·HUD 길안내는 **폰의 지도 앱이 보내 주는 정보까지만** 나와서 순정 내비와 똑같지는 않습니다. 폰이 보내는 것은 다음 회전의 종류·방향·남은 거리·도로 이름 정도라, 지하차도·고가차도 구분, 일부 갈림길(Y자)·회전교차로 모양, 방면 표시는 순정과 다르거나 안 나올 수 있습니다. **지도 앱마다 보내는 정보가 달라서**(애플 지도·T맵·카카오내비·네이버 지도·구글 지도) 같은 길도 앱에 따라 그림이 다르고, 앱이 안내를 보내지 않으면(정차 중, 앱·iOS 판에 따라) 나오지 않습니다. 순정과 다르게 나오는 곳은 **지도 앱 이름, 어떤 길(지하차도·회전교차로 등), 그때 만든 제보 파일**과 함께 알려 주세요.

<br>

## 삭제

NEMESIS Manager → My Packages → **Korea Projection: Wireless for Korean Cars** → **Uninstall**을 누르면 다음과 같이 정리됩니다.
- 이 패키지가 켠 핫스팟과 DHCP를 멈춥니다.
- 이 패키지가 설치한 HMG-API 무선 모드를 지우고 적용합니다. 차주가 직접 넣은 모드와 지도는 남깁니다.
- 설정 파일, 작업 폴더, 백업을 지웁니다.
- 설치 전에 Wi-Fi가 꺼져 있던 차는 다시 끕니다.
- 잠갔던 Wi-Fi 설정 파일의 소유자·권한과 함께 치운 파일을 원래대로 되돌립니다.
- 삭제가 끝나면 **내비를 재부팅해 주세요**([재부팅하는 법](docs/install-guide.md#내비-재부팅하는-법)). 일반 Wi-Fi가 원래대로 돌아옵니다.

삭제할 때 Wi-Fi를 껐다 켜지 않는 이유가 있습니다. 니로에서 확인해 보니 Wi-Fi를 껐다 켜면 Wi-Fi·블루투스 모듈이 다시 시작되고, 블루투스 카플레이가 재부팅 전까지 되지 않았습니다.

<br>

## 라이선스

[GNU AGPL-3.0](LICENSE). NEMESIS(xwtk)와 HMG-API(VysseCodes)와 같은 라이선스입니다. 제조사 파일은 넣지 않습니다.

- 함께 배포하는 HMG-API 무선 모드(한국 차 빌드)의 대응 소스와 직접 다시 만드는 방법은 [`hmgapi-mod/`](hmgapi-mod/README.md)에 있습니다.
- 다른 프로젝트에서 가져온 부분과 원저작권은 [`NOTICE.md`](NOTICE.md)에 적었습니다.
- 1.7.0부터 패키지에 함께 넣는 `bin/busybox`(K3·K8 등 busybox 없는 내비용)는 Korea Projection과 별개 프로그램이며 **GPL-2.0**입니다. 출처와 대응 소스는 [`NOTICE.md`](NOTICE.md#busybox-gpl-20)에 있습니다.

## 감사의 인사
### 5W 자유도를 선사하신 분들
- [NEMESIS](https://github.com/xwtk/hmg_nemesis) — xwtk
- [HMG-API](https://github.com/Open-HMG/HMG-API) — VysseCodes
