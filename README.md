**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 거리로 가르는 분류 대회 — LDA · KNN · SVM · SVC · 커널

벡터와 행렬을 처음 배우는 분을 위한 연구실 해설 시리즈입니다. 운동장 지도 위에서 **초파리 팀**(인턴1 시아 · 하루 · X1)과 **주판봇 팀**(인턴2 모아 · X2 · X3)이 분류 대회를 벌이고, **박사**가 심판을 봅니다. 모든 방법에 공통으로 흐르는 생각은 하나, **가까우면 같은 편**이에요.

| 쪽 | 내용 | 라운드 결과 |
|---|---|---|
| [목차](index.html) | 두 팀, 대회 규칙, 큰 그림, 기호 사전 | — |
| [파트 1 깃발 찾기 (LDA)](part1_lda.html) | 챕터 1~5: 벡터 카드, 거리, 평균(깃발), 내적(그림자 점수), Fisher 기준 | 주판봇 99.5% : 초파리 86.0% |
| [파트 2 이웃 투표 (KNN)](part2_knn.html) | 챕터 6~8: 이웃 투표, k 고르기, 단위 맞추기 | 초파리 87.5% : 주판봇 66.3% |
| [파트 3 넓은 복도 (SVM·SVC)](part3_svm.html) | 챕터 9~13: 경계 줄, 가장 넓은 복도, 서포트 벡터, C와 SVC, 이름 정리(SVR) | 주판봇 99.5% : 초파리 83.5% |
| [파트 4 무대 들어올리기 (커널)](part4_kernel.html) | 챕터 14~17: 한 차원 올리기, 커널 = 닮음 점수, RBF, C와 γ | 결승 96.0% : 96.0% 무승부 |
| [실전 연습장](practice/index.html) | 깃발 본부 · 동아리 배정 사무실 · 복도 공사 현장 · 무대 조명실 (미션 12개, 자동 판정) | — |

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 만드는 법
- 문구는 `data/*.py`(파트별 문구, 공통 캐릭터·약어·참고 자료)에 있고, `python3 build.py`가 HTML을 만듭니다.
- 실험·대회 계산은 브라우저에서 직접 합니다: `assets/ml.js`(거리·KNN·SVM-SMO), 데이터는 `assets/data.js`.
- 캐릭터는 `assets/sprites.js`가 코드로 그리는 16비트 RPG풍 픽셀아트입니다. 표지는 `tools/cover.html`로 480×270 격자에 그린 뒤 4배(NEAREST) 무손실 WebP로 키웠습니다.
- 페이지 숫자 검산: `python3 tools/verify_numbers.py` (scikit-learn과 대조).
- 지식 색인·꾸러미 원본: `kg/` 폴더(kg.json · refs.json · meta.json).

## 참고 자료
MLTut 「Distance & Kernel Methods」 인포그래픽, eeanimation 「Linear Discriminant Analysis」 Part 1~4 인포그래픽, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James 외 (2013).

숫자는 모두 이 시리즈를 위해 만든 교육용 예시 데이터로 계산했습니다.

글 · 안상선 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (주)M-Robo 대표

---

<a id="en"></a>

# Classification contest by distance — LDA · KNN · SVM · SVC · Kernel

This is a lab-style explainer series for people learning vectors and matrices for the first time. On the field map, the **Fruit Fly team** (Intern 1 Sia · Haru · X1) and the **AbaBot team** (Intern 2 Moa · X2 · X3) compete in a classification contest, with **Doctor** as referee. One idea runs through every method: **if they're close, they're on the same team.**

| pages | Content | Round results |
|---|---|---|
| [Contents](index.en.html) | The two teams, contest rules, the big picture, a symbol glossary | — |
| [Part 1 Finding the flag (LDA)](part1_lda.en.html) | Chapters 1–5: vector cards, distance, averages (flags), dot products (shadow scores), Fisher's criterion | AbaBot 99.5% : Fruit Fly 86.0% |
| [Part 2 Neighbor vote (KNN)](part2_knn.en.html) | Chapters 6–8: neighbor voting, choosing k, matching units | Fruit Fly 87.5% : AbaBot 66.3% |
| [Part 3 Wide corridor (SVM·SVC)](part3_svm.en.html) | Chapters 9–13: the boundary line, the widest corridor, support vectors, C and SVC, naming (SVR) | AbaBot 99.5% : Fruit Fly 83.5% |
| [Part 4 Lifting the stage (kernel)](part4_kernel.en.html) | Chapters 14–17: raising a dimension, kernel = similarity score, RBF, C and γ | Final 96.0% : 96.0% draw |
| [Practice range](practice/index.en.html) | Flag headquarters · Club assignment office · Corridor construction site · Stage lighting booth (12 missions, judged automatically) | — |

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: when you first visit a Korean page and your browser language is supported, it switches to that language edition. If you come in through a translated URL, it opens as is.
- Add something like `?lang=en` to the end of the URL to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## How it's made
- The text lives in `data/*.py` (per-part text, shared characters, abbreviations, references), and `python3 build.py` generates the HTML.
- The experiments and contest calculations run directly in the browser: `assets/ml.js` (distance, KNN, SVM-SMO), data in `assets/data.js`.
- The characters are 16-bit RPG-style pixel art drawn in code by `assets/sprites.js`. The cover was drawn on a 480×270 grid with `tools/cover.html`, then lossless WebP was scaled up 4× (NEAREST).
- Checking the page numbers: `python3 tools/verify_numbers.py` (compared against scikit-learn).
- Knowledge index and bundle source: the `kg/` folder (kg.json · refs.json · meta.json).

## References
MLTut "Distance & Kernel Methods" infographic, eeanimation "Linear Discriminant Analysis" Parts 1–4 infographic, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James et al. (2013).

All numbers were calculated from teaching example data made for this series.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 按距离分类的大赛 — LDA · KNN · SVM · SVC · 核

这是为初学向量与矩阵的读者准备的实验室讲解系列。在运动场地图上，**果蝇队**（实习生1 西娅 · Haru · X1）与**算盘宝队**（实习生2 茉雅 · X2 · X3）进行分类大赛，**博士**担任裁判。所有方法共同的想法只有一个：**靠近的就是同一边**。

| 页 | 内容 | 回合结果 |
|---|---|---|
| [目录](index.zh.html) | 两支队伍、比赛规则、整体图景、符号词典 | — |
| [第 1 部分 找旗子（LDA）](part1_lda.zh.html) | 第 1~5 章：向量卡片、距离、平均（旗子）、内积（阴影得分）、Fisher 标准 | 算盘宝 99.5% : 果蝇 86.0% |
| [第 2 部分 邻居投票（KNN）](part2_knn.zh.html) | 第 6~8 章：邻居投票、选择 k、统一单位 | 果蝇 87.5% : 算盘宝 66.3% |
| [第 3 部分 宽走廊（SVM·SVC）](part3_svm.zh.html) | 第 9~13 章：分界线、最宽的走廊、支持向量、C 与 SVC、名称整理（SVR） | 算盘宝 99.5% : 果蝇 83.5% |
| [第 4 部分 舞台提起（核）](part4_kernel.zh.html) | 第 14~17 章：升一维、核 = 相似度得分、RBF、C 与 γ | 决赛 96.0% : 96.0% 平局 |
| [实战练习场](practice/index.zh.html) | 旗子总部 · 社团分配办公室 · 走廊施工现场 · 舞台灯光室（12 个任务，自动判定） | — |

## 语言

本系列提供韩语原文与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，将切换到对应语言版本。若直接以译文网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 制作方法
- 文案位于 `data/*.py`（各部分文案、共享角色、缩写与参考资料），由 `python3 build.py` 生成 HTML。
- 实验与比赛计算直接在浏览器中进行：`assets/ml.js`（距离·KNN·SVM-SMO），数据位于 `assets/data.js`。
- 角色是由 `assets/sprites.js` 用代码绘制的 16 位 RPG 风像素艺术。封面用 `tools/cover.html` 在 480×270 网格上绘制，再以 4 倍（NEAREST）无损 WebP 放大。
- 页面数字校验：`python3 tools/verify_numbers.py`（与 scikit-learn 对照）。
- 知识索引与打包源文件：`kg/` 文件夹（kg.json · refs.json · meta.json）。

## 参考资料
MLTut 《Distance & Kernel Methods》信息图，eeanimation 《Linear Discriminant Analysis》Part 1~4 信息图，Fisher (1936)，Cover & Hart (1967)，Boser·Guyon·Vapnik (1992)，Cortes & Vapnik (1995)，Platt (1998)，James 等 (2013)。

所有数字均为本系列专门制作的教学示例数据计算得出。

撰文 · 安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo 公司 CEO

---

<a id="ja"></a>

# 距離で分ける分類大会 — LDA · KNN · SVM · SVC · カーネル

ベクトルと行列を初めて学ぶ方のための研究室解説シリーズです。グラウンドの地図の上で**ショウジョウバエ組**（助手 シア · ハル · X1）と**アバボット組**（助手 モア · X2 · X3）が分類大会を戦い、**博士**が審判を務めます。すべての方法に共通して流れる考えは一つ、**近いなら同じ仲間**です。

| ページ | 内容 | ラウンド結果 |
|---|---|---|
| [目次](index.ja.html) | 二つのチーム、大会のルール、全体像、記号辞典 | — |
| [パート1 旗を探す（LDA）](part1_lda.ja.html) | 第1〜5章：ベクトルのカード、距離、平均（旗）、内積（影のスコア）、Fisherの基準 | アバボット99.5% : ショウジョウバエ86.0% |
| [パート2 近隣投票（KNN）](part2_knn.ja.html) | 第6〜8章：近隣投票、kの選び方、単位を揃える | ショウジョウバエ87.5% : アバボット66.3% |
| [パート3 広い廊下（SVM·SVC）](part3_svm.ja.html) | 第9〜13章：境界の線、もっとも広い廊下、サポートベクター、CとSVC、名前の整理（SVR） | アバボット99.5% : ショウジョウバエ83.5% |
| [パート4 舞台を持ち上げる（カーネル）](part4_kernel.ja.html) | 第14〜17章：一次元上げる、カーネル = 類似度、RBF、CとΓ | 決勝 96.0% : 96.0% 引き分け |
| [実戦練習場](practice/index.ja.html) | 旗本部 · 部活配属事務所 · 廊下工事現場 · 舞台照明室（ミッション12、自動判定） | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 作り方
- 文言は `data/*.py`（パートごとの文言、共通のキャラクター・略語・参考資料）にあり、`python3 build.py` がHTMLを作ります。
- 実験・大会の計算はブラウザ上で直接行います：`assets/ml.js`（距離・KNN・SVM-SMO）、データは `assets/data.js`。
- キャラクターは `assets/sprites.js` がコードで描く16ビットRPG風のピクセルアートです。表紙は `tools/cover.html` で480×270の格子に描いた後、4倍（NEAREST）でロスレスWebPに拡大しました。
- ページの数字の検算：`python3 tools/verify_numbers.py`（scikit-learnと照合）。
- 知識索引・パッケージの原本：`kg/` フォルダ（kg.json · refs.json · meta.json）。

## 参考資料
MLTut 「Distance & Kernel Methods」 インフォグラフィック、eeanimation 「Linear Discriminant Analysis」 Part 1〜4 インフォグラフィック、Fisher (1936)、Cover & Hart (1967)、Boser·Guyon·Vapnik (1992)、Cortes & Vapnik (1995)、Platt (1998)、James ら (2013)。

数字はすべて、このシリーズのために作った教育用の例データで計算しました。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="uz"></a>

# Masofa bilan ajratuvchi tasnif musobaqasi — LDA · KNN · SVM · SVC · yadro

Vektor va matritsalarni birinchi marta oʻrganayotganlar uchun laboratoriya sharhlari seriyasi. Yugurish maydoni xaritasida **Drozofila jamoasi** (Stajyor 1 Sia · Haru · X1) va **AbaBot jamoasi** (Stajyor 2 Moa · X2 · X3) tasnif musobaqasida bellashadi, **Doktor** hakamlik qiladi. Barcha usullarda bitta umumiy gʻoya bor: **yaqin boʻlsa bir tomonda**.

| bet | Mazmun | Raund natijalari |
|---|---|---|
| [Mundarija](index.uz.html) | Ikki jamoa, musobaqa qoidalari, umumiy manzara, belgilar lugʻati | — |
| [1-qism Bayroq topish (LDA)](part1_lda.uz.html) | 1–5-boblar: vektor kartalari, masofa, oʻrtacha (bayroq), ichki koʻpaytma (soya bahosi), Fisher mezoni | AbaBot 99.5% : Drozofila 86.0% |
| [2-qism Qoʻshnilar ovozi (KNN)](part2_knn.uz.html) | 6–8-boblar: qoʻshnilar ovozi, k ni tanlash, birlik moslash | Drozofila 87.5% : AbaBot 66.3% |
| [3-qism Keng yoʻlak (SVM·SVC)](part3_svm.uz.html) | 9–13-boblar: chegara chizigʻi, eng keng yoʻlak, tayanch vektorlar, C va SVC, nomlar (SVR) | AbaBot 99.5% : Drozofila 83.5% |
| [4-qism Sahnani koʻtarish (yadro)](part4_kernel.uz.html) | 14–17-boblar: bir oʻlchov yuqoriga, yadro = oʻxshashlik ball, RBF, C va γ | Final 96.0% : 96.0% durang |
| [Amaliy mashq maydoni](practice/index.uz.html) | Bayroq shtab · klub joylashtiruv xonasi · yoʻlak qurilish maydoni · sahna yoritish xonasi (12 vazifa, avtomatik hukm) | — |

## Til

Bu seriya oʻzbek tilida, shuningdek 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirilsa, oʻsha joy ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday yaratiladi
- Matnlar `data/*.py` da (qism matnlari, umumiy belgilar, qisqartmalar va manbalar). `python3 build.py` HTML yaratadi.
- Tajriba va musobaqa hisoblari brauzerda bajariladi: `assets/ml.js` (masofa · KNN · SVM-SMO), maʼlumot `assets/data.js`.
- Belgilar `assets/sprites.js` kod bilan chizgan 16-bit RPG uslubidagi piksel-art. Muqova `tools/cover.html` da 480×270 katakda chizilib, 4 baravar (NEAREST) yoʻqotishsiz WebP qilib kattalashtirilgan.
- Sahifa raqamlarini tekshirish: `python3 tools/verify_numbers.py` (scikit-learn bilan solishtiradi).
- Bilimlar indeksi va toʻplam manbasi: `kg/` papkasi (kg.json · refs.json · meta.json).

## Manbalar
MLTut «Distance & Kernel Methods» infografikasi, eeanimation «Linear Discriminant Analysis» 1–4-qism infografikasi, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James va boshqalar (2013).

Barcha raqamlar ushbu seriya uchun yaratilgan oʻquv misol maʼlumotlari bilan hisoblangan.

Matn · Anvar Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Турнир классификации по расстоянию — LDA · KNN · SVM · SVC · ядра

Серия лабораторных объяснений для тех, кто впервые знакомится с векторами и матрицами. На карте поля **команда дрозофилы** (стажёр 1 Сия · Хару · X1) и **команда АбаБота** (стажёр 2 Моа · X2 · X3) соревнуются в классификации, а **Доктор** судит. Общая мысль всех методов одна: **кто ближе — тот в той же команде**.

| стр. | Содержание | Итоги раундов |
|---|---|---|
| [Оглавление](index.ru.html) | Две команды, правила турнира, общая картина, словарь обозначений | — |
| [Часть 1 Поиск флажка (LDA)](part1_lda.ru.html) | Главы 1–5: карточки-векторы, расстояние, средние (флажки), скалярное произведение (балл тени), критерий Фишера | АбаБот 99.5% : дрозофила 86.0% |
| [Часть 2 Голосование соседей (KNN)](part2_knn.ru.html) | Главы 6–8: голосование соседей, выбор k, выравнивание единиц | Дрозофила 87.5% : АбаБот 66.3% |
| [Часть 3 Широкий коридор (SVM·SVC)](part3_svm.ru.html) | Главы 9–13: линия границы, самый широкий коридор, опорные векторы, C и SVC, уточнение названий (SVR) | АбаБот 99.5% : дрозофила 83.5% |
| [Часть 4 Поднимаем сцену (ядра)](part4_kernel.ru.html) | Главы 14–17: подъём на измерение, ядро = балл сходства, RBF, C и γ | Финал 96.0% : 96.0% ничья |
| [Тренировочная площадка](practice/index.ru.html) | Штаб флажка · Кабинет распределения в клубы · Стройка коридора · Осветительная комната сцены (12 заданий, автоматическая оценка) | — |

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык через поле 🌐 или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на нём. Если вы открыли адрес переводной версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Как это сделано
- Тексты находятся в `data/*.py` (тексты по частям, общие персонажи, сокращения и источники), `python3 build.py` собирает HTML.
- Эксперименты и расчёты турнира выполняются прямо в браузере: `assets/ml.js` (расстояния, KNN, SVM-SMO), данные — `assets/data.js`.
- Персонажи — пиксель-арт в стиле 16-битных RPG, их рисует код `assets/sprites.js`. Обложка нарисована в `tools/cover.html` на сетке 480×270 и увеличена в 4 раза (NEAREST) до беззвучного WebP без потерь.
- Проверка чисел на страницах: `python3 tools/verify_numbers.py` (сверка со scikit-learn).
- Исходники указателя знаний и пакетов: папка `kg/` (kg.json · refs.json · meta.json).

## Источники
Инфографика MLTut «Distance & Kernel Methods», инфографика eeanimation «Linear Discriminant Analysis» Части 1–4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James и др. (2013).

Все цифры рассчитаны на учебных примерах, созданных специально для этой серии.

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# Giải đấu phân loại bằng khoảng cách — LDA · KNN · SVM · SVC · Kernel

Đây là loạt giải thích từ phòng nghiên cứu dành cho người mới học vector và ma trận. Trên bản đồ sân vận động, **đội Ruồi giấm** (Thực tập sinh 1 Sia · Haru · X1) và **đội AbaBot** (Thực tập sinh 2 Moa · X2 · X3) thi đấu phân loại, và **Tiến sĩ** làm trọng tài. Ý tưởng chung cho mọi phương pháp chỉ có một: **gần thì cùng phe**.

