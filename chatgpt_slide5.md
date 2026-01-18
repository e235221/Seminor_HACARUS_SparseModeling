---
theme: seriph
title: スパースモデリングの画像処理への発展的応用
subtitle: 欠損補間・異常検知・超解像を，辞書学習と疎表現で統一的に扱う
info: false
class: text-center
transition: slide-left
mdc: true
---

# スパースモデリングの画像処理への発展的応用
## 欠損補間，異常検知，超解像

---

# ねらい
- 3つの課題を「同じ数式の言葉」で整理する
- 中心となる仮定：画像パッチは辞書で疎に表現できる
- 統一表現：  
  $$\mathbf{Y}=\mathbf{D}\mathbf{X}$$  
  ここで $\mathbf{D}$ は辞書，$\mathbf{X}$ はスパース係数

---

# 記法の約束
- スカラー：$\boldsymbol{\lambda},\boldsymbol{\sigma},\boldsymbol{\epsilon}$  
- ベクトル：$\mathbf{y},\mathbf{x},\mathbf{m}$  
- 行列：$\mathbf{Y},\mathbf{X},\mathbf{D},\mathbf{A}$  
- 次元例（パッチ単位）  
  - $\mathbf{y}\in\mathbb{R}^{\boldsymbol{m}}$（1パッチをベクトル化）  
  - $\mathbf{D}\in\mathbb{R}^{\boldsymbol{m}\times \boldsymbol{K}}$（原子数 $\boldsymbol{K}$）  
  - $\mathbf{x}\in\mathbb{R}^{\boldsymbol{K}}$（疎：非ゼロが少数）

直感：$\mathbf{D}$ は「部品カタログ」 ，$\mathbf{x}$ は「どの部品を何個使うか」 。

---

# 基本モデル：疎表現
観測パッチ $\mathbf{y}$ は辞書 $\mathbf{D}$ の線形結合で近似される：
$$
\mathbf{y}\approx \mathbf{D}\mathbf{x}
\quad \text{s.t.}\quad \|\mathbf{x}\|_{\boldsymbol{0}}\le \boldsymbol{s}
$$

実用上はノイズを含むので，
$$
\min_{\mathbf{x}}\ \|\mathbf{y}-\mathbf{D}\mathbf{x}\|_2^2
\quad \text{s.t.}\quad \|\mathbf{x}\|_{\boldsymbol{0}}\le \boldsymbol{s}
$$
あるいは凸緩和（LASSO）：
$$
\min_{\mathbf{x}}\ \frac{1}{2}\|\mathbf{y}-\mathbf{D}\mathbf{x}\|_2^2+\boldsymbol{\lambda}\|\mathbf{x}\|_1
$$

---

# 画像全体への拡張（パッチ集合）
画像を重なりありパッチに分割し，列に積む：
$$
\mathbf{Y}=[\mathbf{y}_1,\dots,\mathbf{y}_{\boldsymbol{N}}]\in\mathbb{R}^{\boldsymbol{m}\times \boldsymbol{N}}
$$
各列が疎に表現されると仮定：
$$
\mathbf{Y}\approx \mathbf{D}\mathbf{X},
\quad \mathbf{X}=[\mathbf{x}_1,\dots,\mathbf{x}_{\boldsymbol{N}}]
$$

抽象：$\mathbf{D}$ は「正常画像の局所構造」を張る低次元的な基盤。  
具体：エッジ，角，テクスチャ片などが原子として現れることが多い。

---

# 応用1：欠損補間（Inpainting / Missing Completion）
## どのようなものか
- 画像の一部が欠けている，マスクで隠れている，センサ欠落がある
- 目標：欠損領域を「もっともらしく」復元する
- 発想：観測できた画素だけで $\mathbf{x}$ を推定し，$\mathbf{D}\mathbf{x}$ で全体を埋める

---

# 欠損補間：観測モデル
欠損マスク（観測された成分だけ 1）を
$$
\mathbf{m}\in\{0,1\}^{\boldsymbol{m}},\quad
\mathbf{M}=\mathrm{diag}(\mathbf{m})
$$
とする。観測は
$$
\mathbf{y}_{\text{obs}}=\mathbf{M}\mathbf{y}
$$
疎表現仮定 $\mathbf{y}\approx \mathbf{D}\mathbf{x}$ を代入し，
$$
\mathbf{y}_{\text{obs}}\approx \mathbf{M}\mathbf{D}\mathbf{x}
$$

---

