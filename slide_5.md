---
theme: seriph
background: https://cover.sli.dev
class: text-center
highlighter: shiki
lineNumbers: false
info: |
drawings:
  presenterOnly: true
transition: slide-left
title: 
author: 山脇大輝
---


## スパースモデリングの画像処理への発展的な応⽤


<div class="hero-meta">
  <span>工学部知能情報コース3年次 235221E 山脇大輝</span>
</div>

---

# アジェンダ

<Toc maxDepth="1"></Toc>

---
layout: default
---

# 復習
- 前回：辞書学習を用いた画像の再構成
- 今回：発展的な応用として，画像の
  - 欠損補間
  - 異常検知
  - 超解像

を扱う構成。

> e.g., 前回の画像の再構成の例.
>- 自然画像をパッチに区切って辞書学習を行うと、各パッチは得られた辞書を用いてスパースに表現できることがわかった。
>- したがって，前回と同様に辞書学習（例：K-SVD）で辞書 $D$，スパース係数 $X$ を推定し，$\mathbf{Y} \approx \mathbf{DX}$の形で再構成に使う。
>- 辞書とスパース表現は、学習画像にある程度欠損があったとしても、うまく求めることができる。

---

# 画像の欠損補間（Inpainting）

- データが欠損していても、スパース性を利用することで元の情報を推定・補間できる。


## なぜ欠損していても復元できるのか

- 100個の変数がある連立方程式でも、解のほとんどが0である（スパースである）とわかっていれば、100個の方程式がなくても解を求めることができる。
	- これがスパースモデリングは少量データと相性がいいと言われる理由
- したがって，辞書学習で求める辞書とスパースコードが連立方程式の変数に相当すると考えると，画像の欠損していない部分から得られる方程式だけで辞書とスパースコードを推定できるため，欠損箇所を埋めることができる。

---

### 具体例
$$\mathbf{y} = \mathbf{D}\mathbf{x}$$
- 観測データ：ベクトル$\mathbf{y}$は($3 \times 1$)，辞書行列$\mathbf{D}$($3 \times 3$)は既知，スパース係数$\mathbf{x}$ ($3 \times 1$)とする。

$$\mathbf{y} = \begin{pmatrix} 0 \\ 2 \\ ? \end{pmatrix}$$
$$\mathbf{D} = \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$$
$$\mathbf{x} = \begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix}$$
※$\mathbf{y}$の3成分目が欠損しているものとする。3成分目を求めたい。

---

#### 欠損していない部分（1行目と2行目）だけの関係式を立てる。
$$\begin{pmatrix} 0 \\ 2 \end{pmatrix} = \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix}$$
連立方程式に戻して，
$$\begin{cases} 1 \cdot x_1 + 0 \cdot x_2 + 1 \cdot x_3 = 0  \\ 1 \cdot x_1 + 1 \cdot x_2 + 0 \cdot x_3 = 2 \end{cases}$$
$$\therefore \begin{cases} x_1 + x_3 = 0 \\ x_1 + x_2 = 2 \end{cases}$$

---

#### スパース性を利用してベクトル $\mathbf{x}$ を決定する

**【ケースA】 $x_1$ だけが値を持つ（$x_2=0, x_3=0$）**
- (式1) より： $x_1 + 0 = 0 \rightarrow x_1 = 0$
- (2) より： $0 + 0 = 2 \rightarrow 0 = 2$ （矛盾！） $\therefore$ 不適。

**【ケースB】 $x_3$ だけが値を持つ（$x_1=0, x_2=0$）**
- (式1) より： $0 + x_3 = 0 \rightarrow x_3 = 0$
- (式2) より： $0 + 0 = 2 \rightarrow 0 = 2$ （矛盾！）$\therefore$ 不適。

**【ケースC】 $x_2$ だけが値を持つ（$x_1=0, x_3=0$）**
- (式1) より： $0 + 0 = 0$ （成立）
- (式2) より： $0 + x_2 = 2 \rightarrow x_2 = 2$ $\therefore$ **矛盾なし！**

---