| trang | Nội dung | Kết quả các vòng |
|---|---|---|
| [Mục lục](index.vi.html) | Hai đội, luật thi đấu, bức tranh tổng thể, bảng ký hiệu | — |
| [Phần 1 Tìm cờ (LDA)](part1_lda.vi.html) | Chương 1~5: thẻ vector, khoảng cách, trung bình (cờ), tích vô hướng (điểm bóng), tiêu chí Fisher | AbaBot 99.5% : Ruồi giấm 86.0% |
| [Phần 2 Bỏ phiếu láng giềng (KNN)](part2_knn.vi.html) | Chương 6~8: bỏ phiếu láng giềng, chọn k, chỉnh đơn vị | Ruồi giấm 87.5% : AbaBot 66.3% |
| [Phần 3 Hành lang rộng (SVM·SVC)](part3_svm.vi.html) | Chương 9~13: đường ranh giới, hành lang rộng nhất, vector hỗ trợ, C và SVC, phân biệt tên gọi (SVR) | AbaBot 99.5% : Ruồi giấm 83.5% |
| [Phần 4 Nâng sân khấu (kernel)](part4_kernel.vi.html) | Chương 14~17: nâng lên một chiều, kernel = điểm giống nhau, RBF, C và γ | Chung kết 96.0% : 96.0% hòa |
| [Phòng luyện tập](practice/index.vi.html) | Văn phòng cờ · Văn phòng xếp câu lạc bộ · Công trường hành lang · Phòng chiếu sáng sân khấu (12 nhiệm vụ, tự động phán quyết) | — |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản dịch tương ứng. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cách làm
- Câu chữ nằm trong `data/*.py` (câu chữ theo từng phần, nhân vật chung, chú thích viết tắt, tài liệu tham khảo), và `python3 build.py` tạo ra HTML.
- Thí nghiệm và tính toán cuộc thi chạy trực tiếp trên trình duyệt: `assets/ml.js` (khoảng cách·KNN·SVM-SMO), dữ liệu ở `assets/data.js`.
- Nhân vật là pixel art kiểu RPG 16-bit do `assets/sprites.js` vẽ bằng code. Ảnh bìa được vẽ trên lưới 480×270 bằng `tools/cover.html`, rồi phóng to 4 lần (NEAREST) thành WebP không mất dữ liệu.
- Kiểm tra số trong trang: `python3 tools/verify_numbers.py` (đối chiếu với scikit-learn).
- Chỉ mục tri thức và bản gốc gói: thư mục `kg/` (kg.json · refs.json · meta.json).

## Tài liệu tham khảo
Infographic MLTut 「Distance & Kernel Methods」, infographic eeanimation 「Linear Discriminant Analysis」 Phần 1~4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James và cộng sự (2013).

Mọi con số đều được tính trên dữ liệu ví dụ dạy học do chính loạt bài này tạo ra.

Viết bởi Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Classification contest by distance — LDA · KNN · SVM · SVC · Kernel

This is a lab-style explainer series for people learning vectors and matrices for the first time. On the field map, the **Fruit Fly team** (Intern 1 Sia · Haru · X1) and the **AbaBot team** (Intern 2 Moa · X2 · X3) compete in a classification contest, with **Doctor** as referee. One idea runs through every method: **if they're close, they're on the same team.**

| pages | Content | Round results |
|---|---|---|
| [Contents](index.en.html) | The two teams, contest rules, the big picture, a symbol glossary | — |
| [Part 1 Finding the flag (LDA)](part1_lda.en.html) | Chapters 1–5: vector cards, distance, averages (flags), dot products (shadow scores), Fisher's criterion | AbaBot 99.5% : Fruit Fly 86.0% |
| [Part 2 Neighbor vote (KNN)](part2_knn.en.html) | Chapters 6–8: neighbor voting, choosing k, matching units | Fruit Fly 87.5% : AbaBot 66.3% |
| [Part 3 Wide corridor (SVM·SVC)](part3_svm.en.html) | Chapters 9–13: the boundary line, the widest corridor, support vectors, C and SVC, naming (SVR) | AbaBot 99.5% : Fruit Fly 83.5% |
| [Part 4 Lifting the stage (kernel)](part4_kernel.en.html) | Chapters 14–17: raising a dimension, kernel = similarity score, RBF, C and γ | Final 96.0% : 96.0% draw |
| [Practice range](practice/index.en.html) | Flag headquarters · Club assignment office · Corridor construction site · Stage lighting booth (12 missions, judged automatically) | — |

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: when you first visit a Korean page and your browser language is supported, it switches to that language edition. If you come in through a translated URL, it opens as is.
- Add something like `?lang=en` to the end of the URL to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## How it's made
- The text lives in `data/*.py` (per-part text, shared characters, abbreviations, references), and `python3 build.py` generates the HTML.
- The experiments and contest calculations run directly in the browser: `assets/ml.js` (distance, KNN, SVM-SMO), data in `assets/data.js`.
- The characters are 16-bit RPG-style pixel art drawn in code by `assets/sprites.js`. The cover was drawn on a 480×270 grid with `tools/cover.html`, then lossless WebP was scaled up 4× (NEAREST).
- Checking the page numbers: `python3 tools/verify_numbers.py` (compared against scikit-learn).
- Knowledge index and bundle source: the `kg/` folder (kg.json · refs.json · meta.json).

## References
MLTut "Distance & Kernel Methods" infographic, eeanimation "Linear Discriminant Analysis" Parts 1–4 infographic, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James et al. (2013).

All numbers were calculated from teaching example data made for this series.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="en"></a>

# Classification contest by distance — LDA · KNN · SVM · SVC · Kernel

This is a lab-style explainer series for people learning vectors and matrices for the first time. On the field map, the **Fruit Fly team** (Intern 1 Sia · Haru · X1) and the **AbaBot team** (Intern 2 Moa · X2 · X3) compete in a classification contest, with **Doctor** as referee. One idea runs through every method: **if they're close, they're on the same team.**

| pages | Content | Round results |
|---|---|---|
| [Contents](index.en.html) | The two teams, contest rules, the big picture, a symbol glossary | — |
| [Part 1 Finding the flag (LDA)](part1_lda.en.html) | Chapters 1–5: vector cards, distance, averages (flags), dot products (shadow scores), Fisher's criterion | AbaBot 99.5% : Fruit Fly 86.0% |
| [Part 2 Neighbor vote (KNN)](part2_knn.en.html) | Chapters 6–8: neighbor voting, choosing k, matching units | Fruit Fly 87.5% : AbaBot 66.3% |
| [Part 3 Wide corridor (SVM·SVC)](part3_svm.en.html) | Chapters 9–13: the boundary line, the widest corridor, support vectors, C and SVC, naming (SVR) | AbaBot 99.5% : Fruit Fly 83.5% |
| [Part 4 Lifting the stage (kernel)](part4_kernel.en.html) | Chapters 14–17: raising a dimension, kernel = similarity score, RBF, C and γ | Final 96.0% : 96.0% draw |
| [Practice range](practice/index.en.html) | Flag headquarters · Club assignment office · Corridor construction site · Stage lighting booth (12 missions, judged automatically) | — |

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: when you first visit a Korean page and your browser language is supported, it switches to that language edition. If you come in through a translated URL, it opens as is.
- Add something like `?lang=en` to the end of the URL to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## How it's made
- The text lives in `data/*.py` (per-part text, shared characters, abbreviations, references), and `python3 build.py` generates the HTML.
- The experiments and contest calculations run directly in the browser: `assets/ml.js` (distance, KNN, SVM-SMO), data in `assets/data.js`.
- The characters are 16-bit RPG-style pixel art drawn in code by `assets/sprites.js`. The cover was drawn on a 480×270 grid with `tools/cover.html`, then lossless WebP was scaled up 4× (NEAREST).
- Checking the page numbers: `python3 tools/verify_numbers.py` (compared against scikit-learn).
- Knowledge index and bundle source: the `kg/` folder (kg.json · refs.json · meta.json).

## References
MLTut "Distance & Kernel Methods" infographic, eeanimation "Linear Discriminant Analysis" Parts 1–4 infographic, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James et al. (2013).

All numbers were calculated from teaching example data made for this series.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 按距离分类的大赛 — LDA · KNN · SVM · SVC · 核

这是为初学向量与矩阵的读者准备的实验室讲解系列。在运动场地图上，**果蝇队**（实习生1 西娅 · Haru · X1）与**算盘宝队**（实习生2 茉雅 · X2 · X3）进行分类大赛，**博士**担任裁判。所有方法共同的想法只有一个：**靠近的就是同一边**。

| 页 | 内容 | 回合结果 |
|---|---|---|
| [目录](index.zh.html) | 两支队伍、比赛规则、整体图景、符号词典 | — |
| [第 1 部分 找旗子（LDA）](part1_lda.zh.html) | 第 1~5 章：向量卡片、距离、平均（旗子）、内积（阴影得分）、Fisher 标准 | 算盘宝 99.5% : 果蝇 86.0% |
| [第 2 部分 邻居投票（KNN）](part2_knn.zh.html) | 第 6~8 章：邻居投票、选择 k、统一单位 | 果蝇 87.5% : 算盘宝 66.3% |
| [第 3 部分 宽走廊（SVM·SVC）](part3_svm.zh.html) | 第 9~13 章：分界线、最宽的走廊、支持向量、C 与 SVC、名称整理（SVR） | 算盘宝 99.5% : 果蝇 83.5% |
| [第 4 部分 舞台提起（核）](part4_kernel.zh.html) | 第 14~17 章：升一维、核 = 相似度得分、RBF、C 与 γ | 决赛 96.0% : 96.0% 平局 |
| [实战练习场](practice/index.zh.html) | 旗子总部 · 社团分配办公室 · 走廊施工现场 · 舞台灯光室（12 个任务，自动判定） | — |

## 语言

本系列提供韩语原文与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，将切换到对应语言版本。若直接以译文网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 制作方法
- 文案位于 `data/*.py`（各部分文案、共享角色、缩写与参考资料），由 `python3 build.py` 生成 HTML。
- 实验与比赛计算直接在浏览器中进行：`assets/ml.js`（距离·KNN·SVM-SMO），数据位于 `assets/data.js`。
- 角色是由 `assets/sprites.js` 用代码绘制的 16 位 RPG 风像素艺术。封面用 `tools/cover.html` 在 480×270 网格上绘制，再以 4 倍（NEAREST）无损 WebP 放大。
- 页面数字校验：`python3 tools/verify_numbers.py`（与 scikit-learn 对照）。
- 知识索引与打包源文件：`kg/` 文件夹（kg.json · refs.json · meta.json）。

## 参考资料
MLTut 《Distance & Kernel Methods》信息图，eeanimation 《Linear Discriminant Analysis》Part 1~4 信息图，Fisher (1936)，Cover & Hart (1967)，Boser·Guyon·Vapnik (1992)，Cortes & Vapnik (1995)，Platt (1998)，James 等 (2013)。

所有数字均为本系列专门制作的教学示例数据计算得出。

撰文 · 安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo 公司 CEO

---

<a id="ja"></a>

# 距離で分ける分類大会 — LDA · KNN · SVM · SVC · カーネル

ベクトルと行列を初めて学ぶ方のための研究室解説シリーズです。グラウンドの地図の上で**ショウジョウバエ組**（助手 シア · ハル · X1）と**アバボット組**（助手 モア · X2 · X3）が分類大会を戦い、**博士**が審判を務めます。すべての方法に共通して流れる考えは一つ、**近いなら同じ仲間**です。

| ページ | 内容 | ラウンド結果 |
|---|---|---|
| [目次](index.ja.html) | 二つのチーム、大会のルール、全体像、記号辞典 | — |
| [パート1 旗を探す（LDA）](part1_lda.ja.html) | 第1〜5章：ベクトルのカード、距離、平均（旗）、内積（影のスコア）、Fisherの基準 | アバボット99.5% : ショウジョウバエ86.0% |
| [パート2 近隣投票（KNN）](part2_knn.ja.html) | 第6〜8章：近隣投票、kの選び方、単位を揃える | ショウジョウバエ87.5% : アバボット66.3% |
| [パート3 広い廊下（SVM·SVC）](part3_svm.ja.html) | 第9〜13章：境界の線、もっとも広い廊下、サポートベクター、CとSVC、名前の整理（SVR） | アバボット99.5% : ショウジョウバエ83.5% |
| [パート4 舞台を持ち上げる（カーネル）](part4_kernel.ja.html) | 第14〜17章：一次元上げる、カーネル = 類似度、RBF、CとΓ | 決勝 96.0% : 96.0% 引き分け |
| [実戦練習場](practice/index.ja.html) | 旗本部 · 部活配属事務所 · 廊下工事現場 · 舞台照明室（ミッション12、自動判定） | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 作り方
- 文言は `data/*.py`（パートごとの文言、共通のキャラクター・略語・参考資料）にあり、`python3 build.py` がHTMLを作ります。
- 実験・大会の計算はブラウザ上で直接行います：`assets/ml.js`（距離・KNN・SVM-SMO）、データは `assets/data.js`。
- キャラクターは `assets/sprites.js` がコードで描く16ビットRPG風のピクセルアートです。表紙は `tools/cover.html` で480×270の格子に描いた後、4倍（NEAREST）でロスレスWebPに拡大しました。
- ページの数字の検算：`python3 tools/verify_numbers.py`（scikit-learnと照合）。
- 知識索引・パッケージの原本：`kg/` フォルダ（kg.json · refs.json · meta.json）。

## 参考資料
MLTut 「Distance & Kernel Methods」 インフォグラフィック、eeanimation 「Linear Discriminant Analysis」 Part 1〜4 インフォグラフィック、Fisher (1936)、Cover & Hart (1967)、Boser·Guyon·Vapnik (1992)、Cortes & Vapnik (1995)、Platt (1998)、James ら (2013)。

数字はすべて、このシリーズのために作った教育用の例データで計算しました。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="uz"></a>

# Masofa bilan ajratuvchi tasnif musobaqasi — LDA · KNN · SVM · SVC · yadro

Vektor va matritsalarni birinchi marta oʻrganayotganlar uchun laboratoriya sharhlari seriyasi. Yugurish maydoni xaritasida **Drozofila jamoasi** (Stajyor 1 Sia · Haru · X1) va **AbaBot jamoasi** (Stajyor 2 Moa · X2 · X3) tasnif musobaqasida bellashadi, **Doktor** hakamlik qiladi. Barcha usullarda bitta umumiy gʻoya bor: **yaqin boʻlsa bir tomonda**.

| bet | Mazmun | Raund natijalari |
|---|---|---|
| [Mundarija](index.uz.html) | Ikki jamoa, musobaqa qoidalari, umumiy manzara, belgilar lugʻati | — |
| [1-qism Bayroq topish (LDA)](part1_lda.uz.html) | 1–5-boblar: vektor kartalari, masofa, oʻrtacha (bayroq), ichki koʻpaytma (soya bahosi), Fisher mezoni | AbaBot 99.5% : Drozofila 86.0% |
| [2-qism Qoʻshnilar ovozi (KNN)](part2_knn.uz.html) | 6–8-boblar: qoʻshnilar ovozi, k ni tanlash, birlik moslash | Drozofila 87.5% : AbaBot 66.3% |
| [3-qism Keng yoʻlak (SVM·SVC)](part3_svm.uz.html) | 9–13-boblar: chegara chizigʻi, eng keng yoʻlak, tayanch vektorlar, C va SVC, nomlar (SVR) | AbaBot 99.5% : Drozofila 83.5% |
| [4-qism Sahnani koʻtarish (yadro)](part4_kernel.uz.html) | 14–17-boblar: bir oʻlchov yuqoriga, yadro = oʻxshashlik ball, RBF, C va γ | Final 96.0% : 96.0% durang |
| [Amaliy mashq maydoni](practice/index.uz.html) | Bayroq shtab · klub joylashtiruv xonasi · yoʻlak qurilish maydoni · sahna yoritish xonasi (12 vazifa, avtomatik hukm) | — |

## Til

Bu seriya oʻzbek tilida, shuningdek 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirilsa, oʻsha joy ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday yaratiladi
- Matnlar `data/*.py` da (qism matnlari, umumiy belgilar, qisqartmalar va manbalar). `python3 build.py` HTML yaratadi.
- Tajriba va musobaqa hisoblari brauzerda bajariladi: `assets/ml.js` (masofa · KNN · SVM-SMO), maʼlumot `assets/data.js`.
- Belgilar `assets/sprites.js` kod bilan chizgan 16-bit RPG uslubidagi piksel-art. Muqova `tools/cover.html` da 480×270 katakda chizilib, 4 baravar (NEAREST) yoʻqotishsiz WebP qilib kattalashtirilgan.
- Sahifa raqamlarini tekshirish: `python3 tools/verify_numbers.py` (scikit-learn bilan solishtiradi).
- Bilimlar indeksi va toʻplam manbasi: `kg/` papkasi (kg.json · refs.json · meta.json).

## Manbalar
MLTut «Distance & Kernel Methods» infografikasi, eeanimation «Linear Discriminant Analysis» 1–4-qism infografikasi, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James va boshqalar (2013).

Barcha raqamlar ushbu seriya uchun yaratilgan oʻquv misol maʼlumotlari bilan hisoblangan.

Matn · Anvar Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Турнир классификации по расстоянию — LDA · KNN · SVM · SVC · ядра

Серия лабораторных объяснений для тех, кто впервые знакомится с векторами и матрицами. На карте поля **команда дрозофилы** (стажёр 1 Сия · Хару · X1) и **команда АбаБота** (стажёр 2 Моа · X2 · X3) соревнуются в классификации, а **Доктор** судит. Общая мысль всех методов одна: **кто ближе — тот в той же команде**.

| стр. | Содержание | Итоги раундов |
|---|---|---|
| [Оглавление](index.ru.html) | Две команды, правила турнира, общая картина, словарь обозначений | — |
| [Часть 1 Поиск флажка (LDA)](part1_lda.ru.html) | Главы 1–5: карточки-векторы, расстояние, средние (флажки), скалярное произведение (балл тени), критерий Фишера | АбаБот 99.5% : дрозофила 86.0% |
| [Часть 2 Голосование соседей (KNN)](part2_knn.ru.html) | Главы 6–8: голосование соседей, выбор k, выравнивание единиц | Дрозофила 87.5% : АбаБот 66.3% |
| [Часть 3 Широкий коридор (SVM·SVC)](part3_svm.ru.html) | Главы 9–13: линия границы, самый широкий коридор, опорные векторы, C и SVC, уточнение названий (SVR) | АбаБот 99.5% : дрозофила 83.5% |
| [Часть 4 Поднимаем сцену (ядра)](part4_kernel.ru.html) | Главы 14–17: подъём на измерение, ядро = балл сходства, RBF, C и γ | Финал 96.0% : 96.0% ничья |
| [Тренировочная площадка](practice/index.ru.html) | Штаб флажка · Кабинет распределения в клубы · Стройка коридора · Осветительная комната сцены (12 заданий, автоматическая оценка) | — |

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык через поле 🌐 или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на нём. Если вы открыли адрес переводной версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Как это сделано
- Тексты находятся в `data/*.py` (тексты по частям, общие персонажи, сокращения и источники), `python3 build.py` собирает HTML.
- Эксперименты и расчёты турнира выполняются прямо в браузере: `assets/ml.js` (расстояния, KNN, SVM-SMO), данные — `assets/data.js`.
- Персонажи — пиксель-арт в стиле 16-битных RPG, их рисует код `assets/sprites.js`. Обложка нарисована в `tools/cover.html` на сетке 480×270 и увеличена в 4 раза (NEAREST) до беззвучного WebP без потерь.
- Проверка чисел на страницах: `python3 tools/verify_numbers.py` (сверка со scikit-learn).
- Исходники указателя знаний и пакетов: папка `kg/` (kg.json · refs.json · meta.json).