# 欠損補間：定式化（パッチ単位）
$$
\min_{\mathbf{x}}\ \|\mathbf{M}(\mathbf{y}-\mathbf{D}\mathbf{x})\|_2^2
\quad \text{s.t.}\quad \|\mathbf{x}\|_{\boldsymbol{0}}\le \boldsymbol{s}
$$
または
$$
\min_{\mathbf{x}}\ \frac{1}{2}\|\mathbf{M}(\mathbf{y}-\mathbf{D}\mathbf{x})\|_2^2+\boldsymbol{\lambda}\|\mathbf{x}\|_1
$$

高校生向け直感：  
欠けていない画素だけを「採点対象」にして，辞書の部品で一番合う組み合わせを探す。合った組み合わせで，採点対象外（欠損）も一緒に予測される。

---

# 欠損補間：画像復元への戻し
パッチごとの推定 $\hat{\mathbf{y}}=\mathbf{D}\hat{\mathbf{x}}$ を得たら，
- 重なり領域は平均（または重み付き平均）で整合化
- 画像全体の復元 $\hat{\mathbf{I}}$ を再構成

論文的補足：  
局所モデル（パッチ）→ 大域画像（重ね合わせ）の往復で，局所的な一貫性を保ちつつ欠損を埋める。大域制約を追加する場合，TV正則化などと併用されることがある。

---

# 応用2：異常検知（Anomaly Detection）
## どのようなものか
- 正常画像（または正常パッチ）から辞書を学習
- テスト画像を辞書で再構成したとき，「再構成できない部分」を異常とみなす
- 例：表面検査，医用画像の病変候補，製造ラインの欠陥

---

# 異常検知：基本仮定
正常集合のパッチは
$$
\mathbf{y}\approx \mathbf{D}\mathbf{x},\quad \mathbf{x}\ \text{は疎}
$$
異常パッチは辞書で表現しづらく，再構成誤差が増える。

抽象：正常データが張る部分空間（より正確にはスパース合成モデル）からの逸脱を測る。  
具体：傷や汚れが「辞書にない形」を含み，残差として現れる。

---

# 異常検知：定式化と異常度スコア
（符号化）
$$
\hat{\mathbf{x}}
=\arg\min_{\mathbf{x}}\ \frac{1}{2}\|\mathbf{y}-\mathbf{D}\mathbf{x}\|_2^2+\boldsymbol{\lambda}\|\mathbf{x}\|_1
$$

（残差）
$$
\mathbf{r}=\mathbf{y}-\mathbf{D}\hat{\mathbf{x}}
$$

（異常度スコア例）
$$
\boldsymbol{s}(\mathbf{y})=\|\mathbf{r}\|_2^2
\quad \text{または}\quad
\boldsymbol{s}(\mathbf{y})=\|\mathbf{r}\|_1
$$

高校生向け直感：  
「正常だけで作った部品セット」で組み立てられない部分が多いほど，そのパッチは怪しい。

---

# 異常検知：スパース外れ値モデル（発展）
異常を「外れ値成分」として陽に分ける：
$$
\mathbf{y}=\mathbf{D}\mathbf{x}+\mathbf{e}
$$
ここで $\mathbf{e}$ は疎（局所的な欠陥）と仮定すると，
$$
\min_{\mathbf{x},\mathbf{e}}\ 
\frac{1}{2}\|\mathbf{y}-\mathbf{D}\mathbf{x}-\mathbf{e}\|_2^2
+\boldsymbol{\lambda}\|\mathbf{x}\|_1+\boldsymbol{\gamma}\|\mathbf{e}\|_1
$$

意味：  
再構成できない成分を $\mathbf{e}$ に押し出し，$\mathbf{e}$ の大きさや位置を異常の根拠として提示できる。

---

# 応用3：超解像（Super-Resolution）
## どのようなものか
- 低解像画像から高解像画像を推定
- 発想：高解像パッチは辞書で疎，低解像はその劣化版として観測される
- 画像の拡大を「補間」ではなく「逆問題」として扱う

---

# 超解像：観測（劣化）モデル
高解像パッチを $\mathbf{y}_{\text{HR}}\in\mathbb{R}^{\boldsymbol{m}_{\text{H}}}$，低解像を $\mathbf{y}_{\text{LR}}\in\mathbb{R}^{\boldsymbol{m}_{\text{L}}}$ とし，
ぼけ・ダウンサンプルをまとめた線形作用素を
$$
\mathbf{A}\in\mathbb{R}^{\boldsymbol{m}_{\text{L}}\times \boldsymbol{m}_{\text{H}}}
$$
とすると，
$$
\mathbf{y}_{\text{LR}}=\mathbf{A}\mathbf{y}_{\text{HR}}+\boldsymbol{\epsilon}
$$