したがって，
$$\mathbf{x} = \begin{pmatrix} 0 \\ 2 \\ 0 \end{pmatrix}$$
で確定する。これを代入して
$$\mathbf{y}_{restored} = \mathbf{D}\mathbf{X} =\begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix} \begin{pmatrix} 0 \\ 2 \\ 0 \end{pmatrix} \quad \therefore \mathbf{y}_{restored} = \begin{pmatrix} 0 \\ 2 \\ \mathbf{2} \end{pmatrix}$$
---

##  画像の欠損補間の数式による定式化


### 結論：この式を解く.
$$
\min_{\mathbf{D},\mathbf{X}} \ \sum_{i=1}^{N}|\mathbf{M}_i(\mathbf{y}_i-\mathbf{D}\mathbf{x}_i)|_2^2
\quad \text{s.t.}\quad |\mathbf{x}_i|_0 \le s
$$

---

### 記号の定義

- $p$：1パッチの次元（例：$8\times 8$なら$p=64$）
- $s$：スパース性の上限（非ゼロ個数の上限）
- $d_k$：辞書の原子数
- $N$：パッチ数

- $\mathbf{y}\in\mathbb{R}^{p}$：欠損を含む1パッチ（画像をパッチ化して列ベクトルにしたもの）
- $\mathbf{D}\in\mathbb{R}^{p\times K}$：辞書（列が原子ベクトル）
- $\mathbf{x}\in\mathbb{R}^{K}$：1パッチのスパース係数

- $\Omega\subseteq\{1,\dots,p\}$：観測された成分の添字集合（欠損でない位置）
- $\mathbf{m}\in\{0,1\}^{p}$：観測マスクベクトル（観測=1 /欠損=0. $^p$は直積（デカルト積）を示す）
- $\mathbf{M}\in\mathbb{R}^{p\times p}$：観測マスク行列（$\mathbf{M}=\mathrm{diag}(\mathbf{m})$）

---

### 記号の定義

- $\mathbf{Y}=[\mathbf{y}_1,\dots,\mathbf{y}_N]\in\mathbb{R}^{p\times N}$：パッチ行列
- $\mathbf{X}=[\mathbf{x}_1,\dots,\mathbf{x}_N]\in\mathbb{R}^{K\times N}$：係数行列
- $\mathbf{M}_i\in\mathbb{R}^{p\times p}$：パッチ$i$のマスク行列

---

### step1. マスク付きスパース符号化（欠損を無視）

$\mathbf{D}$が各パッチごとに，誤差を測ってスパースに近似する。
各パッチ$i$で解く問題は
$$\min_{\mathbf{x}_i}\ \|\mathbf{M}_i(\mathbf{y}_i-\mathbf{D}\mathbf{x}_i)\|_2^2
\quad \text{s.t.}\quad \|\mathbf{x}_i\|_0\le s$$

> 実装ではこれを近似的に解くために OMPを「観測成分だけ」に制限して実行している。

ここで，
欠損があるので，
- 観測されている画素集合（欠損していない集合）を $\Omega$ 
- 観測演算子（マスク）を対角行列$\mathbf{M}$で
$$\mathbf{M}=\mathrm{diag}(\mathbf{m}),\quad m_i= \begin{cases} 1 & (i\in\Omega)\ \\ 0 & (i\notin\Omega) \end{cases}$$
と書く。
> $M$を掛けると，欠損成分は$0$になり，誤差計算から消える。

---

#### 別の表現：画素に着目する

各画素の座標を $(u,v)$で表すとすると，
-  $(u,v)\in\Omega$ならその画素は観測済み（値が信頼できる）
-  $(u,v)\notin\Omega$ なら欠損（値が未知）
である。

観測マスクを $m_{u,v}\in{0,1}$ で

$$
m_{u,v}=
\begin{cases}
1 & (u,v)\in\Omega\ \\
0 & (u,v)\notin\Omega \\
\end{cases}
$$
と定義することもできる。

---

#### 余談；いろいろな書き方がある

> 欠損を無視した誤差を別の記号で記述できる。すべて同値である。


#### 1. 集合で抜き出す（添字制限）

- 非欠損の集合を $\Omega$として， $\mathbf{y}_{\Omega}$を$\mathbf{y}$ から「見えている成分だけ」抜き出した短いベクトルとすると，