## Источники
Инфографика MLTut «Distance & Kernel Methods», инфографика eeanimation «Linear Discriminant Analysis» Части 1–4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James и др. (2013).

Все цифры рассчитаны на учебных примерах, созданных специально для этой серии.

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# Giải đấu phân loại bằng khoảng cách — LDA · KNN · SVM · SVC · Kernel

Đây là loạt giải thích từ phòng nghiên cứu dành cho người mới học vector và ma trận. Trên bản đồ sân vận động, **đội Ruồi giấm** (Thực tập sinh 1 Sia · Haru · X1) và **đội AbaBot** (Thực tập sinh 2 Moa · X2 · X3) thi đấu phân loại, và **Tiến sĩ** làm trọng tài. Ý tưởng chung cho mọi phương pháp chỉ có một: **gần thì cùng phe**.

| trang | Nội dung | Kết quả các vòng |
|---|---|---|
| [Mục lục](index.vi.html) | Hai đội, luật thi đấu, bức tranh tổng thể, bảng ký hiệu | — |
| [Phần 1 Tìm cờ (LDA)](part1_lda.vi.html) | Chương 1~5: thẻ vector, khoảng cách, trung bình (cờ), tích vô hướng (điểm bóng), tiêu chí Fisher | AbaBot 99.5% : Ruồi giấm 86.0% |
| [Phần 2 Bỏ phiếu láng giềng (KNN)](part2_knn.vi.html) | Chương 6~8: bỏ phiếu láng giềng, chọn k, chỉnh đơn vị | Ruồi giấm 87.5% : AbaBot 66.3% |
| [Phần 3 Hành lang rộng (SVM·SVC)](part3_svm.vi.html) | Chương 9~13: đường ranh giới, hành lang rộng nhất, vector hỗ trợ, C và SVC, phân biệt tên gọi (SVR) | AbaBot 99.5% : Ruồi giấm 83.5% |
| [Phần 4 Nâng sân khấu (kernel)](part4_kernel.vi.html) | Chương 14~17: nâng lên một chiều, kernel = điểm giống nhau, RBF, C và γ | Chung kết 96.0% : 96.0% hòa |
| [Phòng luyện tập](practice/index.vi.html) | Văn phòng cờ · Văn phòng xếp câu lạc bộ · Công trường hành lang · Phòng chiếu sáng sân khấu (12 nhiệm vụ, tự động phán quyết) | — |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản dịch tương ứng. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cách làm
- Câu chữ nằm trong `data/*.py` (câu chữ theo từng phần, nhân vật chung, chú thích viết tắt, tài liệu tham khảo), và `python3 build.py` tạo ra HTML.
- Thí nghiệm và tính toán cuộc thi chạy trực tiếp trên trình duyệt: `assets/ml.js` (khoảng cách·KNN·SVM-SMO), dữ liệu ở `assets/data.js`.
- Nhân vật là pixel art kiểu RPG 16-bit do `assets/sprites.js` vẽ bằng code. Ảnh bìa được vẽ trên lưới 480×270 bằng `tools/cover.html`, rồi phóng to 4 lần (NEAREST) thành WebP không mất dữ liệu.
- Kiểm tra số trong trang: `python3 tools/verify_numbers.py` (đối chiếu với scikit-learn).
- Chỉ mục tri thức và bản gốc gói: thư mục `kg/` (kg.json · refs.json · meta.json).

## Tài liệu tham khảo
Infographic MLTut 「Distance & Kernel Methods」, infographic eeanimation 「Linear Discriminant Analysis」 Phần 1~4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James và cộng sự (2013).

Mọi con số đều được tính trên dữ liệu ví dụ dạy học do chính loạt bài này tạo ra.

Viết bởi Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 按距离分类的大赛 — LDA · KNN · SVM · SVC · 核

这是为初学向量与矩阵的读者准备的实验室讲解系列。在运动场地图上，**果蝇队**（实习生1 西娅 · Haru · X1）与**算盘宝队**（实习生2 茉雅 · X2 · X3）进行分类大赛，**博士**担任裁判。所有方法共同的想法只有一个：**靠近的就是同一边**。

| 页 | 内容 | 回合结果 |
|---|---|---|
| [目录](index.zh.html) | 两支队伍、比赛规则、整体图景、符号词典 | — |
| [第 1 部分 找旗子（LDA）](part1_lda.zh.html) | 第 1~5 章：向量卡片、距离、平均（旗子）、内积（阴影得分）、Fisher 标准 | 算盘宝 99.5% : 果蝇 86.0% |
| [第 2 部分 邻居投票（KNN）](part2_knn.zh.html) | 第 6~8 章：邻居投票、选择 k、统一单位 | 果蝇 87.5% : 算盘宝 66.3% |
| [第 3 部分 宽走廊（SVM·SVC）](part3_svm.zh.html) | 第 9~13 章：分界线、最宽的走廊、支持向量、C 与 SVC、名称整理（SVR） | 算盘宝 99.5% : 果蝇 83.5% |
| [第 4 部分 舞台提起（核）](part4_kernel.zh.html) | 第 14~17 章：升一维、核 = 相似度得分、RBF、C 与 γ | 决赛 96.0% : 96.0% 平局 |
| [实战练习场](practice/index.zh.html) | 旗子总部 · 社团分配办公室 · 走廊施工现场 · 舞台灯光室（12 个任务，自动判定） | — |

## 语言

本系列提供韩语原文与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，将切换到对应语言版本。若直接以译文网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 制作方法
- 文案位于 `data/*.py`（各部分文案、共享角色、缩写与参考资料），由 `python3 build.py` 生成 HTML。
- 实验与比赛计算直接在浏览器中进行：`assets/ml.js`（距离·KNN·SVM-SMO），数据位于 `assets/data.js`。
- 角色是由 `assets/sprites.js` 用代码绘制的 16 位 RPG 风像素艺术。封面用 `tools/cover.html` 在 480×270 网格上绘制，再以 4 倍（NEAREST）无损 WebP 放大。
- 页面数字校验：`python3 tools/verify_numbers.py`（与 scikit-learn 对照）。
- 知识索引与打包源文件：`kg/` 文件夹（kg.json · refs.json · meta.json）。

## 参考资料
MLTut 《Distance & Kernel Methods》信息图，eeanimation 《Linear Discriminant Analysis》Part 1~4 信息图，Fisher (1936)，Cover & Hart (1967)，Boser·Guyon·Vapnik (1992)，Cortes & Vapnik (1995)，Platt (1998)，James 等 (2013)。

所有数字均为本系列专门制作的教学示例数据计算得出。

撰文 · 安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo 公司 CEO

---

<a id="en"></a>

# Classification contest by distance — LDA · KNN · SVM · SVC · Kernel

This is a lab-style explainer series for people learning vectors and matrices for the first time. On the field map, the **Fruit Fly team** (Intern 1 Sia · Haru · X1) and the **AbaBot team** (Intern 2 Moa · X2 · X3) compete in a classification contest, with **Doctor** as referee. One idea runs through every method: **if they're close, they're on the same team.**

| pages | Content | Round results |
|---|---|---|
| [Contents](index.en.html) | The two teams, contest rules, the big picture, a symbol glossary | — |
| [Part 1 Finding the flag (LDA)](part1_lda.en.html) | Chapters 1–5: vector cards, distance, averages (flags), dot products (shadow scores), Fisher's criterion | AbaBot 99.5% : Fruit Fly 86.0% |
| [Part 2 Neighbor vote (KNN)](part2_knn.en.html) | Chapters 6–8: neighbor voting, choosing k, matching units | Fruit Fly 87.5% : AbaBot 66.3% |
| [Part 3 Wide corridor (SVM·SVC)](part3_svm.en.html) | Chapters 9–13: the boundary line, the widest corridor, support vectors, C and SVC, naming (SVR) | AbaBot 99.5% : Fruit Fly 83.5% |
| [Part 4 Lifting the stage (kernel)](part4_kernel.en.html) | Chapters 14–17: raising a dimension, kernel = similarity score, RBF, C and γ | Final 96.0% : 96.0% draw |
| [Practice range](practice/index.en.html) | Flag headquarters · Club assignment office · Corridor construction site · Stage lighting booth (12 missions, judged automatically) | — |

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: when you first visit a Korean page and your browser language is supported, it switches to that language edition. If you come in through a translated URL, it opens as is.
- Add something like `?lang=en` to the end of the URL to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## How it's made
- The text lives in `data/*.py` (per-part text, shared characters, abbreviations, references), and `python3 build.py` generates the HTML.
- The experiments and contest calculations run directly in the browser: `assets/ml.js` (distance, KNN, SVM-SMO), data in `assets/data.js`.
- The characters are 16-bit RPG-style pixel art drawn in code by `assets/sprites.js`. The cover was drawn on a 480×270 grid with `tools/cover.html`, then lossless WebP was scaled up 4× (NEAREST).
- Checking the page numbers: `python3 tools/verify_numbers.py` (compared against scikit-learn).
- Knowledge index and bundle source: the `kg/` folder (kg.json · refs.json · meta.json).

## References
MLTut "Distance & Kernel Methods" infographic, eeanimation "Linear Discriminant Analysis" Parts 1–4 infographic, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James et al. (2013).

All numbers were calculated from teaching example data made for this series.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 按距离分类的大赛 — LDA · KNN · SVM · SVC · 核

这是为初学向量与矩阵的读者准备的实验室讲解系列。在运动场地图上，**果蝇队**（实习生1 西娅 · Haru · X1）与**算盘宝队**（实习生2 茉雅 · X2 · X3）进行分类大赛，**博士**担任裁判。所有方法共同的想法只有一个：**靠近的就是同一边**。

| 页 | 内容 | 回合结果 |
|---|---|---|
| [目录](index.zh.html) | 两支队伍、比赛规则、整体图景、符号词典 | — |
| [第 1 部分 找旗子（LDA）](part1_lda.zh.html) | 第 1~5 章：向量卡片、距离、平均（旗子）、内积（阴影得分）、Fisher 标准 | 算盘宝 99.5% : 果蝇 86.0% |
| [第 2 部分 邻居投票（KNN）](part2_knn.zh.html) | 第 6~8 章：邻居投票、选择 k、统一单位 | 果蝇 87.5% : 算盘宝 66.3% |
| [第 3 部分 宽走廊（SVM·SVC）](part3_svm.zh.html) | 第 9~13 章：分界线、最宽的走廊、支持向量、C 与 SVC、名称整理（SVR） | 算盘宝 99.5% : 果蝇 83.5% |
| [第 4 部分 舞台提起（核）](part4_kernel.zh.html) | 第 14~17 章：升一维、核 = 相似度得分、RBF、C 与 γ | 决赛 96.0% : 96.0% 平局 |
| [实战练习场](practice/index.zh.html) | 旗子总部 · 社团分配办公室 · 走廊施工现场 · 舞台灯光室（12 个任务，自动判定） | — |

## 语言

本系列提供韩语原文与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，将切换到对应语言版本。若直接以译文网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 制作方法
- 文案位于 `data/*.py`（各部分文案、共享角色、缩写与参考资料），由 `python3 build.py` 生成 HTML。
- 实验与比赛计算直接在浏览器中进行：`assets/ml.js`（距离·KNN·SVM-SMO），数据位于 `assets/data.js`。
- 角色是由 `assets/sprites.js` 用代码绘制的 16 位 RPG 风像素艺术。封面用 `tools/cover.html` 在 480×270 网格上绘制，再以 4 倍（NEAREST）无损 WebP 放大。
- 页面数字校验：`python3 tools/verify_numbers.py`（与 scikit-learn 对照）。
- 知识索引与打包源文件：`kg/` 文件夹（kg.json · refs.json · meta.json）。

## 参考资料
MLTut 《Distance & Kernel Methods》信息图，eeanimation 《Linear Discriminant Analysis》Part 1~4 信息图，Fisher (1936)，Cover & Hart (1967)，Boser·Guyon·Vapnik (1992)，Cortes & Vapnik (1995)，Platt (1998)，James 等 (2013)。

所有数字均为本系列专门制作的教学示例数据计算得出。

撰文 · 安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo 公司 CEO

---

<a id="ja"></a>

# 距離で分ける分類大会 — LDA · KNN · SVM · SVC · カーネル

ベクトルと行列を初めて学ぶ方のための研究室解説シリーズです。グラウンドの地図の上で**ショウジョウバエ組**（助手 シア · ハル · X1）と**アバボット組**（助手 モア · X2 · X3）が分類大会を戦い、**博士**が審判を務めます。すべての方法に共通して流れる考えは一つ、**近いなら同じ仲間**です。

| ページ | 内容 | ラウンド結果 |
|---|---|---|
| [目次](index.ja.html) | 二つのチーム、大会のルール、全体像、記号辞典 | — |
| [パート1 旗を探す（LDA）](part1_lda.ja.html) | 第1〜5章：ベクトルのカード、距離、平均（旗）、内積（影のスコア）、Fisherの基準 | アバボット99.5% : ショウジョウバエ86.0% |
| [パート2 近隣投票（KNN）](part2_knn.ja.html) | 第6〜8章：近隣投票、kの選び方、単位を揃える | ショウジョウバエ87.5% : アバボット66.3% |
| [パート3 広い廊下（SVM·SVC）](part3_svm.ja.html) | 第9〜13章：境界の線、もっとも広い廊下、サポートベクター、CとSVC、名前の整理（SVR） | アバボット99.5% : ショウジョウバエ83.5% |
| [パート4 舞台を持ち上げる（カーネル）](part4_kernel.ja.html) | 第14〜17章：一次元上げる、カーネル = 類似度、RBF、CとΓ | 決勝 96.0% : 96.0% 引き分け |
| [実戦練習場](practice/index.ja.html) | 旗本部 · 部活配属事務所 · 廊下工事現場 · 舞台照明室（ミッション12、自動判定） | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 作り方
- 文言は `data/*.py`（パートごとの文言、共通のキャラクター・略語・参考資料）にあり、`python3 build.py` がHTMLを作ります。
- 実験・大会の計算はブラウザ上で直接行います：`assets/ml.js`（距離・KNN・SVM-SMO）、データは `assets/data.js`。
- キャラクターは `assets/sprites.js` がコードで描く16ビットRPG風のピクセルアートです。表紙は `tools/cover.html` で480×270の格子に描いた後、4倍（NEAREST）でロスレスWebPに拡大しました。
- ページの数字の検算：`python3 tools/verify_numbers.py`（scikit-learnと照合）。
- 知識索引・パッケージの原本：`kg/` フォルダ（kg.json · refs.json · meta.json）。

## 参考資料
MLTut 「Distance & Kernel Methods」 インフォグラフィック、eeanimation 「Linear Discriminant Analysis」 Part 1〜4 インフォグラフィック、Fisher (1936)、Cover & Hart (1967)、Boser·Guyon·Vapnik (1992)、Cortes & Vapnik (1995)、Platt (1998)、James ら (2013)。

数字はすべて、このシリーズのために作った教育用の例データで計算しました。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="uz"></a>

# Masofa bilan ajratuvchi tasnif musobaqasi — LDA · KNN · SVM · SVC · yadro

Vektor va matritsalarni birinchi marta oʻrganayotganlar uchun laboratoriya sharhlari seriyasi. Yugurish maydoni xaritasida **Drozofila jamoasi** (Stajyor 1 Sia · Haru · X1) va **AbaBot jamoasi** (Stajyor 2 Moa · X2 · X3) tasnif musobaqasida bellashadi, **Doktor** hakamlik qiladi. Barcha usullarda bitta umumiy gʻoya bor: **yaqin boʻlsa bir tomonda**.

| bet | Mazmun | Raund natijalari |
|---|---|---|
| [Mundarija](index.uz.html) | Ikki jamoa, musobaqa qoidalari, umumiy manzara, belgilar lugʻati | — |
| [1-qism Bayroq topish (LDA)](part1_lda.uz.html) | 1–5-boblar: vektor kartalari, masofa, oʻrtacha (bayroq), ichki koʻpaytma (soya bahosi), Fisher mezoni | AbaBot 99.5% : Drozofila 86.0% |
| [2-qism Qoʻshnilar ovozi (KNN)](part2_knn.uz.html) | 6–8-boblar: qoʻshnilar ovozi, k ni tanlash, birlik moslash | Drozofila 87.5% : AbaBot 66.3% |
| [3-qism Keng yoʻlak (SVM·SVC)](part3_svm.uz.html) | 9–13-boblar: chegara chizigʻi, eng keng yoʻlak, tayanch vektorlar, C va SVC, nomlar (SVR) | AbaBot 99.5% : Drozofila 83.5% |
| [4-qism Sahnani koʻtarish (yadro)](part4_kernel.uz.html) | 14–17-boblar: bir oʻlchov yuqoriga, yadro = oʻxshashlik ball, RBF, C va γ | Final 96.0% : 96.0% durang |
| [Amaliy mashq maydoni](practice/index.uz.html) | Bayroq shtab · klub joylashtiruv xonasi · yoʻlak qurilish maydoni · sahna yoritish xonasi (12 vazifa, avtomatik hukm) | — |

## Til

Bu seriya oʻzbek tilida, shuningdek 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirilsa, oʻsha joy ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday yaratiladi
- Matnlar `data/*.py` da (qism matnlari, umumiy belgilar, qisqartmalar va manbalar). `python3 build.py` HTML yaratadi.
- Tajriba va musobaqa hisoblari brauzerda bajariladi: `assets/ml.js` (masofa · KNN · SVM-SMO), maʼlumot `assets/data.js`.
- Belgilar `assets/sprites.js` kod bilan chizgan 16-bit RPG uslubidagi piksel-art. Muqova `tools/cover.html` da 480×270 katakda chizilib, 4 baravar (NEAREST) yoʻqotishsiz WebP qilib kattalashtirilgan.
- Sahifa raqamlarini tekshirish: `python3 tools/verify_numbers.py` (scikit-learn bilan solishtiradi).
- Bilimlar indeksi va toʻplam manbasi: `kg/` papkasi (kg.json · refs.json · meta.json).