さらに疎表現：
$$
\mathbf{y}_{\text{HR}}\approx \mathbf{D}_{\text{H}}\mathbf{x}
$$
ゆえに
$$
\mathbf{y}_{\text{LR}}\approx \mathbf{A}\mathbf{D}_{\text{H}}\mathbf{x}
$$

---

# 超解像：定式化（単一辞書形式）
$$
\hat{\mathbf{x}}
=\arg\min_{\mathbf{x}}\ 
\frac{1}{2}\|\mathbf{y}_{\text{LR}}-\mathbf{A}\mathbf{D}_{\text{H}}\mathbf{x}\|_2^2
+\boldsymbol{\lambda}\|\mathbf{x}\|_1
$$
復元は
$$
\hat{\mathbf{y}}_{\text{HR}}=\mathbf{D}_{\text{H}}\hat{\mathbf{x}}
$$

高校生向け直感：  
低解像で見える情報だけから，「高解像でありそうな部品の組合せ」を当てる。部品が適切なら，細部が自然に復元される。

---

# 超解像：結合辞書（LR/HR を同一係数でつなぐ発展）
低解像辞書 $\mathbf{D}_{\text{L}}$ と高解像辞書 $\mathbf{D}_{\text{H}}$ を用意し，
同じ係数 $\mathbf{x}$ で表す仮定：
$$
\mathbf{y}_{\text{LR}}\approx \mathbf{D}_{\text{L}}\mathbf{x},
\quad
\mathbf{y}_{\text{HR}}\approx \mathbf{D}_{\text{H}}\mathbf{x}
$$
符号化はLR側で行い，
$$
\hat{\mathbf{x}}=\arg\min_{\mathbf{x}}\ \frac{1}{2}\|\mathbf{y}_{\text{LR}}-\mathbf{D}_{\text{L}}\mathbf{x}\|_2^2+\boldsymbol{\lambda}\|\mathbf{x}\|_1
$$
HR側で合成：
$$
\hat{\mathbf{y}}_{\text{HR}}=\mathbf{D}_{\text{H}}\hat{\mathbf{x}}
$$

意味：  
「同じ部品の選び方」が解像度を跨いで不変，という構造仮定を入れることで逆問題を安定化する。

---

# 3課題の統一ビュー（Y = DX の上に乗るもの）
| 課題 | 追加される観測・目的 | 主要な誤差項 |
|---|---|---|
| 欠損補間 | マスク $\mathbf{M}$ で一部のみ観測 | $\|\mathbf{M}(\mathbf{y}-\mathbf{D}\mathbf{x})\|_2^2$ |
| 異常検知 | 正常辞書で再構成できるか | $\|\mathbf{y}-\mathbf{D}\hat{\mathbf{x}}\|$ あるいは外れ値 $\mathbf{e}$ |
| 超解像 | 劣化 $\mathbf{A}$ を介した観測 | $\|\mathbf{y}_{\text{LR}}-\mathbf{A}\mathbf{D}_{\text{H}}\mathbf{x}\|_2^2$ |

共通点：$\mathbf{x}$ を疎にすることで，情報不足（欠損・低解像）や外れ（異常）に対して頑健な推定に寄せる。

---

# 実装上の論点（短評）
- 辞書 $\mathbf{D}$ の学習：正常データから学習するか，汎用辞書を使うか
- スパース符号化：OMP系（$\ell_0$）か，LASSO系（$\ell_1$）か
- パッチ→画像の整合：重なり平均，境界処理，スコアの空間平滑化
- 失敗モード：辞書が不適切だと「正常なのに再構成できない」「異常を吸収してしまう」が起こる

---

# まとめ
- 欠損補間：$\mathbf{M}$ により観測成分だけで $\mathbf{x}$ を推定し，$\mathbf{D}\mathbf{x}$ で欠損を埋める  
- 異常検知：正常辞書での再構成残差，または外れ値 $\mathbf{e}$ の大きさを異常度として定義する  
- 超解像：劣化作用素 $\mathbf{A}$ を含む逆問題として $\mathbf{x}$ を推定し，HR辞書で合成する  
- いずれも核は $$\mathbf{Y}=\mathbf{D}\mathbf{X}$$ と疎性であり，観測モデルの差分が応用の差分になる

---