$$\min_{\mathbf{x}_i}\ \|(\mathbf{y}_i)_{\Omega_i}-(\mathbf{D}\mathbf{x}_i)_{\Omega_i}\|_2^2 \quad \text{s.t.}\quad \|\mathbf{x}_i\|_0\le s$$

---

#### 2. 対角行列で書く

-  $\mathbf{m}$を見えている所が1，欠損が0とし，それを対角に並べた行列を$\mathbf{M}$とすると，

$$\min_{\mathbf{x}}\ |\mathbf{M}(\mathbf{y}-\mathbf{D}\mathbf{x})|_2^2 \quad \text{s.t.}\quad |\mathbf{x}|_0\le s$$

---

#### 3. 要素積で書く

成分ごとに掛け算する記号（要素積） $\odot$を用いると，

$$\min_{\mathbf{x}}\ |\mathbf{m}\odot(\mathbf{y} - \mathbf{D}\mathbf{x})|_2^2 \quad \text{s.t.}\quad |\mathbf{x}|_0\le s$$
意味は体各行列と同じで，"見えていない場所は$\times 0$して消してやる"という操作を行列を作らずに記述しているだけ。

---

### step2. 辞書更新

$\mathbf{E}_k$を以下のように定義する。
$$\mathbf{E}_k = \mathbf{Y} - \sum_{j \neq k} \mathbf{d}_j \mathbf{x}_j^T$$

ただし，$\mathbf{x}_j^T$ は行列 $\mathbf{X}$ の $j$ 行目のベクトル

したがって，$\mathbf{E}_k \approx \mathbf{d}_k \mathbf{x}_k^T$という近似を最も良くする $\mathbf{d}_k$ と $\mathbf{x}_k^T$ を見つければよい。

ここで，制限付き残差 $\mathbf{E}_k^R$を作成し，SVDを実行する。
- **制限付き残差 $\mathbf{E}_k^R$の作成**：行列$\mathbf{E}_k$のうち， $\mathbf{d}_k$を使っているものを抜き出し， $\mathbf{E}_k^R$と定義する。
- SVDの実行：$\mathbf{E}_k^R = \mathbf{U} \mathbf{\Sigma} \mathbf{V}^T$


---

## 画像の欠損補完の実験

### 1. 画像をランダムに50％欠損させた画像の作成
```python
deficit_rate = 0.5
img = np.asarray(Image.open("img/recipe.jpg").convert('L'))
mask = (np.random.rand(img.shape[0], img.shape[1]) > deficit_rate)
deficit_img = mask * img
```

![欠損画像の作成](/images/5_Inpainting_fig1.png)
---

### 2. 辞書学習の適用

- 欠損箇所には0という値が入っているので、欠損箇所は無視して学習を行うようにアルゴリズムを書き換える。（`missing_value=0`と指定）

```python
from sklearn.feature_extraction.image import extract_patches_2d, reconstruct_from_patches_2d
from spmimage.decomposition import KSVD
from spmimage.decomposition import sparse_encode_with_mask
from sklearn.preprocessing import StandardScaler

# 辞書学習のパラメータを設定
patch_size = (8, 8)
n_nonzero_coefs = 5
n_components = 64

# 画像からパッチを切り出す
patches = extract_patches_2d(deficit_img, patch_size).reshape(-1, np.prod(patch_size)).astype(np.float64)

# 辞書学習を実行し、辞書DとスパースコードXを求める
model = KSVD(n_components=n_components, transform_n_nonzero_coefs=n_nonzero_coefs, max_iter=15, missing_value=0)
X = model.fit_transform(patches)
D = model.components_
```

---

### 3. 結果
欠損している画像から学習された辞書とスパース表現を用いて、再構成画像を計算した結果を以下に示す

![欠損画像の再構成結果](/images/5_Inpainting_fig2.png)


---

#  異常検知 (Anomaly Detection) 
## 異常検知とは
- 画像が正常なのか、異常なのかを判定するという問題
	- パターンマッチングを用いる古典的な方法からディープラーニングを使った最新の手法などさまざまなものがある