## Manbalar
MLTut «Distance & Kernel Methods» infografikasi, eeanimation «Linear Discriminant Analysis» 1–4-qism infografikasi, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James va boshqalar (2013).

Barcha raqamlar ushbu seriya uchun yaratilgan oʻquv misol maʼlumotlari bilan hisoblangan.

Matn · Anvar Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Турнир классификации по расстоянию — LDA · KNN · SVM · SVC · ядра

Серия лабораторных объяснений для тех, кто впервые знакомится с векторами и матрицами. На карте поля **команда дрозофилы** (стажёр 1 Сия · Хару · X1) и **команда АбаБота** (стажёр 2 Моа · X2 · X3) соревнуются в классификации, а **Доктор** судит. Общая мысль всех методов одна: **кто ближе — тот в той же команде**.

| стр. | Содержание | Итоги раундов |
|---|---|---|
| [Оглавление](index.ru.html) | Две команды, правила турнира, общая картина, словарь обозначений | — |
| [Часть 1 Поиск флажка (LDA)](part1_lda.ru.html) | Главы 1–5: карточки-векторы, расстояние, средние (флажки), скалярное произведение (балл тени), критерий Фишера | АбаБот 99.5% : дрозофила 86.0% |
| [Часть 2 Голосование соседей (KNN)](part2_knn.ru.html) | Главы 6–8: голосование соседей, выбор k, выравнивание единиц | Дрозофила 87.5% : АбаБот 66.3% |
| [Часть 3 Широкий коридор (SVM·SVC)](part3_svm.ru.html) | Главы 9–13: линия границы, самый широкий коридор, опорные векторы, C и SVC, уточнение названий (SVR) | АбаБот 99.5% : дрозофила 83.5% |
| [Часть 4 Поднимаем сцену (ядра)](part4_kernel.ru.html) | Главы 14–17: подъём на измерение, ядро = балл сходства, RBF, C и γ | Финал 96.0% : 96.0% ничья |
| [Тренировочная площадка](practice/index.ru.html) | Штаб флажка · Кабинет распределения в клубы · Стройка коридора · Осветительная комната сцены (12 заданий, автоматическая оценка) | — |

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык через поле 🌐 или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на нём. Если вы открыли адрес переводной версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Как это сделано
- Тексты находятся в `data/*.py` (тексты по частям, общие персонажи, сокращения и источники), `python3 build.py` собирает HTML.
- Эксперименты и расчёты турнира выполняются прямо в браузере: `assets/ml.js` (расстояния, KNN, SVM-SMO), данные — `assets/data.js`.
- Персонажи — пиксель-арт в стиле 16-битных RPG, их рисует код `assets/sprites.js`. Обложка нарисована в `tools/cover.html` на сетке 480×270 и увеличена в 4 раза (NEAREST) до беззвучного WebP без потерь.
- Проверка чисел на страницах: `python3 tools/verify_numbers.py` (сверка со scikit-learn).
- Исходники указателя знаний и пакетов: папка `kg/` (kg.json · refs.json · meta.json).

## Источники
Инфографика MLTut «Distance & Kernel Methods», инфографика eeanimation «Linear Discriminant Analysis» Части 1–4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James и др. (2013).

Все цифры рассчитаны на учебных примерах, созданных специально для этой серии.

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# Giải đấu phân loại bằng khoảng cách — LDA · KNN · SVM · SVC · Kernel

Đây là loạt giải thích từ phòng nghiên cứu dành cho người mới học vector và ma trận. Trên bản đồ sân vận động, **đội Ruồi giấm** (Thực tập sinh 1 Sia · Haru · X1) và **đội AbaBot** (Thực tập sinh 2 Moa · X2 · X3) thi đấu phân loại, và **Tiến sĩ** làm trọng tài. Ý tưởng chung cho mọi phương pháp chỉ có một: **gần thì cùng phe**.

| trang | Nội dung | Kết quả các vòng |
|---|---|---|
| [Mục lục](index.vi.html) | Hai đội, luật thi đấu, bức tranh tổng thể, bảng ký hiệu | — |
| [Phần 1 Tìm cờ (LDA)](part1_lda.vi.html) | Chương 1~5: thẻ vector, khoảng cách, trung bình (cờ), tích vô hướng (điểm bóng), tiêu chí Fisher | AbaBot 99.5% : Ruồi giấm 86.0% |
| [Phần 2 Bỏ phiếu láng giềng (KNN)](part2_knn.vi.html) | Chương 6~8: bỏ phiếu láng giềng, chọn k, chỉnh đơn vị | Ruồi giấm 87.5% : AbaBot 66.3% |
| [Phần 3 Hành lang rộng (SVM·SVC)](part3_svm.vi.html) | Chương 9~13: đường ranh giới, hành lang rộng nhất, vector hỗ trợ, C và SVC, phân biệt tên gọi (SVR) | AbaBot 99.5% : Ruồi giấm 83.5% |
| [Phần 4 Nâng sân khấu (kernel)](part4_kernel.vi.html) | Chương 14~17: nâng lên một chiều, kernel = điểm giống nhau, RBF, C và γ | Chung kết 96.0% : 96.0% hòa |
| [Phòng luyện tập](practice/index.vi.html) | Văn phòng cờ · Văn phòng xếp câu lạc bộ · Công trường hành lang · Phòng chiếu sáng sân khấu (12 nhiệm vụ, tự động phán quyết) | — |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản dịch tương ứng. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cách làm
- Câu chữ nằm trong `data/*.py` (câu chữ theo từng phần, nhân vật chung, chú thích viết tắt, tài liệu tham khảo), và `python3 build.py` tạo ra HTML.
- Thí nghiệm và tính toán cuộc thi chạy trực tiếp trên trình duyệt: `assets/ml.js` (khoảng cách·KNN·SVM-SMO), dữ liệu ở `assets/data.js`.
- Nhân vật là pixel art kiểu RPG 16-bit do `assets/sprites.js` vẽ bằng code. Ảnh bìa được vẽ trên lưới 480×270 bằng `tools/cover.html`, rồi phóng to 4 lần (NEAREST) thành WebP không mất dữ liệu.
- Kiểm tra số trong trang: `python3 tools/verify_numbers.py` (đối chiếu với scikit-learn).
- Chỉ mục tri thức và bản gốc gói: thư mục `kg/` (kg.json · refs.json · meta.json).

## Tài liệu tham khảo
Infographic MLTut 「Distance & Kernel Methods」, infographic eeanimation 「Linear Discriminant Analysis」 Phần 1~4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James và cộng sự (2013).

Mọi con số đều được tính trên dữ liệu ví dụ dạy học do chính loạt bài này tạo ra.

Viết bởi Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 距離で分ける分類大会 — LDA · KNN · SVM · SVC · カーネル

ベクトルと行列を初めて学ぶ方のための研究室解説シリーズです。グラウンドの地図の上で**ショウジョウバエ組**（助手 シア · ハル · X1）と**アバボット組**（助手 モア · X2 · X3）が分類大会を戦い、**博士**が審判を務めます。すべての方法に共通して流れる考えは一つ、**近いなら同じ仲間**です。

| ページ | 内容 | ラウンド結果 |
|---|---|---|
| [目次](index.ja.html) | 二つのチーム、大会のルール、全体像、記号辞典 | — |
| [パート1 旗を探す（LDA）](part1_lda.ja.html) | 第1〜5章：ベクトルのカード、距離、平均（旗）、内積（影のスコア）、Fisherの基準 | アバボット99.5% : ショウジョウバエ86.0% |
| [パート2 近隣投票（KNN）](part2_knn.ja.html) | 第6〜8章：近隣投票、kの選び方、単位を揃える | ショウジョウバエ87.5% : アバボット66.3% |
| [パート3 広い廊下（SVM·SVC）](part3_svm.ja.html) | 第9〜13章：境界の線、もっとも広い廊下、サポートベクター、CとSVC、名前の整理（SVR） | アバボット99.5% : ショウジョウバエ83.5% |
| [パート4 舞台を持ち上げる（カーネル）](part4_kernel.ja.html) | 第14〜17章：一次元上げる、カーネル = 類似度、RBF、CとΓ | 決勝 96.0% : 96.0% 引き分け |
| [実戦練習場](practice/index.ja.html) | 旗本部 · 部活配属事務所 · 廊下工事現場 · 舞台照明室（ミッション12、自動判定） | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 作り方
- 文言は `data/*.py`（パートごとの文言、共通のキャラクター・略語・参考資料）にあり、`python3 build.py` がHTMLを作ります。
- 実験・大会の計算はブラウザ上で直接行います：`assets/ml.js`（距離・KNN・SVM-SMO）、データは `assets/data.js`。
- キャラクターは `assets/sprites.js` がコードで描く16ビットRPG風のピクセルアートです。表紙は `tools/cover.html` で480×270の格子に描いた後、4倍（NEAREST）でロスレスWebPに拡大しました。
- ページの数字の検算：`python3 tools/verify_numbers.py`（scikit-learnと照合）。
- 知識索引・パッケージの原本：`kg/` フォルダ（kg.json · refs.json · meta.json）。

## 参考資料
MLTut 「Distance & Kernel Methods」 インフォグラフィック、eeanimation 「Linear Discriminant Analysis」 Part 1〜4 インフォグラフィック、Fisher (1936)、Cover & Hart (1967)、Boser·Guyon·Vapnik (1992)、Cortes & Vapnik (1995)、Platt (1998)、James ら (2013)。

数字はすべて、このシリーズのために作った教育用の例データで計算しました。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="en"></a>

# Classification contest by distance — LDA · KNN · SVM · SVC · Kernel

This is a lab-style explainer series for people learning vectors and matrices for the first time. On the field map, the **Fruit Fly team** (Intern 1 Sia · Haru · X1) and the **AbaBot team** (Intern 2 Moa · X2 · X3) compete in a classification contest, with **Doctor** as referee. One idea runs through every method: **if they're close, they're on the same team.**

| pages | Content | Round results |
|---|---|---|
| [Contents](index.en.html) | The two teams, contest rules, the big picture, a symbol glossary | — |
| [Part 1 Finding the flag (LDA)](part1_lda.en.html) | Chapters 1–5: vector cards, distance, averages (flags), dot products (shadow scores), Fisher's criterion | AbaBot 99.5% : Fruit Fly 86.0% |
| [Part 2 Neighbor vote (KNN)](part2_knn.en.html) | Chapters 6–8: neighbor voting, choosing k, matching units | Fruit Fly 87.5% : AbaBot 66.3% |
| [Part 3 Wide corridor (SVM·SVC)](part3_svm.en.html) | Chapters 9–13: the boundary line, the widest corridor, support vectors, C and SVC, naming (SVR) | AbaBot 99.5% : Fruit Fly 83.5% |
| [Part 4 Lifting the stage (kernel)](part4_kernel.en.html) | Chapters 14–17: raising a dimension, kernel = similarity score, RBF, C and γ | Final 96.0% : 96.0% draw |
| [Practice range](practice/index.en.html) | Flag headquarters · Club assignment office · Corridor construction site · Stage lighting booth (12 missions, judged automatically) | — |

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: when you first visit a Korean page and your browser language is supported, it switches to that language edition. If you come in through a translated URL, it opens as is.
- Add something like `?lang=en` to the end of the URL to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## How it's made
- The text lives in `data/*.py` (per-part text, shared characters, abbreviations, references), and `python3 build.py` generates the HTML.
- The experiments and contest calculations run directly in the browser: `assets/ml.js` (distance, KNN, SVM-SMO), data in `assets/data.js`.
- The characters are 16-bit RPG-style pixel art drawn in code by `assets/sprites.js`. The cover was drawn on a 480×270 grid with `tools/cover.html`, then lossless WebP was scaled up 4× (NEAREST).
- Checking the page numbers: `python3 tools/verify_numbers.py` (compared against scikit-learn).
- Knowledge index and bundle source: the `kg/` folder (kg.json · refs.json · meta.json).

## References
MLTut "Distance & Kernel Methods" infographic, eeanimation "Linear Discriminant Analysis" Parts 1–4 infographic, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James et al. (2013).

All numbers were calculated from teaching example data made for this series.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 按距离分类的大赛 — LDA · KNN · SVM · SVC · 核

这是为初学向量与矩阵的读者准备的实验室讲解系列。在运动场地图上，**果蝇队**（实习生1 西娅 · Haru · X1）与**算盘宝队**（实习生2 茉雅 · X2 · X3）进行分类大赛，**博士**担任裁判。所有方法共同的想法只有一个：**靠近的就是同一边**。

| 页 | 内容 | 回合结果 |
|---|---|---|
| [目录](index.zh.html) | 两支队伍、比赛规则、整体图景、符号词典 | — |
| [第 1 部分 找旗子（LDA）](part1_lda.zh.html) | 第 1~5 章：向量卡片、距离、平均（旗子）、内积（阴影得分）、Fisher 标准 | 算盘宝 99.5% : 果蝇 86.0% |
| [第 2 部分 邻居投票（KNN）](part2_knn.zh.html) | 第 6~8 章：邻居投票、选择 k、统一单位 | 果蝇 87.5% : 算盘宝 66.3% |
| [第 3 部分 宽走廊（SVM·SVC）](part3_svm.zh.html) | 第 9~13 章：分界线、最宽的走廊、支持向量、C 与 SVC、名称整理（SVR） | 算盘宝 99.5% : 果蝇 83.5% |
| [第 4 部分 舞台提起（核）](part4_kernel.zh.html) | 第 14~17 章：升一维、核 = 相似度得分、RBF、C 与 γ | 决赛 96.0% : 96.0% 平局 |
| [实战练习场](practice/index.zh.html) | 旗子总部 · 社团分配办公室 · 走廊施工现场 · 舞台灯光室（12 个任务，自动判定） | — |

## 语言

本系列提供韩语原文与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，将切换到对应语言版本。若直接以译文网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 制作方法
- 文案位于 `data/*.py`（各部分文案、共享角色、缩写与参考资料），由 `python3 build.py` 生成 HTML。
- 实验与比赛计算直接在浏览器中进行：`assets/ml.js`（距离·KNN·SVM-SMO），数据位于 `assets/data.js`。
- 角色是由 `assets/sprites.js` 用代码绘制的 16 位 RPG 风像素艺术。封面用 `tools/cover.html` 在 480×270 网格上绘制，再以 4 倍（NEAREST）无损 WebP 放大。
- 页面数字校验：`python3 tools/verify_numbers.py`（与 scikit-learn 对照）。
- 知识索引与打包源文件：`kg/` 文件夹（kg.json · refs.json · meta.json）。

## 参考资料
MLTut 《Distance & Kernel Methods》信息图，eeanimation 《Linear Discriminant Analysis》Part 1~4 信息图，Fisher (1936)，Cover & Hart (1967)，Boser·Guyon·Vapnik (1992)，Cortes & Vapnik (1995)，Platt (1998)，James 等 (2013)。

所有数字均为本系列专门制作的教学示例数据计算得出。

撰文 · 安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo 公司 CEO

---

<a id="ja"></a>

# 距離で分ける分類大会 — LDA · KNN · SVM · SVC · カーネル

ベクトルと行列を初めて学ぶ方のための研究室解説シリーズです。グラウンドの地図の上で**ショウジョウバエ組**（助手 シア · ハル · X1）と**アバボット組**（助手 モア · X2 · X3）が分類大会を戦い、**博士**が審判を務めます。すべての方法に共通して流れる考えは一つ、**近いなら同じ仲間**です。

| ページ | 内容 | ラウンド結果 |
|---|---|---|
| [目次](index.ja.html) | 二つのチーム、大会のルール、全体像、記号辞典 | — |
| [パート1 旗を探す（LDA）](part1_lda.ja.html) | 第1〜5章：ベクトルのカード、距離、平均（旗）、内積（影のスコア）、Fisherの基準 | アバボット99.5% : ショウジョウバエ86.0% |
| [パート2 近隣投票（KNN）](part2_knn.ja.html) | 第6〜8章：近隣投票、kの選び方、単位を揃える | ショウジョウバエ87.5% : アバボット66.3% |
| [パート3 広い廊下（SVM·SVC）](part3_svm.ja.html) | 第9〜13章：境界の線、もっとも広い廊下、サポートベクター、CとSVC、名前の整理（SVR） | アバボット99.5% : ショウジョウバエ83.5% |
| [パート4 舞台を持ち上げる（カーネル）](part4_kernel.ja.html) | 第14〜17章：一次元上げる、カーネル = 類似度、RBF、CとΓ | 決勝 96.0% : 96.0% 引き分け |
| [実戦練習場](practice/index.ja.html) | 旗本部 · 部活配属事務所 · 廊下工事現場 · 舞台照明室（ミッション12、自動判定） | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 作り方
- 文言は `data/*.py`（パートごとの文言、共通のキャラクター・略語・参考資料）にあり、`python3 build.py` がHTMLを作ります。
- 実験・大会の計算はブラウザ上で直接行います：`assets/ml.js`（距離・KNN・SVM-SMO）、データは `assets/data.js`。
- キャラクターは `assets/sprites.js` がコードで描く16ビットRPG風のピクセルアートです。表紙は `tools/cover.html` で480×270の格子に描いた後、4倍（NEAREST）でロスレスWebPに拡大しました。
- ページの数字の検算：`python3 tools/verify_numbers.py`（scikit-learnと照合）。
- 知識索引・パッケージの原本：`kg/` フォルダ（kg.json · refs.json · meta.json）。

## 参考資料
MLTut 「Distance & Kernel Methods」 インフォグラフィック、eeanimation 「Linear Discriminant Analysis」 Part 1〜4 インフォグラフィック、Fisher (1936)、Cover & Hart (1967)、Boser·Guyon·Vapnik (1992)、Cortes & Vapnik (1995)、Platt (1998)、James ら (2013)。

数字はすべて、このシリーズのために作った教育用の例データで計算しました。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="uz"></a>

# Masofa bilan ajratuvchi tasnif musobaqasi — LDA · KNN · SVM · SVC · yadro

Vektor va matritsalarni birinchi marta oʻrganayotganlar uchun laboratoriya sharhlari seriyasi. Yugurish maydoni xaritasida **Drozofila jamoasi** (Stajyor 1 Sia · Haru · X1) va **AbaBot jamoasi** (Stajyor 2 Moa · X2 · X3) tasnif musobaqasida bellashadi, **Doktor** hakamlik qiladi. Barcha usullarda bitta umumiy gʻoya bor: **yaqin boʻlsa bir tomonda**.

