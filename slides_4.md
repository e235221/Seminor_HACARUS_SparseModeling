---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Welcome to Slidev
info: |
  ## Slidev Starter Template
  Presentation slides for developers.

  Learn more at [Sli.dev](https://sli.dev)
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# duration of the presentation
duration: 35min
---


## 輪講第四回：スパースモデリングの画像処理への応用

<div class="hero-meta">
  <span>工学部知能情報コース3年次 235221E 山脇大輝</span>
</div>

---

## K-SVDアルゴリズムとは
- 目的は「各サンプルが少数の原子（辞書の列）だけで表現される」ようにすること，つまり $X$ の各行（または各列）にゼロが多い（スパース）構造を保ちながら再構成誤差を小さくすること. 
- スパース符号化のための辞書学習の手法の 1 つであり，クラスタリングに広く使用されてい る K-means 法の一般化でもある. 
	- K-SVDは，1. スパース符号化・2. 辞書更新の手順を踏むが，そのうち辞書更新では係数$X$を固定して辞書の原子$d_{k}$を1本ずつ更新する. 
	- 「固定して解く」を繰り返す発想はk-meansに近い. 


---

### 基本的な考え方（辞書学習）
観測データ行列を$Y \approx X D$として近似する. 
$\mathbf{Y}\approx \mathbf{D}\mathbf{X}$で表現できる. 

ここで，
- $\mathbf{Y}\in\mathbb{R}^{m\times N}$：観測データ行列：入力データ
- $\mathbf{D}\in\mathbb{R}^{m\times K}$：辞書行列（学習される基底ベクトルの集合）：学習したい辞書
	- $D = [d_{1}, d_{2}, \dots, d_{K}]$
	- 辞書$D$の1本の列ベクトルのことを原子(atom)といい，原子$d_{k}$は辞書 $D$の $k$列目を指す. 
- $\mathbf{X}\in\mathbb{R}^{K\times N}$：スパース係数行列で，非ゼロ要素が少ない：==学習したい係数==
	- $\mathbf{x}_i$は$\mathbf{X}$の第 $i$ 列
である. 

note:表現したい信号を与えると，その信号を効率よく表現するための辞書を生成してくれる. これは，観測データ行列を，スパースな係数行列と辞書行列の積として近似することで実現する. 

---

列ごとに書くと，
$$\mathbf{y}_i \approx \mathbf{D}\mathbf{x}_i = \sum_{k=1}^{K}\mathbf{d}_k\,x_{k,i} \quad (i=1,\dots,N)$$

ここで $x_{k,i}$ はスカラー，$\mathbf{d}_k$ と $\mathbf{y}_i$ は$m$次元ベクトルである. 
つまり「1本の信号$\mathbf{y}_i$を，少数の原子$\mathbf{d}_k$の線形結合で表す」構造になる. 

---

### 数学的定式化（最適化問題）
K-SVDは次のような最適化問題を解こうとする. 
$$\min_{\mathbf{D},\mathbf{X}}  \|\mathbf{Y}-\mathbf{D}\mathbf{X}\|_F^2  \quad\text{s.t.}\quad \forall i, |\mathbf{x_i}|_0 \leq T_0$$

ここで，
* $Y\in\mathbb{R}^{m\times N}$ は**観測データ行列**（各列が1つのサンプル）. ：データが$N$個ある
* $D\in\mathbb{R}^{m\times K}$ は**辞書行列**（列ベクトルが原子）. 
* $X\in\mathbb{R}^{K\times N}$ は**スパース係数行列**. 
* $|\cdot|_F$ はフロベニウスノルム（二乗和）
* $|\cdot|_0$ は 0 ノルム（非ゼロ成分の個数）
* $T_0$ は1つの信号を表現するために使う原子数の上限. 
	* つまり，使って良い部品の最大数は$T_{0}$まで

> 日本語に直すなら，「$Y$と$DX$のズレ（誤差）をできるだけ小さくしたい.   
ただし，各データは少数の辞書原子だけで表現する」という意味. 


---

#### 補足.  フロベニウスノルムとは

- ベクトルと同様，行列に対しても大きさを評価するための量
- 全成分の二乗和のルートをフロベニウスノルムといい，行列$A$のフロベニウスノルムを$||A||_{F}$と書く. $a$はスカラーで，$\mathbf{A}$は行列. 

$\|\mathbf{A}\|_{\mathrm{F}}=\sqrt{\displaystyle\sum_{i,j}a_{ij}^2}$

---

また，2つの行列 A,B の差$E=A-B$を考えると，$\|E\|_F^2$ は
$$\|A-B\|_F^2=\sum_{i,j}(a_{ij}-b_{ij})^2$$
であり，これは全要素の誤差（二乗）の合計を意味する. 
したがって
- $\|A-B\|_F$：誤差全体の大きさ（平方根つき）
- $\|A-B\|_F^2$：誤差の二乗和（合計）
という関係になる. 
機械学習や信号処理で「復元した行列が元とどれだけ違うか」を測るとき，この $\|A-B\|_F^2$ がよく使われる. 

---

# アルゴリズム
### 交互最適化
上記最適化問題は**一気に解くのが難しい**. そこでK-SVDでは，次の2つを交互に行う. 
1.  スパース符号化：Xを求める（Dは固定）
	- 各サンプルにOMP等で $X$ を更新（$|x_i|_0 \le T$）
2.  辞書更新：Dを更新する
	-  $\mathbf{D}$ のうち原子 $k$ と，それに対応する係数 $\mathbf x_k$ の非ゼロ部分のみを更新し，それ以外（他原子と他係数，およびゼロパターン）は固定する
この考え方を**交互最適化**という. 

---

辞書更新の手順：k番目原子の更新は，
1.  残差行列を作る：$E_k = Y - \sum_{j \ne k} d_j x_j$
2.  サポート抽出：$\Omega_k = { i \mid x_{k,i} \ne 0 }$
3.  列を絞る：$E_k^\Omega = E_k(:,\Omega_k)$
4.  SVDしてrank-1更新：$E_k^{\Omega} = U\Sigma V^\top$，$d_k \leftarrow u_1,\quad x_k^{\Omega} \leftarrow \sigma_1 v_1^\top$
5.  $x_k$ の $\Omega_k$ 以外は0のまま保持



---

### 記号の定義
観測データ，辞書，係数を次で定義する. 
- 行列（太字大文字）
	- $\mathbf{Y}\in\mathbb{R}^{m\times N}$: 観測データ行列
		- $m$は1つのデータ（特徴ベクトルの次元数），$N$はサンプル数
	- $\mathbf{D}\in\mathbb{R}^{m\times K}$: 辞書行列（原子を並べたもの）
		- $K$は辞書に含める原子数( = 基底ベクトルの本数)
	- $\mathbf{X}\in\mathbb{R}^{K\times N}$ : スパース係数行列
=> こうすると，DXは$(m\times K)(K\times N)=(m\times N)$という関係になる. 

- ベクトル（太字小文字）
	- $\mathbf{y}_i\in\mathbb{R}^{m}$ : $i$番目サンプル（$\mathbf{Y}$の$i$列）
	- $\mathbf{d}_k\in\mathbb{R}^{m}$ : $k$番目原子（$\mathbf{D}$の$k$列）
	- $\mathbf{x}_i\in\mathbb{R}^{K}$ : $i$番目係数ベクトル（$\mathbf{X}$の$i$列）
---

- スカラー
	- $x_{k,i}\in\mathbb{R}$ : $\mathbf{X}$の$(k,i)$成分（k番目原子がi番目サンプルに寄与する重み）
	- $T_0\in\mathbb{N}$ : 1サンプルあたり非ゼロ係数の上限（スパース度）

---

また，列の対応を，そのまま式として固定する. 
#### 観測データ行列$\mathbf{Y}$
$$\mathbf{Y}=\bigl[\mathbf{y}_1\ \mathbf{y}_2\ \cdots\ \mathbf{y}_N\bigr]
\quad (m\times N)$$

#### 辞書$\mathbf{D}$
$$\mathbf{D}=\bigl[\mathbf{d}_1\ \mathbf{d}_2\ \cdots\ \mathbf{d}_K\bigr]
\quad (m\times K)$$
これは，
$$
\mathbf{D}=
\begin{bmatrix}
d_{1,1} & d_{1,2} & \cdots & d_{1,K}\\
d_{2,1} & d_{2,2} & \cdots & d_{2,K}\\
\vdots  & \vdots  & \ddots & \vdots\\
d_{m,1} & d_{m,2} & \cdots & d_{m,K}
\end{bmatrix}
=
\bigl[\mathbf{d}_1\ \mathbf{d}_2\ \cdots\ \mathbf{d}_K\bigr],\quad \text{ただし，}
\mathbf{d}_k=
\begin{bmatrix}
d_{1,k}\\
d_{2,k}\\
\vdots\\
d_{m,k}
\end{bmatrix}
\in\mathbb{R}^{m}
$$
---

#### スパース行列$\mathbf{X}$
$$\mathbf{X}=\bigl[\mathbf{x}_1\ \mathbf{x}_2\ \cdots\ \mathbf{x}_N\bigr]
\quad (K\times N)$$
これは，
$$
\mathbf{X}=
\begin{bmatrix}
x_{1,1} & x_{1,2} & \cdots & x_{1,N}\\
x_{2,1} & x_{2,2} & \cdots & x_{2,N}\\
\vdots  & \vdots  & \ddots & \vdots\\
x_{K,1} & x_{K,2} & \cdots & x_{K,N}
\end{bmatrix}
=
\begin{bmatrix}
\mathbf{x}_1^{\mathsf T}\\
\mathbf{x}_2^{\mathsf T}\\
\vdots\\
\mathbf{x}_K^{\mathsf T}
\end{bmatrix}
$$
ここで，$\mathbf{X}$の$k$行は
$$
\mathbf{x}_k^{\mathsf T}=
\begin{bmatrix}
x_{k,1} & x_{k,2} & \cdots & x_{k,N}
\end{bmatrix}
\in\mathbb{R}^{1\times N}
$$
を示す. 
つまり，$\mathbf{x}_i$ は $i$ 列（サンプルごとの係数ベクトル），$\mathbf{x}_k^{\mathsf T}$ : $k$ 行（原子$\mathbf{d}_k$が全サンプルに与える係数列）である. 

---

## 具体的なアルゴリズム
### Step 1：スパース符号化（D固定，Xを求める）

目的関数のフロベニウスノルムは列ごとに分解することができる。
$$\|\mathbf Y-\mathbf D\mathbf X\|_F^2 = \sum_{i=1}^{N}\ \|\mathbf y_i-\mathbf D\mathbf x_i\|_2^2$$

したがって，目的関数は各列 $i$ごとに以下の式を解くことで実現できる。
固定した辞書 ($D$) のもとで各データ$y_i$（$y_i$は$\mathbf{Y}$の各列とする.）の係数$x_{i}$を少数非ゼロで求める. 
$$\min_{\mathbf x_i}\ \|\mathbf y_i-\mathbf D\mathbf x_i\|_2^2 \quad \text{s.t.}\quad \|\mathbf x_i\|_0\le T_0$$
注. 
$| y_i - D x_i |_2^2$：誤差の大きさ（平方和）

これはNP困難なので，OMP（Orthogonal Matching Pursuit）などの貪欲法で近似解を求める. 

---
### Step 2：辞書更新（他を固定しつつ，原子 $k$ とその係数の非ゼロ部分を同時更新）

### 2-1.  “k番目以外”の寄与を引き算して残差を作る
- 目的：各原子$d_k$を1つずつ更新する. 
	- そのために，ある$k$を選んで他の原子$d_{j}(j \neq k)$は固定し，$d_{k}$とそれに対応する係数($X$の$k$行)だけ更新する. 
	- このとき SVD を使うので K-SVD と呼ばれる

---

$\mathbf{Y} \approx \mathbf{D}\mathbf{X}$を原子ごとの寄与で書き直すと，
$$\mathbf D\mathbf X = \bigl[\mathbf d_1\ \cdots\ \mathbf d_K\bigr] \begin{bmatrix} \mathbf x_1^{\mathsf T}\\ \vdots\\ \mathbf x_K^{\mathsf T} \end{bmatrix} = \sum_{j=1}^{K}\mathbf d_j\mathbf x_j^{\mathsf T}$$
のように表される. 

ここで，
* $d_j$ は列ベクトル（$m\times 1$）
* $x_j^T$ は$\mathbf{X}$の$j$ 行目を示す 行ベクトル（$1\times N$）
* $d_j x_j^T$ は $m\times N$ の行列（外積）
であるから，つまり $d_j x_j^T$ は「原子 $d_j$ が全データに与える寄与」をまとめたものである. 

---

この和を「k番目」と「それ以外」に分ける：
$$\sum_{j=1}^{K}\mathbf{d}_j\mathbf{x}_j^{\mathsf T} = \left(\sum_{\substack{j=1\\ j\neq k}}^{K}\mathbf{d}_j\mathbf{x}_j^{\mathsf T}\right) +\mathbf{d}_k\mathbf{x}_k^{\mathsf T}$$

したがって，
$$\mathbf{Y}\approx \sum_{j=1}^{K}\mathbf{d}_j\mathbf{x}_j^{\mathsf T} = \left(\sum_{\substack{j=1\\ j\neq k}}^{K}\mathbf{d}_j\mathbf{x}_j^{\mathsf T}\right) +\mathbf{d}_k\mathbf{x}_k^{\mathsf T}$$

ここで「k番目以外の分」を両辺から引き算する：(a)

$$\mathbf{Y} - \sum_{j\neq k}\mathbf{d}_j\mathbf{x}_j^{\mathsf T} \approx \mathbf{d}_k\mathbf{x}_k^{\mathsf T}$$
> 引き算したい気持ち：
> $Y$を説明するのに原子は$K$本あり，今回は$k$番目の原子だけを改善したいので，他の原子がすでに説明できている分を削除し，残った説明できていない部分だけ（$E_{k}$）を$k$番目の原子に説明させる. 

---

そこで左辺をまとめて新しい記号で定義する：(b)
$$\mathbf{E}_k\coloneqq\mathbf{Y}-\sum_{j\neq k}\mathbf{d}_j\mathbf{x}_j^{\mathsf T}$$
> 気持ち：k番目以外の原子で説明できた分を全部引いて，残差だけにする
> 注. コロンに等号をつけた\UTF{00A0}`:=`\UTF{00A0}という記号は，左辺を右辺で定義するという意味。TeXでは`\coloneqq`で$\coloneqq$を記述する。


これを用いて，残差行列は次のように分解できる. 
$$\|\mathbf{Y}-\mathbf{D}\mathbf{X}\|_F^2= \left\| \left( \mathbf{Y}-\sum_{j\neq k}\mathbf{d}_j\mathbf{x}_j^{\mathsf T} \right) - \mathbf{d}_k\mathbf{x}_k^{\mathsf T} \right\|_F^2 = \|\mathbf{E}_k-\mathbf{d}_k\mathbf{x}_k^{\mathsf T}\|_F^2$$

補足. 
* $x_k^T$ は $X$の $k$ 行目（原子$d_k$ の係数）. 
* $E_k = Y - \sum_{j\neq k} d_j x_j^T$ は残差. 
- $E_k \approx d_kx_k^T$ の式は，「$k$番目以外の寄与を引き算して，$k$番目だけの問題にする」という意味である. 

---

(a),(b)式を使って，
$$\mathbf{E}_k\approx \mathbf{d}_k\mathbf{x}_k^{\mathsf T}$$
を表現できた. 

誤差を最小化する形で書くと，
原子$k$に関する更新は
$$\min_{\mathbf d_k,\mathbf x_k}\ \|\mathbf E_k-\mathbf d_k\mathbf x_k^{\mathsf T}\|_F^2 \quad \text{s.t.}\quad \|\mathbf d_k\|_2=1$$
と帰着できる。

> ここから，「残差行列を，原子1本で最もうまく説明できる形に直す」という最小化が行える. 

---

### 2-2. “使われているデータだけ”に絞る（スパース性を壊さない工夫）

- もし $d_k$ を更新するときに，**全データに対して $x_{k:}$ を自由に更新すると**，今まで0だった場所が非ゼロになり，スパース性が崩れる. 
	- これは（同時に最適化すること）は，$\mathbf{x}_{k}^{\mathsf T} = ({x_{k,1},\dots,x_{k,N}})$を全て変数として扱い，一気に更新式で計算し誤差最小化するという意味. => step1で作った非ゼロの位置を壊してしまう.
	- すなわち，どの列の係数も「0に固定する」という縛りを置かず，誤差が下がるなら非ゼロにしてよいということ. 
- そこで，「原子 $k$ が使われているサンプル集合（非ゼロ要素）」だけを対象にする. 

> 交互最適化が原因ではなく，辞書更新ステップで，$\mathbf{x}_k^{\mathsf T}$の全成分を変数に含めてしまう設計」にある. 

---

原子$k$だけが使われている集合；
$$
\Omega_k = \{ i \mid x_{k,i}\neq 0 \}
$$
注. $x_{k,i}$は$\mathbf{X}$の$(k,i)$成分でスカラー。

この列だけ抜き出した部分行列を

$$
\mathbf{E}_k^\Omega = \mathbf{E}_k(:,\Omega_k)
$$

とする（$\Omega_k$ 列だけ集めたもの）. 

> 気持ち：
> $x_{k,i}\neq 0$ のデータだけ集めて，「原子$k$ が責任を持っている箇所の残差」だけを見る. $x_{k,i}=0$ のデータは，原子$k$に責任を持たせないので，辞書更新の対象から外す. 
> こうすると，更新後も「原子$k$を使うデータ集合$\Omega_k$」が変わらない（0が0のまま保たれる）


すると更新対象は
$$\mathbf{E}_k^{\Omega}\approx \mathbf{d}_k\mathbf{x}_{k,\Omega}^{\mathsf T}$$
ここで $x_{k,\Omega}$ は $\Omega_k$ の列だけ集めた係数（ベクトル）である. 

---

#### 補足.  スパース性が壊れるとはどういうことか？

>[!note]
>**"スパース性の崩壊"の詳細**
> 辞書更新の途中で，$E_k \approx d_k x_{k:}$まで作ったとする. 
> ここで$x_{k:}$ は「原子$k$が各データにどれだけ使われたか」を並べた行ベクトルである. 
> 列$i$について
> - もし$x_{k,i}=0$なら，「データ$y_1$は原子$k$を使わない」と既に決まっている
> - 辞書更新でいじってよいのは$d_k$と「非ゼロになっている $x_{k,i}$だけ」であり，0の場所は0のままにしておきたい
> ところが，$E_k$を全列まとめてSVDで「最良のランク1近似」を取ると，SVDは誤差を下げるために，0だった場所にも普通に係数を配りたくなる. 
> つまり，もともと $x_{k,i}=0$だった列にも，更新後は$x_{k,i}\neq 0$を入れた方が誤差が下がる状況が起きる
> これが「スパース性を壊す」現象である. 



---

### 2-3. SVDで最良のランク1近似を取る

#### 補足.  行列の特異値分解 (SVD: Singular Value Decomposition)について

任意の行列$A$は特異値分解で
$$\mathbf{A}=\mathbf{U}\mathbf{\Sigma}\mathbf{V}$$
と分解できる. 
ここで
- $\mathbf{U}\in\mathbb{R}^{m\times m}$：$U$ の列 $u_1,u_2,\dots$ は「縦方向の代表的な向き」
- $\mathbf{V}\in\mathbb{R}^{|\Omega_k|\times |\Omega_k|}$：$V$ の列 $v_1,v_2,\dots$ は「横方向の代表的な向き」
- $\mathbf{\Sigma}\in\mathbb{R}^{m\times |\Omega_k|}$：$\Sigma$ は対角行列で， $\sigma_1\ge\sigma_2\ge\dots\ge0$ は「その向きの強さ（重要度）」を示す. 
である. 
また，$\mathbf{A}$は，$\mathbf{U}$の第1列を$\mathbf{u}_1$，$\mathbf{V}$の第1列を$\mathbf{v}_1$とすると次の形に展開できる. 右辺はランク1の足し算になっている. 
$$A = \sigma_1 u_1 v_1^\top + \sigma_2 u_2 v_2^\top + \cdots$$
したがって，SVDは==行列をランク1に分解する方法==である. 

---


#### 補足.ランク1とは
$$
A = \begin{bmatrix}
1 & 1 \\
2 & 4
\end{bmatrix}
$$
の行列の2行目は1列目を二倍しただけで，実質的には1つの行と同じ情報しか持っていない. 
このように，方向が一緒で、長さだけが違う（実質的に1つの矢印で全体を表せる）行列を「ランク1の行列」という. 
ランク1とは，「たった1つの方向の情報しか持っていない行列」のことを指す. 
ランクは，縦ベクトル$a$と横ベクトル$b$の外積で記述でき，$\text{ランク1行列} = a b^\top$と書ける. 
> より分かりやすくいうならば，$a b^\top$ を列ごとに見ると分かりやすい. 
$b^\top=$,$b_1,b_2,\dots,b_s$ とすると，$ab^\top = b_1 a,\ b_2 a,\ \dots,\ b_s a$
つまり，すべての列が同じ方向 $a$ を向き，列ごとの違いは「倍率 $b_j$ だけ」という極端にシンプルな構造になる. 

---

ここでの目標：最良のランク1近似を見つけたい. 

SVDを用いて，
$$\mathbf{E}_k^{\Omega}=\mathbf{U}\mathbf{\Sigma}\mathbf{V}^{\mathsf T}$$
と分解すると，最良のランク1近似は

$$\mathbf{E}_k^{\Omega}\approx \sigma_1 \mathbf{u}_1 \mathbf{v}_1^{\mathsf T}$$
になる. 
（なぜなら，SVDは大きい順に並んでいるから，1個しか使えばい場合大きいものを選ぶのが最もズレが小さくなる. ）

---

SVDを用いて，$\mathbf{E}_k^{\Omega}\approx \sigma_1 \mathbf{u}_1 \mathbf{v}_1^{\mathsf T}$を求めた. 
一方，K-SVDが求めたい形は

$$\mathbf{E}_k^{\Omega}\approx \mathbf{d}_k\mathbf{x}_{k,\Omega}^{\mathsf T}$$
であり，これもランク1（外積）である. 
両者を対応させて
$$\mathbf d_k \leftarrow \mathbf u_1, \qquad \mathbf x_k^{\Omega}\leftarrow \sigma_1\mathbf v_1^{\mathsf T}$$
と更新する. 

注.
* 共通方向（縦ベクトル）を原子にする：$\mathbf{d}_k \leftarrow \mathbf{u}_1$
* 列ごとの倍率（横ベクトル）を係数にする：$\mathbf{x}_{k,\Omega} \leftarrow \sigma_1\mathbf{v}_1^\top$



=> これが「K-SVDの辞書更新でSVDを使う」理由！

---

### 補足：寄与について
$X$ を「行」で分解する
$X$ の $j$ 行目（横一列）を$x_j^T \in \mathbb{R}^{1\times N}$ と書く. すると，
$$
X=
\begin{bmatrix}
x_1^T\ \\
x_2^T\ \\
\vdots\ \\
x_K^T
\end{bmatrix}
$$

である. 

次に $DX$ を「列の足し算」に分解する
行列積 $DX$ は，次のように展開できる：

$$
DX=[d_1\ d_2\ \cdots\ d_K]
\begin{bmatrix}
x_1^T\ \\
x_2^T\ \\
\vdots\ \\
x_K^T \\
\end{bmatrix}
=
d_1x_1^T+d_2x_2^T+\cdots+d_Kx_K^T
$$

ここで各項$d_jx_j^T$ が「原子 $d_j$ が作っている成分」になる. 
これが「寄与」と呼んでいるものの正体である. 

---

もっと具体的にいうならば，

$x_j^T$ は $1\times N$ の行ベクトルなので，

$$
x_j^T = [x_{j,1},x_{j,2},\dots,x_{j,N}]
$$

であるから，外積 $d_jx_j^T$ は

$$d_jx_j^T=[d_jx_{j,1},\ d_jx_{j,2},\ \dots,\ d_jx_{j,N}]$$

となり，これは何を意味するかというと，
-  1列目：$d_jx_{j,1}$ → データ1の再構成に対する原子 $j$ の分
- 2列目：$d_jx_{j,2}$ → データ2の再構成に対する原子 $j$ の分
-  N列目：$d_jx_{j,N}$ → データNの再構成に対する原子 $j$ の分

つまり，
> 原子 $d_j$ は，全データ（1〜N番）それぞれに対して「係数 $x_{j,i}$ 倍された形」で足し込まれている
> その全部をまとめて行列にしたものが $d_jx_j^T$
という意味で「全データに与える寄与」と言っている.

---

### 2-4. 係数行列 ($X$) に反映する（ゼロ位置は固定）

2-2で $\Omega_k=\{i\mid x_{k,i}\neq 0\}$に絞って更新したので，更新したのは $x_{k,i}$のうち$\Omega_k$ に属する成分だけである. 
したがって，「$x_{k,\Omega} \leftarrow \sigma_1 v_1^\top$ を元の $X$ の $k$ 行目の該当列に書き戻す」という作業をする. 
式で書くと，
- $X_{k,\Omega_k} \leftarrow x_{k,\Omega} \quad$
- $X_{k,i}=0 \left( i\notin\Omega_k\right)$はそのまま
これで「原子 $k$ の係数だけが更新された $X$」になる.


---

# メリットデメリット
### メリット

* 辞書更新でSVDの最良rank-1近似を使うため，原子と係数をセットで改善でき，収束が比較的安定になりやすい
* MODより表現力が高いことが多い（係数固定で辞書だけ動かすのではなく，同時に調整するため）
* 画像処理（ノイズ除去，超解像，インペインティング）などで実績が多い

### デメリット

* 計算が重い
  OMP（スパース符号化）＋各原子ごとのSVDが支配的
* 局所解に落ちる
  初期辞書に依存しやすいので，複数初期化やデータ由来初期化が効く
* パラメータ（(K)，(T)，反復回数，停止条件）調整が必要

---
### （まとめ）K-SVDアルゴリズムの核となるアイデア

- 残差平方和最小によって，行列を分解する
$$\min_{\mathbf{D},\mathbf{X}}; |\mathbf{Y} - \mathbf{D}\mathbf{X}|^2_F$$

- 辞書$D$を一斉にではなく，カラムごとに更新していく. 
$$\|\mathbf{Y}-\mathbf{D}\mathbf{X}\|_F^2= \left\| \left( \mathbf{Y}-\sum_{j\neq k}\mathbf{d}_j\mathbf{x}_j^{\mathsf T} \right) - \mathbf{d}_k\mathbf{x}_k^{\mathsf T} \right\|_F^2 = \|\mathbf{E}_k-\mathbf{d}_k\mathbf{x}_k^{\mathsf T}\|_F^2$$