## 流れ
1. 学習データとして、何枚かの正常画像を用意しておく
2. 1から辞書とスパース表現を求める
- このとき，辞書の表現能力を小さくしておくと、学習画像と似た特徴を持つ画像であれば、得られた辞書を組み合わせるだけで再構成できるが、それ以外の画像は辞書を組み合わせるだけでは表現できないという状況が作り出せる。
- 新しい画像に対して得られた辞書のスパース表現を求め、元の画像をうまく再構成できれば正常、そうでないなら異常と判定することで、辞書学習を用いた異常検知を実現する。


## 辞書学習による異常検知のメリット
- 少数の正常データでも成立する
	- 正常画像が多くなくても過学習しにくい
	- CNNはパラメータ数が大きく，データが少ないと学習が不安定になりやすい（転移学習や自己教師ありで緩和は可能）

---

## 異常検知の出力

- 異常検知の出力は，普通「正常か異常か」の2値ではない
- **異常らしさの強さ**を数値で返す。．この数値を **異常度（anomaly score）**，または **異常度スコア**と呼ぶ。

異常検知は，
- 正常なデータのみを用いて学習した辞書を用意
- 新しいデータが入ってきたときにその辞書を使って異常度（= 入力がそのモデルにどれだけ合わないか）を数値化する

の2段構成で行われる。

---

### step1. スパース符号化
スパース符号化によって，
$$\hat{\mathbf{x}} = \underset{\mathbf{x}}{\text{argmin}}  ||\mathbf{Y}-\mathbf{D}\mathbf{X}\|_F^2$$
を求める。

---

### step2. 異常度の作成（1）：再構成誤差（Residual）
求めたスパース符号化の解 $\hat{\mathbf{x}}$ を用いて，
$$
\hat{\mathbf{y}}=\mathbf{D}\hat{\mathbf{x}}
$$
と再構成したときの残差
$$
\mathbf{r}=\mathbf{y}-\hat{\mathbf{y}}=\mathbf{y}-\mathbf{D}\hat{\mathbf{x}}
$$
を考える．

この残差の大きさを異常スコアとして，次式で定義する。
$$\text{score}(\mathbf{y})=|\mathbf{r}|_2^2 = |\mathbf{y}-\mathbf{D}\hat{\mathbf{x}}|_2^2$$

> 辞書の少数原子で説明できなかった量という意味。 
> 正常なら残差が小さい，異常なら残差が大きい，となる。

---

### step2. 異常度の作り方（2）：パッチ単位の MSE（Patch MSE）

MSE (Mean Squared Error)とは
- 平均二乗誤差 (MSE)とは、それぞれのデータに対して、実際の値と予測値の差の2乗を計算し、その総和をとり、データの総数で割った値
- 値が小さいほど誤差の少ないモデル

$$MSE = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
- $n$：データの数（パッチ内の画素数。今回は $16 \times 16 = 256$）
- $y_i$：元の画像の画素値
- $\hat{y}_i$：再構成された画像の画素値

---

### step2. 異常度の作り方（2）：パッチ単位の MSE（Patch MSE）

画像全体を小領域（パッチ）に分けて，パッチごとに同じことを行う。
パッチ $p$のベクトルを $\mathbf{y}^{(p)}$ とすると
$$
\text{score}^{p} =  \text{MSE}^{(p)}=\frac{1}{m}\left|\mathbf{y}^{(p)}-\mathbf{D}\hat{\mathbf{x}}^{(p)}\right|_2^2
$$
ここで $m$ はパッチの画素数（ベクトル次元）．

>  画像のどこが異常かを知りたいので，細かい単位で誤差を測る。異常が局所的なら，その周辺パッチの MSE だけが跳ね上がる。

---

### 異常度の作り方 2: パッチ単位の MSE（Patch MSE）


#### なぜMSEを使うのか

- OK画像（正常）の場合
	- 辞書学習はOK画像を元に勉強しているので，OK画像はきれいに再構成できる$\rightarrow$ ズレが小さい $\rightarrow$ MSEは「小さい値」になる（0に近い）。
- NG画像（異常）の場合：
	- 辞書は「傷」や「汚れ」の書き方を知らないため，傷の部分はうまく再構成できず，元の画像と全然違うものになる$\rightarrow$ ズレが大きい $\rightarrow$ MSEは「大きい値」になる。
つまり，**「MSEがある値（閾値）より大きければ，そこは異常（NG）だ！」**と判断するために計算している