| bet | Mazmun | Raund natijalari |
|---|---|---|
| [Mundarija](index.uz.html) | Ikki jamoa, musobaqa qoidalari, umumiy manzara, belgilar lugʻati | — |
| [1-qism Bayroq topish (LDA)](part1_lda.uz.html) | 1–5-boblar: vektor kartalari, masofa, oʻrtacha (bayroq), ichki koʻpaytma (soya bahosi), Fisher mezoni | AbaBot 99.5% : Drozofila 86.0% |
| [2-qism Qoʻshnilar ovozi (KNN)](part2_knn.uz.html) | 6–8-boblar: qoʻshnilar ovozi, k ni tanlash, birlik moslash | Drozofila 87.5% : AbaBot 66.3% |
| [3-qism Keng yoʻlak (SVM·SVC)](part3_svm.uz.html) | 9–13-boblar: chegara chizigʻi, eng keng yoʻlak, tayanch vektorlar, C va SVC, nomlar (SVR) | AbaBot 99.5% : Drozofila 83.5% |
| [4-qism Sahnani koʻtarish (yadro)](part4_kernel.uz.html) | 14–17-boblar: bir oʻlchov yuqoriga, yadro = oʻxshashlik ball, RBF, C va γ | Final 96.0% : 96.0% durang |
| [Amaliy mashq maydoni](practice/index.uz.html) | Bayroq shtab · klub joylashtiruv xonasi · yoʻlak qurilish maydoni · sahna yoritish xonasi (12 vazifa, avtomatik hukm) | — |

## Til

Bu seriya oʻzbek tilida, shuningdek 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirilsa, oʻsha joy ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday yaratiladi
- Matnlar `data/*.py` da (qism matnlari, umumiy belgilar, qisqartmalar va manbalar). `python3 build.py` HTML yaratadi.
- Tajriba va musobaqa hisoblari brauzerda bajariladi: `assets/ml.js` (masofa · KNN · SVM-SMO), maʼlumot `assets/data.js`.
- Belgilar `assets/sprites.js` kod bilan chizgan 16-bit RPG uslubidagi piksel-art. Muqova `tools/cover.html` da 480×270 katakda chizilib, 4 baravar (NEAREST) yoʻqotishsiz WebP qilib kattalashtirilgan.
- Sahifa raqamlarini tekshirish: `python3 tools/verify_numbers.py` (scikit-learn bilan solishtiradi).
- Bilimlar indeksi va toʻplam manbasi: `kg/` papkasi (kg.json · refs.json · meta.json).

## Manbalar
MLTut «Distance & Kernel Methods» infografikasi, eeanimation «Linear Discriminant Analysis» 1–4-qism infografikasi, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James va boshqalar (2013).

Barcha raqamlar ushbu seriya uchun yaratilgan oʻquv misol maʼlumotlari bilan hisoblangan.

Matn · Anvar Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Турнир классификации по расстоянию — LDA · KNN · SVM · SVC · ядра

Серия лабораторных объяснений для тех, кто впервые знакомится с векторами и матрицами. На карте поля **команда дрозофилы** (стажёр 1 Сия · Хару · X1) и **команда АбаБота** (стажёр 2 Моа · X2 · X3) соревнуются в классификации, а **Доктор** судит. Общая мысль всех методов одна: **кто ближе — тот в той же команде**.

| стр. | Содержание | Итоги раундов |
|---|---|---|
| [Оглавление](index.ru.html) | Две команды, правила турнира, общая картина, словарь обозначений | — |
| [Часть 1 Поиск флажка (LDA)](part1_lda.ru.html) | Главы 1–5: карточки-векторы, расстояние, средние (флажки), скалярное произведение (балл тени), критерий Фишера | АбаБот 99.5% : дрозофила 86.0% |
| [Часть 2 Голосование соседей (KNN)](part2_knn.ru.html) | Главы 6–8: голосование соседей, выбор k, выравнивание единиц | Дрозофила 87.5% : АбаБот 66.3% |
| [Часть 3 Широкий коридор (SVM·SVC)](part3_svm.ru.html) | Главы 9–13: линия границы, самый широкий коридор, опорные векторы, C и SVC, уточнение названий (SVR) | АбаБот 99.5% : дрозофила 83.5% |
| [Часть 4 Поднимаем сцену (ядра)](part4_kernel.ru.html) | Главы 14–17: подъём на измерение, ядро = балл сходства, RBF, C и γ | Финал 96.0% : 96.0% ничья |
| [Тренировочная площадка](practice/index.ru.html) | Штаб флажка · Кабинет распределения в клубы · Стройка коридора · Осветительная комната сцены (12 заданий, автоматическая оценка) | — |

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык через поле 🌐 или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на нём. Если вы открыли адрес переводной версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Как это сделано
- Тексты находятся в `data/*.py` (тексты по частям, общие персонажи, сокращения и источники), `python3 build.py` собирает HTML.
- Эксперименты и расчёты турнира выполняются прямо в браузере: `assets/ml.js` (расстояния, KNN, SVM-SMO), данные — `assets/data.js`.
- Персонажи — пиксель-арт в стиле 16-битных RPG, их рисует код `assets/sprites.js`. Обложка нарисована в `tools/cover.html` на сетке 480×270 и увеличена в 4 раза (NEAREST) до беззвучного WebP без потерь.
- Проверка чисел на страницах: `python3 tools/verify_numbers.py` (сверка со scikit-learn).
- Исходники указателя знаний и пакетов: папка `kg/` (kg.json · refs.json · meta.json).

## Источники
Инфографика MLTut «Distance & Kernel Methods», инфографика eeanimation «Linear Discriminant Analysis» Части 1–4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James и др. (2013).

Все цифры рассчитаны на учебных примерах, созданных специально для этой серии.

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# Giải đấu phân loại bằng khoảng cách — LDA · KNN · SVM · SVC · Kernel

Đây là loạt giải thích từ phòng nghiên cứu dành cho người mới học vector và ma trận. Trên bản đồ sân vận động, **đội Ruồi giấm** (Thực tập sinh 1 Sia · Haru · X1) và **đội AbaBot** (Thực tập sinh 2 Moa · X2 · X3) thi đấu phân loại, và **Tiến sĩ** làm trọng tài. Ý tưởng chung cho mọi phương pháp chỉ có một: **gần thì cùng phe**.

| trang | Nội dung | Kết quả các vòng |
|---|---|---|
| [Mục lục](index.vi.html) | Hai đội, luật thi đấu, bức tranh tổng thể, bảng ký hiệu | — |
| [Phần 1 Tìm cờ (LDA)](part1_lda.vi.html) | Chương 1~5: thẻ vector, khoảng cách, trung bình (cờ), tích vô hướng (điểm bóng), tiêu chí Fisher | AbaBot 99.5% : Ruồi giấm 86.0% |
| [Phần 2 Bỏ phiếu láng giềng (KNN)](part2_knn.vi.html) | Chương 6~8: bỏ phiếu láng giềng, chọn k, chỉnh đơn vị | Ruồi giấm 87.5% : AbaBot 66.3% |
| [Phần 3 Hành lang rộng (SVM·SVC)](part3_svm.vi.html) | Chương 9~13: đường ranh giới, hành lang rộng nhất, vector hỗ trợ, C và SVC, phân biệt tên gọi (SVR) | AbaBot 99.5% : Ruồi giấm 83.5% |
| [Phần 4 Nâng sân khấu (kernel)](part4_kernel.vi.html) | Chương 14~17: nâng lên một chiều, kernel = điểm giống nhau, RBF, C và γ | Chung kết 96.0% : 96.0% hòa |
| [Phòng luyện tập](practice/index.vi.html) | Văn phòng cờ · Văn phòng xếp câu lạc bộ · Công trường hành lang · Phòng chiếu sáng sân khấu (12 nhiệm vụ, tự động phán quyết) | — |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản dịch tương ứng. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cách làm
- Câu chữ nằm trong `data/*.py` (câu chữ theo từng phần, nhân vật chung, chú thích viết tắt, tài liệu tham khảo), và `python3 build.py` tạo ra HTML.
- Thí nghiệm và tính toán cuộc thi chạy trực tiếp trên trình duyệt: `assets/ml.js` (khoảng cách·KNN·SVM-SMO), dữ liệu ở `assets/data.js`.
- Nhân vật là pixel art kiểu RPG 16-bit do `assets/sprites.js` vẽ bằng code. Ảnh bìa được vẽ trên lưới 480×270 bằng `tools/cover.html`, rồi phóng to 4 lần (NEAREST) thành WebP không mất dữ liệu.
- Kiểm tra số trong trang: `python3 tools/verify_numbers.py` (đối chiếu với scikit-learn).
- Chỉ mục tri thức và bản gốc gói: thư mục `kg/` (kg.json · refs.json · meta.json).

## Tài liệu tham khảo
Infographic MLTut 「Distance & Kernel Methods」, infographic eeanimation 「Linear Discriminant Analysis」 Phần 1~4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James và cộng sự (2013).

Mọi con số đều được tính trên dữ liệu ví dụ dạy học do chính loạt bài này tạo ra.

Viết bởi Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Masofa bilan ajratuvchi tasnif musobaqasi — LDA · KNN · SVM · SVC · yadro

Vektor va matritsalarni birinchi marta oʻrganayotganlar uchun laboratoriya sharhlari seriyasi. Yugurish maydoni xaritasida **Drozofila jamoasi** (Stajyor 1 Sia · Haru · X1) va **AbaBot jamoasi** (Stajyor 2 Moa · X2 · X3) tasnif musobaqasida bellashadi, **Doktor** hakamlik qiladi. Barcha usullarda bitta umumiy gʻoya bor: **yaqin boʻlsa bir tomonda**.

| bet | Mazmun | Raund natijalari |
|---|---|---|
| [Mundarija](index.uz.html) | Ikki jamoa, musobaqa qoidalari, umumiy manzara, belgilar lugʻati | — |
| [1-qism Bayroq topish (LDA)](part1_lda.uz.html) | 1–5-boblar: vektor kartalari, masofa, oʻrtacha (bayroq), ichki koʻpaytma (soya bahosi), Fisher mezoni | AbaBot 99.5% : Drozofila 86.0% |
| [2-qism Qoʻshnilar ovozi (KNN)](part2_knn.uz.html) | 6–8-boblar: qoʻshnilar ovozi, k ni tanlash, birlik moslash | Drozofila 87.5% : AbaBot 66.3% |
| [3-qism Keng yoʻlak (SVM·SVC)](part3_svm.uz.html) | 9–13-boblar: chegara chizigʻi, eng keng yoʻlak, tayanch vektorlar, C va SVC, nomlar (SVR) | AbaBot 99.5% : Drozofila 83.5% |
| [4-qism Sahnani koʻtarish (yadro)](part4_kernel.uz.html) | 14–17-boblar: bir oʻlchov yuqoriga, yadro = oʻxshashlik ball, RBF, C va γ | Final 96.0% : 96.0% durang |
| [Amaliy mashq maydoni](practice/index.uz.html) | Bayroq shtab · klub joylashtiruv xonasi · yoʻlak qurilish maydoni · sahna yoritish xonasi (12 vazifa, avtomatik hukm) | — |

## Til

Bu seriya oʻzbek tilida, shuningdek 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirilsa, oʻsha joy ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday yaratiladi
- Matnlar `data/*.py` da (qism matnlari, umumiy belgilar, qisqartmalar va manbalar). `python3 build.py` HTML yaratadi.
- Tajriba va musobaqa hisoblari brauzerda bajariladi: `assets/ml.js` (masofa · KNN · SVM-SMO), maʼlumot `assets/data.js`.
- Belgilar `assets/sprites.js` kod bilan chizgan 16-bit RPG uslubidagi piksel-art. Muqova `tools/cover.html` da 480×270 katakda chizilib, 4 baravar (NEAREST) yoʻqotishsiz WebP qilib kattalashtirilgan.
- Sahifa raqamlarini tekshirish: `python3 tools/verify_numbers.py` (scikit-learn bilan solishtiradi).
- Bilimlar indeksi va toʻplam manbasi: `kg/` papkasi (kg.json · refs.json · meta.json).

## Manbalar
MLTut «Distance & Kernel Methods» infografikasi, eeanimation «Linear Discriminant Analysis» 1–4-qism infografikasi, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James va boshqalar (2013).

Barcha raqamlar ushbu seriya uchun yaratilgan oʻquv misol maʼlumotlari bilan hisoblangan.

Matn · Anvar Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="en"></a>

# Classification contest by distance — LDA · KNN · SVM · SVC · Kernel

This is a lab-style explainer series for people learning vectors and matrices for the first time. On the field map, the **Fruit Fly team** (Intern 1 Sia · Haru · X1) and the **AbaBot team** (Intern 2 Moa · X2 · X3) compete in a classification contest, with **Doctor** as referee. One idea runs through every method: **if they're close, they're on the same team.**

| pages | Content | Round results |
|---|---|---|
| [Contents](index.en.html) | The two teams, contest rules, the big picture, a symbol glossary | — |
| [Part 1 Finding the flag (LDA)](part1_lda.en.html) | Chapters 1–5: vector cards, distance, averages (flags), dot products (shadow scores), Fisher's criterion | AbaBot 99.5% : Fruit Fly 86.0% |
| [Part 2 Neighbor vote (KNN)](part2_knn.en.html) | Chapters 6–8: neighbor voting, choosing k, matching units | Fruit Fly 87.5% : AbaBot 66.3% |
| [Part 3 Wide corridor (SVM·SVC)](part3_svm.en.html) | Chapters 9–13: the boundary line, the widest corridor, support vectors, C and SVC, naming (SVR) | AbaBot 99.5% : Fruit Fly 83.5% |
| [Part 4 Lifting the stage (kernel)](part4_kernel.en.html) | Chapters 14–17: raising a dimension, kernel = similarity score, RBF, C and γ | Final 96.0% : 96.0% draw |
| [Practice range](practice/index.en.html) | Flag headquarters · Club assignment office · Corridor construction site · Stage lighting booth (12 missions, judged automatically) | — |

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: when you first visit a Korean page and your browser language is supported, it switches to that language edition. If you come in through a translated URL, it opens as is.
- Add something like `?lang=en` to the end of the URL to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## How it's made
- The text lives in `data/*.py` (per-part text, shared characters, abbreviations, references), and `python3 build.py` generates the HTML.
- The experiments and contest calculations run directly in the browser: `assets/ml.js` (distance, KNN, SVM-SMO), data in `assets/data.js`.
- The characters are 16-bit RPG-style pixel art drawn in code by `assets/sprites.js`. The cover was drawn on a 480×270 grid with `tools/cover.html`, then lossless WebP was scaled up 4× (NEAREST).
- Checking the page numbers: `python3 tools/verify_numbers.py` (compared against scikit-learn).
- Knowledge index and bundle source: the `kg/` folder (kg.json · refs.json · meta.json).

## References
MLTut "Distance & Kernel Methods" infographic, eeanimation "Linear Discriminant Analysis" Parts 1–4 infographic, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James et al. (2013).

All numbers were calculated from teaching example data made for this series.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 按距离分类的大赛 — LDA · KNN · SVM · SVC · 核

这是为初学向量与矩阵的读者准备的实验室讲解系列。在运动场地图上，**果蝇队**（实习生1 西娅 · Haru · X1）与**算盘宝队**（实习生2 茉雅 · X2 · X3）进行分类大赛，**博士**担任裁判。所有方法共同的想法只有一个：**靠近的就是同一边**。

| 页 | 内容 | 回合结果 |
|---|---|---|
| [目录](index.zh.html) | 两支队伍、比赛规则、整体图景、符号词典 | — |
| [第 1 部分 找旗子（LDA）](part1_lda.zh.html) | 第 1~5 章：向量卡片、距离、平均（旗子）、内积（阴影得分）、Fisher 标准 | 算盘宝 99.5% : 果蝇 86.0% |
| [第 2 部分 邻居投票（KNN）](part2_knn.zh.html) | 第 6~8 章：邻居投票、选择 k、统一单位 | 果蝇 87.5% : 算盘宝 66.3% |
| [第 3 部分 宽走廊（SVM·SVC）](part3_svm.zh.html) | 第 9~13 章：分界线、最宽的走廊、支持向量、C 与 SVC、名称整理（SVR） | 算盘宝 99.5% : 果蝇 83.5% |
| [第 4 部分 舞台提起（核）](part4_kernel.zh.html) | 第 14~17 章：升一维、核 = 相似度得分、RBF、C 与 γ | 决赛 96.0% : 96.0% 平局 |
| [实战练习场](practice/index.zh.html) | 旗子总部 · 社团分配办公室 · 走廊施工现场 · 舞台灯光室（12 个任务，自动判定） | — |

## 语言

本系列提供韩语原文与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，将切换到对应语言版本。若直接以译文网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 制作方法
- 文案位于 `data/*.py`（各部分文案、共享角色、缩写与参考资料），由 `python3 build.py` 生成 HTML。
- 实验与比赛计算直接在浏览器中进行：`assets/ml.js`（距离·KNN·SVM-SMO），数据位于 `assets/data.js`。
- 角色是由 `assets/sprites.js` 用代码绘制的 16 位 RPG 风像素艺术。封面用 `tools/cover.html` 在 480×270 网格上绘制，再以 4 倍（NEAREST）无损 WebP 放大。
- 页面数字校验：`python3 tools/verify_numbers.py`（与 scikit-learn 对照）。
- 知识索引与打包源文件：`kg/` 文件夹（kg.json · refs.json · meta.json）。

## 参考资料
MLTut 《Distance & Kernel Methods》信息图，eeanimation 《Linear Discriminant Analysis》Part 1~4 信息图，Fisher (1936)，Cover & Hart (1967)，Boser·Guyon·Vapnik (1992)，Cortes & Vapnik (1995)，Platt (1998)，James 等 (2013)。

所有数字均为本系列专门制作的教学示例数据计算得出。

撰文 · 安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo 公司 CEO

---

<a id="ja"></a>

# 距離で分ける分類大会 — LDA · KNN · SVM · SVC · カーネル

ベクトルと行列を初めて学ぶ方のための研究室解説シリーズです。グラウンドの地図の上で**ショウジョウバエ組**（助手 シア · ハル · X1）と**アバボット組**（助手 モア · X2 · X3）が分類大会を戦い、**博士**が審判を務めます。すべての方法に共通して流れる考えは一つ、**近いなら同じ仲間**です。