画像全体で1個の誤差にすると，どこが異常箇所なのかわからないため，誤差を空間配置（ヒートマップ）に戻せる・異常領域をマスクとして抽出できるという利点からパッチ単位で出す。

---

### 欠損やマスクがある場合の定式化

欠損画素を「誤差計算から外す」には，マスク $\mathbf{M}$を使う．
- 要素積を$\odot$ （成分ごとの掛け算），
-  $\mathbf{m}\in\{0,1\}$ をマスク（観測あり=1，欠損=0を持つベクトル）
とすると

$$
\min_{\mathbf{x}}\ |\ \mathbf{m}\odot(\mathbf{y}-\mathbf{D}\mathbf{x})\ |_2^2
\quad \text{s.t.}\quad |\mathbf{x}|_0\le s
$$

> 欠損成分は比較せずに観測できた場所のみで測る
> 欠損が多いと，そもそも比較材料が減るので，異常度の信頼性は下がる。

---

## 異常検知の実験

- 状況
  - 単純な差分を用いた異常検知は難しい（正常画像と異常画像で木目のパターンが多少異なるため）
  - 木目のパターンをうまく学習することで、異常検知ができるか検証する。

---

### 正常画像のみを用いて辞書学習を行う

- 得られた辞書は木の木目のパターンのみだけ再構成できるが，それ以外は再構成できない状況を作りたい。
- したがって，辞書のサイズや辞書を組み合わせる数を小さめに設定する。

```python
# 正常画像を読み込み
ok_img = np.asarray(Image.open("img/wood-ok.jpg").convert('L'))

# 正常画像は再構成できるようにしたいが、それ以外は再構成できないように、表現力を小さく設定する
patch_size = (16, 16)
n_components = 10
transform_n_nonzero_coefs = 3

# 学習用データの用意
scl = StandardScaler()
patches = extract_simple_patches_2d(ok_img, patch_size)
patches = patches.reshape(-1, np.prod(patch_size)).astype(np.float64)
Y = scl.fit_transform(patches)

# 辞書学習
ksvd = KSVD(n_components=n_components, transform_n_nonzero_coefs=transform_n_nonzero_coefs, max_iter=max_iter)
X = ksvd.fit_transform(Y)
D = ksvd.components_
```

---

![正常画像に対する再構成結果](/images/5_anomaly_fig1.png)

---


### 異常画像に対して、得られた辞書を用いて再構成
![異常画像に対する再構成結果](/images/5_anomaly_fig2.png)

---

#### 考察
- 異常画像中の正常な部分に関しては、問題なく再構成ができている。
- 異常箇所は傷が消えていたり、再構成がうまくできていなかったりする。

ここで，絶対誤差のヒストグラムを描いてみる。10を閾値として二値化を行う。
<div class="flex justify-center my-4">
	<img src="/images/5_anomaly_fig3.png" class="w-3/4"/>
</div>

---

#### 独自の考察
- 0付近に非常に大きい山がある．
- 欠陥パッチが高誤差を，背景パッチが低誤差を示す。
- 一部パッチ（欠陥周辺）は説明できず，極端に大きい誤差が出ている
	- 他のはパッチは（背景）は辞書で十分説明できているようだ。

<div class="flex justify-center my-4">
	<img src="/images/5_anomaly_fig3.png" class="w-3/4"/>
</div>

---

### まとめ

- 正常画像の方は、得られた辞書でうまく表現できている
- 異常画像では異常箇所のみが、うまく再構成できていない

このように，辞書学習を用いると、正常データのみから何が正常かを定めることができ、正常な状態から逸脱しているものを異常と判定することができるようになるため、大量の異常データを学習のために用意する必要がなくなる。
<div class="flex justify-center my-4">
	<img src="/images/5_anomaly_fig4.png" class="w-3/4"/>
</div>

---

# 超解像

### 超解像度とは：

- 低解像度画像（Low-Resolution: LR）から高解像度画像（High-Resolution: HR）を推定・復元する技術
- 画像をダウンサンプリング（低解像度化）した時点で，高周波成分（細かなディテールやエッジ情報）が失われる。
- 低解像度画像のみからこれを復元することは，原理的に「不良設定問題」であり，失われた情報を何らかの形で推定する必要がある。

---

## アプローチ