| ページ | 内容 | ラウンド結果 |
|---|---|---|
| [目次](index.ja.html) | 二つのチーム、大会のルール、全体像、記号辞典 | — |
| [パート1 旗を探す（LDA）](part1_lda.ja.html) | 第1〜5章：ベクトルのカード、距離、平均（旗）、内積（影のスコア）、Fisherの基準 | アバボット99.5% : ショウジョウバエ86.0% |
| [パート2 近隣投票（KNN）](part2_knn.ja.html) | 第6〜8章：近隣投票、kの選び方、単位を揃える | ショウジョウバエ87.5% : アバボット66.3% |
| [パート3 広い廊下（SVM·SVC）](part3_svm.ja.html) | 第9〜13章：境界の線、もっとも広い廊下、サポートベクター、CとSVC、名前の整理（SVR） | アバボット99.5% : ショウジョウバエ83.5% |
| [パート4 舞台を持ち上げる（カーネル）](part4_kernel.ja.html) | 第14〜17章：一次元上げる、カーネル = 類似度、RBF、CとΓ | 決勝 96.0% : 96.0% 引き分け |
| [実戦練習場](practice/index.ja.html) | 旗本部 · 部活配属事務所 · 廊下工事現場 · 舞台照明室（ミッション12、自動判定） | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 作り方
- 文言は `data/*.py`（パートごとの文言、共通のキャラクター・略語・参考資料）にあり、`python3 build.py` がHTMLを作ります。
- 実験・大会の計算はブラウザ上で直接行います：`assets/ml.js`（距離・KNN・SVM-SMO）、データは `assets/data.js`。
- キャラクターは `assets/sprites.js` がコードで描く16ビットRPG風のピクセルアートです。表紙は `tools/cover.html` で480×270の格子に描いた後、4倍（NEAREST）でロスレスWebPに拡大しました。
- ページの数字の検算：`python3 tools/verify_numbers.py`（scikit-learnと照合）。
- 知識索引・パッケージの原本：`kg/` フォルダ（kg.json · refs.json · meta.json）。

## 参考資料
MLTut 「Distance & Kernel Methods」 インフォグラフィック、eeanimation 「Linear Discriminant Analysis」 Part 1〜4 インフォグラフィック、Fisher (1936)、Cover & Hart (1967)、Boser·Guyon·Vapnik (1992)、Cortes & Vapnik (1995)、Platt (1998)、James ら (2013)。

数字はすべて、このシリーズのために作った教育用の例データで計算しました。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="uz"></a>

# Masofa bilan ajratuvchi tasnif musobaqasi — LDA · KNN · SVM · SVC · yadro

Vektor va matritsalarni birinchi marta oʻrganayotganlar uchun laboratoriya sharhlari seriyasi. Yugurish maydoni xaritasida **Drozofila jamoasi** (Stajyor 1 Sia · Haru · X1) va **AbaBot jamoasi** (Stajyor 2 Moa · X2 · X3) tasnif musobaqasida bellashadi, **Doktor** hakamlik qiladi. Barcha usullarda bitta umumiy gʻoya bor: **yaqin boʻlsa bir tomonda**.

| bet | Mazmun | Raund natijalari |
|---|---|---|
| [Mundarija](index.uz.html) | Ikki jamoa, musobaqa qoidalari, umumiy manzara, belgilar lugʻati | — |
| [1-qism Bayroq topish (LDA)](part1_lda.uz.html) | 1–5-boblar: vektor kartalari, masofa, oʻrtacha (bayroq), ichki koʻpaytma (soya bahosi), Fisher mezoni | AbaBot 99.5% : Drozofila 86.0% |
| [2-qism Qoʻshnilar ovozi (KNN)](part2_knn.uz.html) | 6–8-boblar: qoʻshnilar ovozi, k ni tanlash, birlik moslash | Drozofila 87.5% : AbaBot 66.3% |
| [3-qism Keng yoʻlak (SVM·SVC)](part3_svm.uz.html) | 9–13-boblar: chegara chizigʻi, eng keng yoʻlak, tayanch vektorlar, C va SVC, nomlar (SVR) | AbaBot 99.5% : Drozofila 83.5% |
| [4-qism Sahnani koʻtarish (yadro)](part4_kernel.uz.html) | 14–17-boblar: bir oʻlchov yuqoriga, yadro = oʻxshashlik ball, RBF, C va γ | Final 96.0% : 96.0% durang |
| [Amaliy mashq maydoni](practice/index.uz.html) | Bayroq shtab · klub joylashtiruv xonasi · yoʻlak qurilish maydoni · sahna yoritish xonasi (12 vazifa, avtomatik hukm) | — |

## Til

Bu seriya oʻzbek tilida, shuningdek 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirilsa, oʻsha joy ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday yaratiladi
- Matnlar `data/*.py` da (qism matnlari, umumiy belgilar, qisqartmalar va manbalar). `python3 build.py` HTML yaratadi.
- Tajriba va musobaqa hisoblari brauzerda bajariladi: `assets/ml.js` (masofa · KNN · SVM-SMO), maʼlumot `assets/data.js`.
- Belgilar `assets/sprites.js` kod bilan chizgan 16-bit RPG uslubidagi piksel-art. Muqova `tools/cover.html` da 480×270 katakda chizilib, 4 baravar (NEAREST) yoʻqotishsiz WebP qilib kattalashtirilgan.
- Sahifa raqamlarini tekshirish: `python3 tools/verify_numbers.py` (scikit-learn bilan solishtiradi).
- Bilimlar indeksi va toʻplam manbasi: `kg/` papkasi (kg.json · refs.json · meta.json).

## Manbalar
MLTut «Distance & Kernel Methods» infografikasi, eeanimation «Linear Discriminant Analysis» 1–4-qism infografikasi, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James va boshqalar (2013).

Barcha raqamlar ushbu seriya uchun yaratilgan oʻquv misol maʼlumotlari bilan hisoblangan.

Matn · Anvar Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Турнир классификации по расстоянию — LDA · KNN · SVM · SVC · ядра

Серия лабораторных объяснений для тех, кто впервые знакомится с векторами и матрицами. На карте поля **команда дрозофилы** (стажёр 1 Сия · Хару · X1) и **команда АбаБота** (стажёр 2 Моа · X2 · X3) соревнуются в классификации, а **Доктор** судит. Общая мысль всех методов одна: **кто ближе — тот в той же команде**.

| стр. | Содержание | Итоги раундов |
|---|---|---|
| [Оглавление](index.ru.html) | Две команды, правила турнира, общая картина, словарь обозначений | — |
| [Часть 1 Поиск флажка (LDA)](part1_lda.ru.html) | Главы 1–5: карточки-векторы, расстояние, средние (флажки), скалярное произведение (балл тени), критерий Фишера | АбаБот 99.5% : дрозофила 86.0% |
| [Часть 2 Голосование соседей (KNN)](part2_knn.ru.html) | Главы 6–8: голосование соседей, выбор k, выравнивание единиц | Дрозофила 87.5% : АбаБот 66.3% |
| [Часть 3 Широкий коридор (SVM·SVC)](part3_svm.ru.html) | Главы 9–13: линия границы, самый широкий коридор, опорные векторы, C и SVC, уточнение названий (SVR) | АбаБот 99.5% : дрозофила 83.5% |
| [Часть 4 Поднимаем сцену (ядра)](part4_kernel.ru.html) | Главы 14–17: подъём на измерение, ядро = балл сходства, RBF, C и γ | Финал 96.0% : 96.0% ничья |
| [Тренировочная площадка](practice/index.ru.html) | Штаб флажка · Кабинет распределения в клубы · Стройка коридора · Осветительная комната сцены (12 заданий, автоматическая оценка) | — |

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык через поле 🌐 или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на нём. Если вы открыли адрес переводной версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Как это сделано
- Тексты находятся в `data/*.py` (тексты по частям, общие персонажи, сокращения и источники), `python3 build.py` собирает HTML.
- Эксперименты и расчёты турнира выполняются прямо в браузере: `assets/ml.js` (расстояния, KNN, SVM-SMO), данные — `assets/data.js`.
- Персонажи — пиксель-арт в стиле 16-битных RPG, их рисует код `assets/sprites.js`. Обложка нарисована в `tools/cover.html` на сетке 480×270 и увеличена в 4 раза (NEAREST) до беззвучного WebP без потерь.
- Проверка чисел на страницах: `python3 tools/verify_numbers.py` (сверка со scikit-learn).
- Исходники указателя знаний и пакетов: папка `kg/` (kg.json · refs.json · meta.json).

## Источники
Инфографика MLTut «Distance & Kernel Methods», инфографика eeanimation «Linear Discriminant Analysis» Части 1–4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James и др. (2013).

Все цифры рассчитаны на учебных примерах, созданных специально для этой серии.

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# Giải đấu phân loại bằng khoảng cách — LDA · KNN · SVM · SVC · Kernel

Đây là loạt giải thích từ phòng nghiên cứu dành cho người mới học vector và ma trận. Trên bản đồ sân vận động, **đội Ruồi giấm** (Thực tập sinh 1 Sia · Haru · X1) và **đội AbaBot** (Thực tập sinh 2 Moa · X2 · X3) thi đấu phân loại, và **Tiến sĩ** làm trọng tài. Ý tưởng chung cho mọi phương pháp chỉ có một: **gần thì cùng phe**.

| trang | Nội dung | Kết quả các vòng |
|---|---|---|
| [Mục lục](index.vi.html) | Hai đội, luật thi đấu, bức tranh tổng thể, bảng ký hiệu | — |
| [Phần 1 Tìm cờ (LDA)](part1_lda.vi.html) | Chương 1~5: thẻ vector, khoảng cách, trung bình (cờ), tích vô hướng (điểm bóng), tiêu chí Fisher | AbaBot 99.5% : Ruồi giấm 86.0% |
| [Phần 2 Bỏ phiếu láng giềng (KNN)](part2_knn.vi.html) | Chương 6~8: bỏ phiếu láng giềng, chọn k, chỉnh đơn vị | Ruồi giấm 87.5% : AbaBot 66.3% |
| [Phần 3 Hành lang rộng (SVM·SVC)](part3_svm.vi.html) | Chương 9~13: đường ranh giới, hành lang rộng nhất, vector hỗ trợ, C và SVC, phân biệt tên gọi (SVR) | AbaBot 99.5% : Ruồi giấm 83.5% |
| [Phần 4 Nâng sân khấu (kernel)](part4_kernel.vi.html) | Chương 14~17: nâng lên một chiều, kernel = điểm giống nhau, RBF, C và γ | Chung kết 96.0% : 96.0% hòa |
| [Phòng luyện tập](practice/index.vi.html) | Văn phòng cờ · Văn phòng xếp câu lạc bộ · Công trường hành lang · Phòng chiếu sáng sân khấu (12 nhiệm vụ, tự động phán quyết) | — |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản dịch tương ứng. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cách làm
- Câu chữ nằm trong `data/*.py` (câu chữ theo từng phần, nhân vật chung, chú thích viết tắt, tài liệu tham khảo), và `python3 build.py` tạo ra HTML.
- Thí nghiệm và tính toán cuộc thi chạy trực tiếp trên trình duyệt: `assets/ml.js` (khoảng cách·KNN·SVM-SMO), dữ liệu ở `assets/data.js`.
- Nhân vật là pixel art kiểu RPG 16-bit do `assets/sprites.js` vẽ bằng code. Ảnh bìa được vẽ trên lưới 480×270 bằng `tools/cover.html`, rồi phóng to 4 lần (NEAREST) thành WebP không mất dữ liệu.
- Kiểm tra số trong trang: `python3 tools/verify_numbers.py` (đối chiếu với scikit-learn).
- Chỉ mục tri thức và bản gốc gói: thư mục `kg/` (kg.json · refs.json · meta.json).

## Tài liệu tham khảo
Infographic MLTut 「Distance & Kernel Methods」, infographic eeanimation 「Linear Discriminant Analysis」 Phần 1~4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James và cộng sự (2013).

Mọi con số đều được tính trên dữ liệu ví dụ dạy học do chính loạt bài này tạo ra.

Viết bởi Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Турнир классификации по расстоянию — LDA · KNN · SVM · SVC · ядра

Серия лабораторных объяснений для тех, кто впервые знакомится с векторами и матрицами. На карте поля **команда дрозофилы** (стажёр 1 Сия · Хару · X1) и **команда АбаБота** (стажёр 2 Моа · X2 · X3) соревнуются в классификации, а **Доктор** судит. Общая мысль всех методов одна: **кто ближе — тот в той же команде**.

| стр. | Содержание | Итоги раундов |
|---|---|---|
| [Оглавление](index.ru.html) | Две команды, правила турнира, общая картина, словарь обозначений | — |
| [Часть 1 Поиск флажка (LDA)](part1_lda.ru.html) | Главы 1–5: карточки-векторы, расстояние, средние (флажки), скалярное произведение (балл тени), критерий Фишера | АбаБот 99.5% : дрозофила 86.0% |
| [Часть 2 Голосование соседей (KNN)](part2_knn.ru.html) | Главы 6–8: голосование соседей, выбор k, выравнивание единиц | Дрозофила 87.5% : АбаБот 66.3% |
| [Часть 3 Широкий коридор (SVM·SVC)](part3_svm.ru.html) | Главы 9–13: линия границы, самый широкий коридор, опорные векторы, C и SVC, уточнение названий (SVR) | АбаБот 99.5% : дрозофила 83.5% |
| [Часть 4 Поднимаем сцену (ядра)](part4_kernel.ru.html) | Главы 14–17: подъём на измерение, ядро = балл сходства, RBF, C и γ | Финал 96.0% : 96.0% ничья |
| [Тренировочная площадка](practice/index.ru.html) | Штаб флажка · Кабинет распределения в клубы · Стройка коридора · Осветительная комната сцены (12 заданий, автоматическая оценка) | — |

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык через поле 🌐 или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на нём. Если вы открыли адрес переводной версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Как это сделано
- Тексты находятся в `data/*.py` (тексты по частям, общие персонажи, сокращения и источники), `python3 build.py` собирает HTML.
- Эксперименты и расчёты турнира выполняются прямо в браузере: `assets/ml.js` (расстояния, KNN, SVM-SMO), данные — `assets/data.js`.
- Персонажи — пиксель-арт в стиле 16-битных RPG, их рисует код `assets/sprites.js`. Обложка нарисована в `tools/cover.html` на сетке 480×270 и увеличена в 4 раза (NEAREST) до беззвучного WebP без потерь.
- Проверка чисел на страницах: `python3 tools/verify_numbers.py` (сверка со scikit-learn).
- Исходники указателя знаний и пакетов: папка `kg/` (kg.json · refs.json · meta.json).

## Источники
Инфографика MLTut «Distance & Kernel Methods», инфографика eeanimation «Linear Discriminant Analysis» Части 1–4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James и др. (2013).

Все цифры рассчитаны на учебных примерах, созданных специально для этой серии.

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="en"></a>

# Classification contest by distance — LDA · KNN · SVM · SVC · Kernel

This is a lab-style explainer series for people learning vectors and matrices for the first time. On the field map, the **Fruit Fly team** (Intern 1 Sia · Haru · X1) and the **AbaBot team** (Intern 2 Moa · X2 · X3) compete in a classification contest, with **Doctor** as referee. One idea runs through every method: **if they're close, they're on the same team.**

| pages | Content | Round results |
|---|---|---|
| [Contents](index.en.html) | The two teams, contest rules, the big picture, a symbol glossary | — |
| [Part 1 Finding the flag (LDA)](part1_lda.en.html) | Chapters 1–5: vector cards, distance, averages (flags), dot products (shadow scores), Fisher's criterion | AbaBot 99.5% : Fruit Fly 86.0% |
| [Part 2 Neighbor vote (KNN)](part2_knn.en.html) | Chapters 6–8: neighbor voting, choosing k, matching units | Fruit Fly 87.5% : AbaBot 66.3% |
| [Part 3 Wide corridor (SVM·SVC)](part3_svm.en.html) | Chapters 9–13: the boundary line, the widest corridor, support vectors, C and SVC, naming (SVR) | AbaBot 99.5% : Fruit Fly 83.5% |
| [Part 4 Lifting the stage (kernel)](part4_kernel.en.html) | Chapters 14–17: raising a dimension, kernel = similarity score, RBF, C and γ | Final 96.0% : 96.0% draw |
| [Practice range](practice/index.en.html) | Flag headquarters · Club assignment office · Corridor construction site · Stage lighting booth (12 missions, judged automatically) | — |

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: when you first visit a Korean page and your browser language is supported, it switches to that language edition. If you come in through a translated URL, it opens as is.
- Add something like `?lang=en` to the end of the URL to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## How it's made
- The text lives in `data/*.py` (per-part text, shared characters, abbreviations, references), and `python3 build.py` generates the HTML.
- The experiments and contest calculations run directly in the browser: `assets/ml.js` (distance, KNN, SVM-SMO), data in `assets/data.js`.
- The characters are 16-bit RPG-style pixel art drawn in code by `assets/sprites.js`. The cover was drawn on a 480×270 grid with `tools/cover.html`, then lossless WebP was scaled up 4× (NEAREST).
- Checking the page numbers: `python3 tools/verify_numbers.py` (compared against scikit-learn).
- Knowledge index and bundle source: the `kg/` folder (kg.json · refs.json · meta.json).

## References
MLTut "Distance & Kernel Methods" infographic, eeanimation "Linear Discriminant Analysis" Parts 1–4 infographic, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James et al. (2013).

All numbers were calculated from teaching example data made for this series.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 按距离分类的大赛 — LDA · KNN · SVM · SVC · 核

这是为初学向量与矩阵的读者准备的实验室讲解系列。在运动场地图上，**果蝇队**（实习生1 西娅 · Haru · X1）与**算盘宝队**（实习生2 茉雅 · X2 · X3）进行分类大赛，**博士**担任裁判。所有方法共同的想法只有一个：**靠近的就是同一边**。

| 页 | 内容 | 回合结果 |
|---|---|---|
| [目录](index.zh.html) | 两支队伍、比赛规则、整体图景、符号词典 | — |
| [第 1 部分 找旗子（LDA）](part1_lda.zh.html) | 第 1~5 章：向量卡片、距离、平均（旗子）、内积（阴影得分）、Fisher 标准 | 算盘宝 99.5% : 果蝇 86.0% |
| [第 2 部分 邻居投票（KNN）](part2_knn.zh.html) | 第 6~8 章：邻居投票、选择 k、统一单位 | 果蝇 87.5% : 算盘宝 66.3% |
| [第 3 部分 宽走廊（SVM·SVC）](part3_svm.zh.html) | 第 9~13 章：分界线、最宽的走廊、支持向量、C 与 SVC、名称整理（SVR） | 算盘宝 99.5% : 果蝇 83.5% |
| [第 4 部分 舞台提起（核）](part4_kernel.zh.html) | 第 14~17 章：升一维、核 = 相似度得分、RBF、C 与 γ | 决赛 96.0% : 96.0% 平局 |
| [实战练习场](practice/index.zh.html) | 旗子总部 · 社团分配办公室 · 走廊施工现场 · 舞台灯光室（12 个任务，自动判定） | — |

## 语言

本系列提供韩语原文与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，将切换到对应语言版本。若直接以译文网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 制作方法
- 文案位于 `data/*.py`（各部分文案、共享角色、缩写与参考资料），由 `python3 build.py` 生成 HTML。
- 实验与比赛计算直接在浏览器中进行：`assets/ml.js`（距离·KNN·SVM-SMO），数据位于 `assets/data.js`。
- 角色是由 `assets/sprites.js` 用代码绘制的 16 位 RPG 风像素艺术。封面用 `tools/cover.html` 在 480×270 网格上绘制，再以 4 倍（NEAREST）无损 WebP 放大。
- 页面数字校验：`python3 tools/verify_numbers.py`（与 scikit-learn 对照）。
- 知识索引与打包源文件：`kg/` 文件夹（kg.json · refs.json · meta.json）。

## 参考资料
MLTut 《Distance & Kernel Methods》信息图，eeanimation 《Linear Discriminant Analysis》Part 1~4 信息图，Fisher (1936)，Cover & Hart (1967)，Boser·Guyon·Vapnik (1992)，Cortes & Vapnik (1995)，Platt (1998)，James 等 (2013)。

所有数字均为本系列专门制作的教学示例数据计算得出。

撰文 · 安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo 公司 CEO

---

<a id="ja"></a>

# 距離で分ける分類大会 — LDA · KNN · SVM · SVC · カーネル

ベクトルと行列を初めて学ぶ方のための研究室解説シリーズです。グラウンドの地図の上で**ショウジョウバエ組**（助手 シア · ハル · X1）と**アバボット組**（助手 モア · X2 · X3）が分類大会を戦い、**博士**が審判を務めます。すべての方法に共通して流れる考えは一つ、**近いなら同じ仲間**です。

| ページ | 内容 | ラウンド結果 |
|---|---|---|
| [目次](index.ja.html) | 二つのチーム、大会のルール、全体像、記号辞典 | — |
| [パート1 旗を探す（LDA）](part1_lda.ja.html) | 第1〜5章：ベクトルのカード、距離、平均（旗）、内積（影のスコア）、Fisherの基準 | アバボット99.5% : ショウジョウバエ86.0% |
| [パート2 近隣投票（KNN）](part2_knn.ja.html) | 第6〜8章：近隣投票、kの選び方、単位を揃える | ショウジョウバエ87.5% : アバボット66.3% |
| [パート3 広い廊下（SVM·SVC）](part3_svm.ja.html) | 第9〜13章：境界の線、もっとも広い廊下、サポートベクター、CとSVC、名前の整理（SVR） | アバボット99.5% : ショウジョウバエ83.5% |
| [パート4 舞台を持ち上げる（カーネル）](part4_kernel.ja.html) | 第14〜17章：一次元上げる、カーネル = 類似度、RBF、CとΓ | 決勝 96.0% : 96.0% 引き分け |
| [実戦練習場](practice/index.ja.html) | 旗本部 · 部活配属事務所 · 廊下工事現場 · 舞台照明室（ミッション12、自動判定） | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 作り方
- 文言は `data/*.py`（パートごとの文言、共通のキャラクター・略語・参考資料）にあり、`python3 build.py` がHTMLを作ります。
- 実験・大会の計算はブラウザ上で直接行います：`assets/ml.js`（距離・KNN・SVM-SMO）、データは `assets/data.js`。
- キャラクターは `assets/sprites.js` がコードで描く16ビットRPG風のピクセルアートです。表紙は `tools/cover.html` で480×270の格子に描いた後、4倍（NEAREST）でロスレスWebPに拡大しました。
- ページの数字の検算：`python3 tools/verify_numbers.py`（scikit-learnと照合）。
- 知識索引・パッケージの原本：`kg/` フォルダ（kg.json · refs.json · meta.json）。

## 参考資料
MLTut 「Distance & Kernel Methods」 インフォグラフィック、eeanimation 「Linear Discriminant Analysis」 Part 1〜4 インフォグラフィック、Fisher (1936)、Cover & Hart (1967)、Boser·Guyon·Vapnik (1992)、Cortes & Vapnik (1995)、Platt (1998)、James ら (2013)。

数字はすべて、このシリーズのために作った教育用の例データで計算しました。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="uz"></a>

# Masofa bilan ajratuvchi tasnif musobaqasi — LDA · KNN · SVM · SVC · yadro

Vektor va matritsalarni birinchi marta oʻrganayotganlar uchun laboratoriya sharhlari seriyasi. Yugurish maydoni xaritasida **Drozofila jamoasi** (Stajyor 1 Sia · Haru · X1) va **AbaBot jamoasi** (Stajyor 2 Moa · X2 · X3) tasnif musobaqasida bellashadi, **Doktor** hakamlik qiladi. Barcha usullarda bitta umumiy gʻoya bor: **yaqin boʻlsa bir tomonda**.

| bet | Mazmun | Raund natijalari |
|---|---|---|
| [Mundarija](index.uz.html) | Ikki jamoa, musobaqa qoidalari, umumiy manzara, belgilar lugʻati | — |
| [1-qism Bayroq topish (LDA)](part1_lda.uz.html) | 1–5-boblar: vektor kartalari, masofa, oʻrtacha (bayroq), ichki koʻpaytma (soya bahosi), Fisher mezoni | AbaBot 99.5% : Drozofila 86.0% |
| [2-qism Qoʻshnilar ovozi (KNN)](part2_knn.uz.html) | 6–8-boblar: qoʻshnilar ovozi, k ni tanlash, birlik moslash | Drozofila 87.5% : AbaBot 66.3% |
| [3-qism Keng yoʻlak (SVM·SVC)](part3_svm.uz.html) | 9–13-boblar: chegara chizigʻi, eng keng yoʻlak, tayanch vektorlar, C va SVC, nomlar (SVR) | AbaBot 99.5% : Drozofila 83.5% |
| [4-qism Sahnani koʻtarish (yadro)](part4_kernel.uz.html) | 14–17-boblar: bir oʻlchov yuqoriga, yadro = oʻxshashlik ball, RBF, C va γ | Final 96.0% : 96.0% durang |
| [Amaliy mashq maydoni](practice/index.uz.html) | Bayroq shtab · klub joylashtiruv xonasi · yoʻlak qurilish maydoni · sahna yoritish xonasi (12 vazifa, avtomatik hukm) | — |

## Til

Bu seriya oʻzbek tilida, shuningdek 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirilsa, oʻsha joy ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday yaratiladi
- Matnlar `data/*.py` da (qism matnlari, umumiy belgilar, qisqartmalar va manbalar). `python3 build.py` HTML yaratadi.
- Tajriba va musobaqa hisoblari brauzerda bajariladi: `assets/ml.js` (masofa · KNN · SVM-SMO), maʼlumot `assets/data.js`.
- Belgilar `assets/sprites.js` kod bilan chizgan 16-bit RPG uslubidagi piksel-art. Muqova `tools/cover.html` da 480×270 katakda chizilib, 4 baravar (NEAREST) yoʻqotishsiz WebP qilib kattalashtirilgan.
- Sahifa raqamlarini tekshirish: `python3 tools/verify_numbers.py` (scikit-learn bilan solishtiradi).
- Bilimlar indeksi va toʻplam manbasi: `kg/` papkasi (kg.json · refs.json · meta.json).

## Manbalar
MLTut «Distance & Kernel Methods» infografikasi, eeanimation «Linear Discriminant Analysis» 1–4-qism infografikasi, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James va boshqalar (2013).

Barcha raqamlar ushbu seriya uchun yaratilgan oʻquv misol maʼlumotlari bilan hisoblangan.

Matn · Anvar Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Турнир классификации по расстоянию — LDA · KNN · SVM · SVC · ядра

Серия лабораторных объяснений для тех, кто впервые знакомится с векторами и матрицами. На карте поля **команда дрозофилы** (стажёр 1 Сия · Хару · X1) и **команда АбаБота** (стажёр 2 Моа · X2 · X3) соревнуются в классификации, а **Доктор** судит. Общая мысль всех методов одна: **кто ближе — тот в той же команде**.

| стр. | Содержание | Итоги раундов |
|---|---|---|
| [Оглавление](index.ru.html) | Две команды, правила турнира, общая картина, словарь обозначений | — |
| [Часть 1 Поиск флажка (LDA)](part1_lda.ru.html) | Главы 1–5: карточки-векторы, расстояние, средние (флажки), скалярное произведение (балл тени), критерий Фишера | АбаБот 99.5% : дрозофила 86.0% |
| [Часть 2 Голосование соседей (KNN)](part2_knn.ru.html) | Главы 6–8: голосование соседей, выбор k, выравнивание единиц | Дрозофила 87.5% : АбаБот 66.3% |
| [Часть 3 Широкий коридор (SVM·SVC)](part3_svm.ru.html) | Главы 9–13: линия границы, самый широкий коридор, опорные векторы, C и SVC, уточнение названий (SVR) | АбаБот 99.5% : дрозофила 83.5% |
| [Часть 4 Поднимаем сцену (ядра)](part4_kernel.ru.html) | Главы 14–17: подъём на измерение, ядро = балл сходства, RBF, C и γ | Финал 96.0% : 96.0% ничья |
| [Тренировочная площадка](practice/index.ru.html) | Штаб флажка · Кабинет распределения в клубы · Стройка коридора · Осветительная комната сцены (12 заданий, автоматическая оценка) | — |

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык через поле 🌐 или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на нём. Если вы открыли адрес переводной версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Как это сделано
- Тексты находятся в `data/*.py` (тексты по частям, общие персонажи, сокращения и источники), `python3 build.py` собирает HTML.
- Эксперименты и расчёты турнира выполняются прямо в браузере: `assets/ml.js` (расстояния, KNN, SVM-SMO), данные — `assets/data.js`.
- Персонажи — пиксель-арт в стиле 16-битных RPG, их рисует код `assets/sprites.js`. Обложка нарисована в `tools/cover.html` на сетке 480×270 и увеличена в 4 раза (NEAREST) до беззвучного WebP без потерь.
- Проверка чисел на страницах: `python3 tools/verify_numbers.py` (сверка со scikit-learn).
- Исходники указателя знаний и пакетов: папка `kg/` (kg.json · refs.json · meta.json).

## Источники
Инфографика MLTut «Distance & Kernel Methods», инфографика eeanimation «Linear Discriminant Analysis» Части 1–4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James и др. (2013).

Все цифры рассчитаны на учебных примерах, созданных специально для этой серии.

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# Giải đấu phân loại bằng khoảng cách — LDA · KNN · SVM · SVC · Kernel

Đây là loạt giải thích từ phòng nghiên cứu dành cho người mới học vector và ma trận. Trên bản đồ sân vận động, **đội Ruồi giấm** (Thực tập sinh 1 Sia · Haru · X1) và **đội AbaBot** (Thực tập sinh 2 Moa · X2 · X3) thi đấu phân loại, và **Tiến sĩ** làm trọng tài. Ý tưởng chung cho mọi phương pháp chỉ có một: **gần thì cùng phe**.

| trang | Nội dung | Kết quả các vòng |
|---|---|---|
| [Mục lục](index.vi.html) | Hai đội, luật thi đấu, bức tranh tổng thể, bảng ký hiệu | — |
| [Phần 1 Tìm cờ (LDA)](part1_lda.vi.html) | Chương 1~5: thẻ vector, khoảng cách, trung bình (cờ), tích vô hướng (điểm bóng), tiêu chí Fisher | AbaBot 99.5% : Ruồi giấm 86.0% |
| [Phần 2 Bỏ phiếu láng giềng (KNN)](part2_knn.vi.html) | Chương 6~8: bỏ phiếu láng giềng, chọn k, chỉnh đơn vị | Ruồi giấm 87.5% : AbaBot 66.3% |
| [Phần 3 Hành lang rộng (SVM·SVC)](part3_svm.vi.html) | Chương 9~13: đường ranh giới, hành lang rộng nhất, vector hỗ trợ, C và SVC, phân biệt tên gọi (SVR) | AbaBot 99.5% : Ruồi giấm 83.5% |
| [Phần 4 Nâng sân khấu (kernel)](part4_kernel.vi.html) | Chương 14~17: nâng lên một chiều, kernel = điểm giống nhau, RBF, C và γ | Chung kết 96.0% : 96.0% hòa |
| [Phòng luyện tập](practice/index.vi.html) | Văn phòng cờ · Văn phòng xếp câu lạc bộ · Công trường hành lang · Phòng chiếu sáng sân khấu (12 nhiệm vụ, tự động phán quyết) | — |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản dịch tương ứng. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cách làm
- Câu chữ nằm trong `data/*.py` (câu chữ theo từng phần, nhân vật chung, chú thích viết tắt, tài liệu tham khảo), và `python3 build.py` tạo ra HTML.
- Thí nghiệm và tính toán cuộc thi chạy trực tiếp trên trình duyệt: `assets/ml.js` (khoảng cách·KNN·SVM-SMO), dữ liệu ở `assets/data.js`.
- Nhân vật là pixel art kiểu RPG 16-bit do `assets/sprites.js` vẽ bằng code. Ảnh bìa được vẽ trên lưới 480×270 bằng `tools/cover.html`, rồi phóng to 4 lần (NEAREST) thành WebP không mất dữ liệu.
- Kiểm tra số trong trang: `python3 tools/verify_numbers.py` (đối chiếu với scikit-learn).
- Chỉ mục tri thức và bản gốc gói: thư mục `kg/` (kg.json · refs.json · meta.json).

## Tài liệu tham khảo
Infographic MLTut 「Distance & Kernel Methods」, infographic eeanimation 「Linear Discriminant Analysis」 Phần 1~4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James và cộng sự (2013).

Mọi con số đều được tính trên dữ liệu ví dụ dạy học do chính loạt bài này tạo ra.

Viết bởi Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Giải đấu phân loại bằng khoảng cách — LDA · KNN · SVM · SVC · Kernel

Đây là loạt giải thích từ phòng nghiên cứu dành cho người mới học vector và ma trận. Trên bản đồ sân vận động, **đội Ruồi giấm** (Thực tập sinh 1 Sia · Haru · X1) và **đội AbaBot** (Thực tập sinh 2 Moa · X2 · X3) thi đấu phân loại, và **Tiến sĩ** làm trọng tài. Ý tưởng chung cho mọi phương pháp chỉ có một: **gần thì cùng phe**.

| trang | Nội dung | Kết quả các vòng |
|---|---|---|
| [Mục lục](index.vi.html) | Hai đội, luật thi đấu, bức tranh tổng thể, bảng ký hiệu | — |
| [Phần 1 Tìm cờ (LDA)](part1_lda.vi.html) | Chương 1~5: thẻ vector, khoảng cách, trung bình (cờ), tích vô hướng (điểm bóng), tiêu chí Fisher | AbaBot 99.5% : Ruồi giấm 86.0% |
| [Phần 2 Bỏ phiếu láng giềng (KNN)](part2_knn.vi.html) | Chương 6~8: bỏ phiếu láng giềng, chọn k, chỉnh đơn vị | Ruồi giấm 87.5% : AbaBot 66.3% |
| [Phần 3 Hành lang rộng (SVM·SVC)](part3_svm.vi.html) | Chương 9~13: đường ranh giới, hành lang rộng nhất, vector hỗ trợ, C và SVC, phân biệt tên gọi (SVR) | AbaBot 99.5% : Ruồi giấm 83.5% |
| [Phần 4 Nâng sân khấu (kernel)](part4_kernel.vi.html) | Chương 14~17: nâng lên một chiều, kernel = điểm giống nhau, RBF, C và γ | Chung kết 96.0% : 96.0% hòa |
| [Phòng luyện tập](practice/index.vi.html) | Văn phòng cờ · Văn phòng xếp câu lạc bộ · Công trường hành lang · Phòng chiếu sáng sân khấu (12 nhiệm vụ, tự động phán quyết) | — |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản dịch tương ứng. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cách làm
- Câu chữ nằm trong `data/*.py` (câu chữ theo từng phần, nhân vật chung, chú thích viết tắt, tài liệu tham khảo), và `python3 build.py` tạo ra HTML.
- Thí nghiệm và tính toán cuộc thi chạy trực tiếp trên trình duyệt: `assets/ml.js` (khoảng cách·KNN·SVM-SMO), dữ liệu ở `assets/data.js`.
- Nhân vật là pixel art kiểu RPG 16-bit do `assets/sprites.js` vẽ bằng code. Ảnh bìa được vẽ trên lưới 480×270 bằng `tools/cover.html`, rồi phóng to 4 lần (NEAREST) thành WebP không mất dữ liệu.
- Kiểm tra số trong trang: `python3 tools/verify_numbers.py` (đối chiếu với scikit-learn).
- Chỉ mục tri thức và bản gốc gói: thư mục `kg/` (kg.json · refs.json · meta.json).

## Tài liệu tham khảo
Infographic MLTut 「Distance & Kernel Methods」, infographic eeanimation 「Linear Discriminant Analysis」 Phần 1~4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James và cộng sự (2013).

Mọi con số đều được tính trên dữ liệu ví dụ dạy học do chính loạt bài này tạo ra.

Viết bởi Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo

---

<a id="en"></a>

# Classification contest by distance — LDA · KNN · SVM · SVC · Kernel

This is a lab-style explainer series for people learning vectors and matrices for the first time. On the field map, the **Fruit Fly team** (Intern 1 Sia · Haru · X1) and the **AbaBot team** (Intern 2 Moa · X2 · X3) compete in a classification contest, with **Doctor** as referee. One idea runs through every method: **if they're close, they're on the same team.**