### step1. 学習
- 低解像度画像用の辞書 $D_l$ と，高解像度画像用の辞書 $D_h$ の2つを用意し，学習する。
- 制約：
	- ある画像のパッチ（小領域）を表現する際，**低解像度辞書でも高解像度辞書でも「同じスパース表現（係数 $\mathbf{X}$）」になるように**学習を行う。
	- これにより，$D_l$ の $i$ 番目の基底（原子）と，$D_h$ の $i$ 番目の基底が対応関係を持つことになる。
---

### step1. 学習
<div class="flex justify-center my-4">
	<img src="/images/084c40570ef85070be7a5ea62163f7ab_MD5.png" class="w-3/4"/>
</div>
<div class="text-center">
	図. 辞書学習を用いた超解像の学習の様子
</div>

---

### step2. 推論
学習された低解像度辞書$D_{l}$と高解像度辞書$D_{h}$を用いて，未知の低解像度画像から高解像度画像を作成する。
1. 入力された低解像度画像と学習済み辞書 $D_l$ を用い，スパースコード（係数）$\mathbf{X}$ を算出する（スパース符号化）。
2. 学習時の制約により，この $\mathbf{X}$ は高解像度表現とも共通であるとみなせる。
3. 求められた $\mathbf{X}$ と高解像度辞書 $D_h$ を掛け合わせる（辞書を入れ替える）ことで，高解像度画像を再構成する。

    
<div class="flex justify-center my-4">
	<img src="/images/08536e3f01d23f1c478f07fb3caf073a_MD5.png" class="w-2/4"/>
</div>
<div class="text-center">
	図. 辞書学習を用いた超解像の推論の様子
</div>
---

### 実験結果

- 芝生の画像を学習、推論した。超解像の結果を以下の図に示す。

<div class="flex justify-center my-4">
	<img src="/images/cc292728803d89452817cc1360c5669e_MD5.png" class="w-4/4"/>
</div>
<div class="text-center">
  図. 辞書学習を用いた超解像の結果
</div>

---

### PSNRとSSIMの定義

#### PSNRの定義
画像の総画素数を $N$，正解画像の画素値を $I$，生成画像の画素値を $K$ とすると，

$$PSNR = 10 \cdot \log_{10} \left( \frac{MAX_I^2}{MSE} \right)$$
- $MAX_I$：画像の最大画素値
  - 一般的な画像（8bit）の場合，0〜255より$MAX=255$。
- $MSE= \frac{1}{N} \sum_{i=1}^{N} (I_i - K_i)^2$：平均二乗誤差

- 注意点
  - 計算は単純だが，：人間の見た目と一致しないことがある。
    - 画像が1ピクセルずれただけでMSEが大きくなり，PSNRが極端に下がるなど。

---

### PSNRとSSIMの定義

#### SSIMの定義

- 人間は「明るさ」「コントラスト」「構造（形）」に敏感であることを考慮して設計された指標。
- SSIMは以下の3つの要素を組み合わせて計算される。
  - 輝度・コントラスト・構造

画像 $x$ と $y$ の SSIM は以下の式で定義される。
$$SSIM(x, y) = \frac{(2\mu_x\mu_y + C_1)(2\sigma_{xy} + C_2)}{(\mu_x^2 + \mu_y^2 + C_1)(\sigma_x^2 + \sigma_y^2 + C_2)}$$

ここで，
- $\mu_x, \mu_y$：画像 $x, y$ の平均値（明るさの平均）。
- $\sigma_x^2, \sigma_y^2$：画像 $x, y$ の分散（コントラストの強さ）。
- $\sigma_{xy}$：$x$ と $y$ の共分散（構造がどれだけ似ているか）。
- $C_1, C_2$：計算を安定させるための極めて小さな定数（分母が0になるのを防ぐため）。


---

- **PSNR**（ピーク信号対雑音比）：23.141 
	- - **PSNR (Peak Signal-to-Noise Ratio)**: 画質を評価する指標の一つ。値が大きいほど，元の画像との誤差が少なく画質が良いことを示す。
- **SSIM**（構造的類似性）：0.802
	- **SSIM (Structural Similarity)**: 人間の視覚的な特性を考慮した画質評価指標。1に近いほど元の画像と構造が似ていることを示す。