| pages | Content | Round results |
|---|---|---|
| [Contents](index.en.html) | The two teams, contest rules, the big picture, a symbol glossary | — |
| [Part 1 Finding the flag (LDA)](part1_lda.en.html) | Chapters 1–5: vector cards, distance, averages (flags), dot products (shadow scores), Fisher's criterion | AbaBot 99.5% : Fruit Fly 86.0% |
| [Part 2 Neighbor vote (KNN)](part2_knn.en.html) | Chapters 6–8: neighbor voting, choosing k, matching units | Fruit Fly 87.5% : AbaBot 66.3% |
| [Part 3 Wide corridor (SVM·SVC)](part3_svm.en.html) | Chapters 9–13: the boundary line, the widest corridor, support vectors, C and SVC, naming (SVR) | AbaBot 99.5% : Fruit Fly 83.5% |
| [Part 4 Lifting the stage (kernel)](part4_kernel.en.html) | Chapters 14–17: raising a dimension, kernel = similarity score, RBF, C and γ | Final 96.0% : 96.0% draw |
| [Practice range](practice/index.en.html) | Flag headquarters · Club assignment office · Corridor construction site · Stage lighting booth (12 missions, judged automatically) | — |

## Language

This series is available in the original Korean and six translated editions.

- How to choose: pick from the 🌐 language selector in the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: when you first visit a Korean page and your browser language is supported, it switches to that language edition. If you come in through a translated URL, it opens as is.
- Add something like `?lang=en` to the end of the URL to open directly in that language.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## How it's made
- The text lives in `data/*.py` (per-part text, shared characters, abbreviations, references), and `python3 build.py` generates the HTML.
- The experiments and contest calculations run directly in the browser: `assets/ml.js` (distance, KNN, SVM-SMO), data in `assets/data.js`.
- The characters are 16-bit RPG-style pixel art drawn in code by `assets/sprites.js`. The cover was drawn on a 480×270 grid with `tools/cover.html`, then lossless WebP was scaled up 4× (NEAREST).
- Checking the page numbers: `python3 tools/verify_numbers.py` (compared against scikit-learn).
- Knowledge index and bundle source: the `kg/` folder (kg.json · refs.json · meta.json).

## References
MLTut "Distance & Kernel Methods" infographic, eeanimation "Linear Discriminant Analysis" Parts 1–4 infographic, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James et al. (2013).

All numbers were calculated from teaching example data made for this series.

Written by Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · CEO, M-Robo Inc.

---

<a id="zh"></a>

# 按距离分类的大赛 — LDA · KNN · SVM · SVC · 核

这是为初学向量与矩阵的读者准备的实验室讲解系列。在运动场地图上，**果蝇队**（实习生1 西娅 · Haru · X1）与**算盘宝队**（实习生2 茉雅 · X2 · X3）进行分类大赛，**博士**担任裁判。所有方法共同的想法只有一个：**靠近的就是同一边**。

| 页 | 内容 | 回合结果 |
|---|---|---|
| [目录](index.zh.html) | 两支队伍、比赛规则、整体图景、符号词典 | — |
| [第 1 部分 找旗子（LDA）](part1_lda.zh.html) | 第 1~5 章：向量卡片、距离、平均（旗子）、内积（阴影得分）、Fisher 标准 | 算盘宝 99.5% : 果蝇 86.0% |
| [第 2 部分 邻居投票（KNN）](part2_knn.zh.html) | 第 6~8 章：邻居投票、选择 k、统一单位 | 果蝇 87.5% : 算盘宝 66.3% |
| [第 3 部分 宽走廊（SVM·SVC）](part3_svm.zh.html) | 第 9~13 章：分界线、最宽的走廊、支持向量、C 与 SVC、名称整理（SVR） | 算盘宝 99.5% : 果蝇 83.5% |
| [第 4 部分 舞台提起（核）](part4_kernel.zh.html) | 第 14~17 章：升一维、核 = 相似度得分、RBF、C 与 γ | 决赛 96.0% : 96.0% 平局 |
| [实战练习场](practice/index.zh.html) | 旗子总部 · 社团分配办公室 · 走廊施工现场 · 舞台灯光室（12 个任务，自动判定） | — |

## 语言

本系列提供韩语原文与 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，将切换到对应语言版本。若直接以译文网址进入，则保持不变。
- 在网址末尾加上 `?lang=en` 之类的参数，即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 制作方法
- 文案位于 `data/*.py`（各部分文案、共享角色、缩写与参考资料），由 `python3 build.py` 生成 HTML。
- 实验与比赛计算直接在浏览器中进行：`assets/ml.js`（距离·KNN·SVM-SMO），数据位于 `assets/data.js`。
- 角色是由 `assets/sprites.js` 用代码绘制的 16 位 RPG 风像素艺术。封面用 `tools/cover.html` 在 480×270 网格上绘制，再以 4 倍（NEAREST）无损 WebP 放大。
- 页面数字校验：`python3 tools/verify_numbers.py`（与 scikit-learn 对照）。
- 知识索引与打包源文件：`kg/` 文件夹（kg.json · refs.json · meta.json）。

## 参考资料
MLTut 《Distance & Kernel Methods》信息图，eeanimation 《Linear Discriminant Analysis》Part 1~4 信息图，Fisher (1936)，Cover & Hart (1967)，Boser·Guyon·Vapnik (1992)，Cortes & Vapnik (1995)，Platt (1998)，James 等 (2013)。

所有数字均为本系列专门制作的教学示例数据计算得出。

撰文 · 安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo 公司 CEO

---

<a id="ja"></a>

# 距離で分ける分類大会 — LDA · KNN · SVM · SVC · カーネル

ベクトルと行列を初めて学ぶ方のための研究室解説シリーズです。グラウンドの地図の上で**ショウジョウバエ組**（助手 シア · ハル · X1）と**アバボット組**（助手 モア · X2 · X3）が分類大会を戦い、**博士**が審判を務めます。すべての方法に共通して流れる考えは一つ、**近いなら同じ仲間**です。

| ページ | 内容 | ラウンド結果 |
|---|---|---|
| [目次](index.ja.html) | 二つのチーム、大会のルール、全体像、記号辞典 | — |
| [パート1 旗を探す（LDA）](part1_lda.ja.html) | 第1〜5章：ベクトルのカード、距離、平均（旗）、内積（影のスコア）、Fisherの基準 | アバボット99.5% : ショウジョウバエ86.0% |
| [パート2 近隣投票（KNN）](part2_knn.ja.html) | 第6〜8章：近隣投票、kの選び方、単位を揃える | ショウジョウバエ87.5% : アバボット66.3% |
| [パート3 広い廊下（SVM·SVC）](part3_svm.ja.html) | 第9〜13章：境界の線、もっとも広い廊下、サポートベクター、CとSVC、名前の整理（SVR） | アバボット99.5% : ショウジョウバエ83.5% |
| [パート4 舞台を持ち上げる（カーネル）](part4_kernel.ja.html) | 第14〜17章：一次元上げる、カーネル = 類似度、RBF、CとΓ | 決勝 96.0% : 96.0% 引き分け |
| [実戦練習場](practice/index.ja.html) | 旗本部 · 部活配属事務所 · 廊下工事現場 · 舞台照明室（ミッション12、自動判定） | — |

## 言語

このシリーズは韓国語の原本と外国語版6つで見ることができます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語であれば、その言語版へ移動します。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 作り方
- 文言は `data/*.py`（パートごとの文言、共通のキャラクター・略語・参考資料）にあり、`python3 build.py` がHTMLを作ります。
- 実験・大会の計算はブラウザ上で直接行います：`assets/ml.js`（距離・KNN・SVM-SMO）、データは `assets/data.js`。
- キャラクターは `assets/sprites.js` がコードで描く16ビットRPG風のピクセルアートです。表紙は `tools/cover.html` で480×270の格子に描いた後、4倍（NEAREST）でロスレスWebPに拡大しました。
- ページの数字の検算：`python3 tools/verify_numbers.py`（scikit-learnと照合）。
- 知識索引・パッケージの原本：`kg/` フォルダ（kg.json · refs.json · meta.json）。

## 参考資料
MLTut 「Distance & Kernel Methods」 インフォグラフィック、eeanimation 「Linear Discriminant Analysis」 Part 1〜4 インフォグラフィック、Fisher (1936)、Cover & Hart (1967)、Boser·Guyon·Vapnik (1992)、Cortes & Vapnik (1995)、Platt (1998)、James ら (2013)。

数字はすべて、このシリーズのために作った教育用の例データで計算しました。

文・安相善 (https://adminmrobo.github.io/who_am_i/who_am_i.html) · (株)M-Robo 代表

---

<a id="uz"></a>

# Masofa bilan ajratuvchi tasnif musobaqasi — LDA · KNN · SVM · SVC · yadro

Vektor va matritsalarni birinchi marta oʻrganayotganlar uchun laboratoriya sharhlari seriyasi. Yugurish maydoni xaritasida **Drozofila jamoasi** (Stajyor 1 Sia · Haru · X1) va **AbaBot jamoasi** (Stajyor 2 Moa · X2 · X3) tasnif musobaqasida bellashadi, **Doktor** hakamlik qiladi. Barcha usullarda bitta umumiy gʻoya bor: **yaqin boʻlsa bir tomonda**.

| bet | Mazmun | Raund natijalari |
|---|---|---|
| [Mundarija](index.uz.html) | Ikki jamoa, musobaqa qoidalari, umumiy manzara, belgilar lugʻati | — |
| [1-qism Bayroq topish (LDA)](part1_lda.uz.html) | 1–5-boblar: vektor kartalari, masofa, oʻrtacha (bayroq), ichki koʻpaytma (soya bahosi), Fisher mezoni | AbaBot 99.5% : Drozofila 86.0% |
| [2-qism Qoʻshnilar ovozi (KNN)](part2_knn.uz.html) | 6–8-boblar: qoʻshnilar ovozi, k ni tanlash, birlik moslash | Drozofila 87.5% : AbaBot 66.3% |
| [3-qism Keng yoʻlak (SVM·SVC)](part3_svm.uz.html) | 9–13-boblar: chegara chizigʻi, eng keng yoʻlak, tayanch vektorlar, C va SVC, nomlar (SVR) | AbaBot 99.5% : Drozofila 83.5% |
| [4-qism Sahnani koʻtarish (yadro)](part4_kernel.uz.html) | 14–17-boblar: bir oʻlchov yuqoriga, yadro = oʻxshashlik ball, RBF, C va γ | Final 96.0% : 96.0% durang |
| [Amaliy mashq maydoni](practice/index.uz.html) | Bayroq shtab · klub joylashtiruv xonasi · yoʻlak qurilish maydoni · sahna yoritish xonasi (12 vazifa, avtomatik hukm) | — |

## Til

Bu seriya oʻzbek tilida, shuningdek 6 ta tarjimada koʻrish mumkin.

- Tanlash usuli: sahifa yuqori menyusidagi 🌐 til tanlash katagi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manziliga kirilsa, oʻsha joy ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tarjima fayli `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday yaratiladi
- Matnlar `data/*.py` da (qism matnlari, umumiy belgilar, qisqartmalar va manbalar). `python3 build.py` HTML yaratadi.
- Tajriba va musobaqa hisoblari brauzerda bajariladi: `assets/ml.js` (masofa · KNN · SVM-SMO), maʼlumot `assets/data.js`.
- Belgilar `assets/sprites.js` kod bilan chizgan 16-bit RPG uslubidagi piksel-art. Muqova `tools/cover.html` da 480×270 katakda chizilib, 4 baravar (NEAREST) yoʻqotishsiz WebP qilib kattalashtirilgan.
- Sahifa raqamlarini tekshirish: `python3 tools/verify_numbers.py` (scikit-learn bilan solishtiradi).
- Bilimlar indeksi va toʻplam manbasi: `kg/` papkasi (kg.json · refs.json · meta.json).

## Manbalar
MLTut «Distance & Kernel Methods» infografikasi, eeanimation «Linear Discriminant Analysis» 1–4-qism infografikasi, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James va boshqalar (2013).

Barcha raqamlar ushbu seriya uchun yaratilgan oʻquv misol maʼlumotlari bilan hisoblangan.

Matn · Anvar Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · M-Robo kompaniyasi rahbari

---

<a id="ru"></a>

# Турнир классификации по расстоянию — LDA · KNN · SVM · SVC · ядра

Серия лабораторных объяснений для тех, кто впервые знакомится с векторами и матрицами. На карте поля **команда дрозофилы** (стажёр 1 Сия · Хару · X1) и **команда АбаБота** (стажёр 2 Моа · X2 · X3) соревнуются в классификации, а **Доктор** судит. Общая мысль всех методов одна: **кто ближе — тот в той же команде**.

| стр. | Содержание | Итоги раундов |
|---|---|---|
| [Оглавление](index.ru.html) | Две команды, правила турнира, общая картина, словарь обозначений | — |
| [Часть 1 Поиск флажка (LDA)](part1_lda.ru.html) | Главы 1–5: карточки-векторы, расстояние, средние (флажки), скалярное произведение (балл тени), критерий Фишера | АбаБот 99.5% : дрозофила 86.0% |
| [Часть 2 Голосование соседей (KNN)](part2_knn.ru.html) | Главы 6–8: голосование соседей, выбор k, выравнивание единиц | Дрозофила 87.5% : АбаБот 66.3% |
| [Часть 3 Широкий коридор (SVM·SVC)](part3_svm.ru.html) | Главы 9–13: линия границы, самый широкий коридор, опорные векторы, C и SVC, уточнение названий (SVR) | АбаБот 99.5% : дрозофила 83.5% |
| [Часть 4 Поднимаем сцену (ядра)](part4_kernel.ru.html) | Главы 14–17: подъём на измерение, ядро = балл сходства, RBF, C и γ | Финал 96.0% : 96.0% ничья |
| [Тренировочная площадка](practice/index.ru.html) | Штаб флажка · Кабинет распределения в клубы · Стройка коридора · Осветительная комната сцены (12 заданий, автоматическая оценка) | — |

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите язык через поле 🌐 или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на нём. Если вы открыли адрес переводной версии, она откроется сразу.
- Чтобы сразу открыть нужный язык, добавьте к адресу `?lang=en` (или другой код).
- Файлы языковых версий называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Как это сделано
- Тексты находятся в `data/*.py` (тексты по частям, общие персонажи, сокращения и источники), `python3 build.py` собирает HTML.
- Эксперименты и расчёты турнира выполняются прямо в браузере: `assets/ml.js` (расстояния, KNN, SVM-SMO), данные — `assets/data.js`.
- Персонажи — пиксель-арт в стиле 16-битных RPG, их рисует код `assets/sprites.js`. Обложка нарисована в `tools/cover.html` на сетке 480×270 и увеличена в 4 раза (NEAREST) до беззвучного WebP без потерь.
- Проверка чисел на страницах: `python3 tools/verify_numbers.py` (сверка со scikit-learn).
- Исходники указателя знаний и пакетов: папка `kg/` (kg.json · refs.json · meta.json).

## Источники
Инфографика MLTut «Distance & Kernel Methods», инфографика eeanimation «Linear Discriminant Analysis» Части 1–4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James и др. (2013).

Все цифры рассчитаны на учебных примерах, созданных специально для этой серии.

Текст · Ан Сансун (https://adminmrobo.github.io/who_am_i/who_am_i.html) · генеральный директор M-Robo

---

<a id="vi"></a>

# Giải đấu phân loại bằng khoảng cách — LDA · KNN · SVM · SVC · Kernel

Đây là loạt giải thích từ phòng nghiên cứu dành cho người mới học vector và ma trận. Trên bản đồ sân vận động, **đội Ruồi giấm** (Thực tập sinh 1 Sia · Haru · X1) và **đội AbaBot** (Thực tập sinh 2 Moa · X2 · X3) thi đấu phân loại, và **Tiến sĩ** làm trọng tài. Ý tưởng chung cho mọi phương pháp chỉ có một: **gần thì cùng phe**.

| trang | Nội dung | Kết quả các vòng |
|---|---|---|
| [Mục lục](index.vi.html) | Hai đội, luật thi đấu, bức tranh tổng thể, bảng ký hiệu | — |
| [Phần 1 Tìm cờ (LDA)](part1_lda.vi.html) | Chương 1~5: thẻ vector, khoảng cách, trung bình (cờ), tích vô hướng (điểm bóng), tiêu chí Fisher | AbaBot 99.5% : Ruồi giấm 86.0% |
| [Phần 2 Bỏ phiếu láng giềng (KNN)](part2_knn.vi.html) | Chương 6~8: bỏ phiếu láng giềng, chọn k, chỉnh đơn vị | Ruồi giấm 87.5% : AbaBot 66.3% |
| [Phần 3 Hành lang rộng (SVM·SVC)](part3_svm.vi.html) | Chương 9~13: đường ranh giới, hành lang rộng nhất, vector hỗ trợ, C và SVC, phân biệt tên gọi (SVR) | AbaBot 99.5% : Ruồi giấm 83.5% |
| [Phần 4 Nâng sân khấu (kernel)](part4_kernel.vi.html) | Chương 14~17: nâng lên một chiều, kernel = điểm giống nhau, RBF, C và γ | Chung kết 96.0% : 96.0% hòa |
| [Phòng luyện tập](practice/index.vi.html) | Văn phòng cờ · Văn phòng xếp câu lạc bộ · Công trường hành lang · Phòng chiếu sáng sân khấu (12 nhiệm vụ, tự động phán quyết) | — |

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ngôn ngữ ở menu trên cùng hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản dịch tương ứng. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản dịch có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/knn_svc_svm_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Cách làm
- Câu chữ nằm trong `data/*.py` (câu chữ theo từng phần, nhân vật chung, chú thích viết tắt, tài liệu tham khảo), và `python3 build.py` tạo ra HTML.
- Thí nghiệm và tính toán cuộc thi chạy trực tiếp trên trình duyệt: `assets/ml.js` (khoảng cách·KNN·SVM-SMO), dữ liệu ở `assets/data.js`.
- Nhân vật là pixel art kiểu RPG 16-bit do `assets/sprites.js` vẽ bằng code. Ảnh bìa được vẽ trên lưới 480×270 bằng `tools/cover.html`, rồi phóng to 4 lần (NEAREST) thành WebP không mất dữ liệu.
- Kiểm tra số trong trang: `python3 tools/verify_numbers.py` (đối chiếu với scikit-learn).
- Chỉ mục tri thức và bản gốc gói: thư mục `kg/` (kg.json · refs.json · meta.json).

## Tài liệu tham khảo
Infographic MLTut 「Distance & Kernel Methods」, infographic eeanimation 「Linear Discriminant Analysis」 Phần 1~4, Fisher (1936), Cover & Hart (1967), Boser·Guyon·Vapnik (1992), Cortes & Vapnik (1995), Platt (1998), James và cộng sự (2013).

Mọi con số đều được tính trên dữ liệu ví dụ dạy học do chính loạt bài này tạo ra.

Viết bởi Ahn Sangsun (https://adminmrobo.github.io/who_am_i/who_am_i.html) · Giám đốc điều hành M-Robo
