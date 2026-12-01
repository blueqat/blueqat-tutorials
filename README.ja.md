Blueqat チュートリアル
====================

このチュートリアルは、最新の[blueqatSDK](https://github.com/blueqat/blueqatSDK)(PyTorchネイティブ版)に対応しています。以下でインストールできます。
```
pip install git+https://github.com/blueqat/blueqatSDK
```

English version is available at [README.md](README.md).

破壊的変更や新着情報は [CHANGELOG.ja.md](CHANGELOG.ja.md) をご覧ください。

0. 量子コンピュータの基本操作
--------------------

|No.|タイトル|
|:---|:---|
|001.|<a href="tutorial/ja/001_qubit.ipynb">量子ビットの操作と量子アルゴリズム</a>|
|002.|<a href="tutorial/ja/002_logicgate.ipynb">量子論理ゲート</a>|
|003.|<a href="tutorial/ja/003_cloud.ipynb">クラウドへの接続</a>|
|004.|<a href="tutorial/ja/004_backend.ipynb">バックエンド</a>|

1. 機械学習アルゴリズム
--------------------

|No.|タイトル|
|:---|:---|
|100.|<a href="tutorial/ja/100_quantum_classical_hybrid.ipynb">量子・古典ハイブリッド機械学習</a>|
|101.|<a href="tutorial/ja/101_qcbm.ipynb">量子回路ボルンマシン</a>|
|102.|<a href="tutorial/ja/102_ttn_mps.ipynb">木構造テンソルネットワークと行列積状態</a>|
|103.|<a href="tutorial/ja/103_qcnn.ipynb">量子畳み込みニューラルネットワーク</a>|
|104.|<a href="tutorial/ja/104_data_reuploading.ipynb">データ再入力：量子分類器の非線形性はどこから来るのか</a>|
|105.|<a href="tutorial/ja/105_quantum_kernels.ipynb">量子カーネル：「強い」とは実際どういうことか</a>|
|106.|<a href="tutorial/ja/106_barren_plateaus.ipynb">Barren Plateau：学習が始まる前に勾配が消えるとき</a>|
|107.|<a href="tutorial/ja/107_training_from_shots.ipynb">ショットから学習する：シミュレータの助けが無くなると何が変わるか</a>|
|108.|<a href="tutorial/ja/108_exchange_only_qml.ipynb">交換相互作用だけの機械学習：MNISTを分類する6スピン鎖</a>|

2. 最適化アルゴリズム(QAOAなど)
--------------------

|No.|タイトル|
|:---|:---|
|200.|<a href="tutorial/ja/200_vqe.ipynb">変分量子固有値ソルバー VQE</a>|
|201.|<a href="tutorial/ja/201_qaoa.ipynb">量子近似最適化アルゴリズム QAOA</a>|
|202.|<a href="tutorial/ja/202_clustering.ipynb">QAOAによるクラスタリング</a>|
|203.|<a href="tutorial/ja/203_linear_regression.ipynb">QAOAによる線形回帰</a>|
|204.|<a href="tutorial/ja/204_matrix_factorization.ipynb">行列分解</a>|
|205.|<a href="tutorial/ja/205_trafficflow.ipynb">QAOAによる交通流最適化</a>|
|206.|<a href="tutorial/ja/206_maxcut.ipynb">QAOAによるMaxcut、Exact Cover、グラフ彩色</a>|
|207.|<a href="tutorial/ja/207_setpacking.ipynb">集合パッキング問題</a>|
|208.|<a href="tutorial/ja/208_vertexcover.ipynb">頂点被覆問題</a>|
|209.|<a href="tutorial/ja/209_grover_adaptive_qubo.ipynb">QUBOに対するグローバー適応探索</a>|
|210.|<a href="tutorial/ja/210_reproducibility_seed.ipynb">再現性：同じコードで数字が変わる理由</a>|
|211.|<a href="tutorial/ja/211_penalty_weights.ipynb">ペナルティ係数：制約付きQUBOが黙って実行不可能な答えを返すとき</a>|
|212.|<a href="tutorial/ja/212_qaoa_depth_landscape.ipynb">QAOAはどれくらい深くする必要があるのか</a>|

3. FTQCアルゴリズム
--------------------

|No.|タイトル|
|:---|:---|
|300.|<a href="tutorial/ja/300_qft.ipynb">量子フーリエ変換</a>|
|301.|<a href="tutorial/ja/301_pea.ipynb">量子位相推定</a>|
|302.|<a href="tutorial/ja/302_pea2.ipynb">2×2エルミート行列の量子位相推定</a>|
|303.|<a href="tutorial/ja/303_pea3.ipynb">4×4エルミート行列の量子位相推定</a>|
|304.|<a href="tutorial/ja/304_qaa_qae_grover_gas.ipynb">量子振幅増幅と量子振幅推定とその応用</a>|
|305.|<a href="tutorial/ja/305_phase_kick_back.ipynb">位相キックバック</a>|
|306.|<a href="tutorial/ja/306_deutsch.ipynb">ドイチのアルゴリズム</a>|
|307.|<a href="tutorial/ja/307_deutsch-jozsa.ipynb">ドイチ・ジョザのアルゴリズム</a>|
|308.|<a href="tutorial/ja/308_bernstein-vazirani.ipynb">バーンスタイン・ヴァジラニのアルゴリズム</a>|
|309.|<a href="tutorial/ja/309_simon.ipynb">サイモンのアルゴリズム</a>|
|310.|<a href="tutorial/ja/310_four.ipynb">四則演算と剰余</a>|
|311.|<a href="tutorial/ja/311_time_evolution_trotter.ipynb">時間発展：Trotter分解によるハミルトニアンのシミュレーション</a>|

4. ショアのアルゴリズム
--------------------

理論解説(400)と、ショアのアルゴリズムの実際に動く実装を算術演算の部品から少しずつ積み上げ最後まで実行する、ゼロから作るシリーズ(401〜405)です。406では同じ計算を最適化された回路で組み直し、15の因数分解を11量子ビット・CPUで実行します。407は同じ構成を離散対数に向け、408は最近の「6量子ビットで分解した」という結果を再現して、それがどこで通用しなくなるかを実測します。

|No.|タイトル|
|:---|:---|
|400.|<a href="tutorial/ja/400_shor.ipynb">ショアのアルゴリズム</a>|
|401.|<a href="tutorial/ja/401_shor_scratch_adder.ipynb">ゼロから作る 第1回: 量子加算器</a>|
|402.|<a href="tutorial/ja/402_shor_scratch_modulo_adder.ipynb">ゼロから作る 第2回: 剰余加算器</a>|
|403.|<a href="tutorial/ja/403_shor_scratch_controlled_multiplier.ipynb">ゼロから作る 第3回: 制御剰余乗算</a>|
|404.|<a href="tutorial/ja/404_shor_scratch_modular_exponentiation.ipynb">ゼロから作る 第4回: べき剰余</a>|
|405.|<a href="tutorial/ja/405_shor_full_algorithm.ipynb">ゼロから作る 第5回: 完全なアルゴリズム(位相推定・逆QFT・連分数展開)</a>|
|406.|<a href="tutorial/ja/406_shor_2n_plus_3.ipynb">2n+3量子ビットのShor：回路の最適化が実際に何を買うのか</a>|
|407.|<a href="tutorial/ja/407_shor_discrete_log.ipynb">離散対数に対するShorのアルゴリズム</a>|
|408.|<a href="tutorial/ja/408_vqf_schnorr_qaoa.ipynb">6量子ビットで1591を分解する — そして、その数字が重要ではない理由</a>|

5. 量子化学
--------------------

|No.|タイトル|
|:---|:---|
|500.|<a href="tutorial/ja/500_chemistry.ipynb">量子化学とVQE</a>|
|501.|<a href="tutorial/ja/501_homemadeansatz.ipynb">自作Ansatzを用いたVQE</a>|
|502.|<a href="tutorial/ja/502_excitedstate.ipynb">励起状態の計算</a>|

6. 雑音とデコヒーレンス
--------------------

|No.|タイトル|
|:---|:---|
|600.|<a href="tutorial/ja/600_quasi_static_and_echo.ipynb">準静的雑音とハーンエコー：チャネルでは表せないとき</a>|

Licence
----------
<a href="https://github.com/Blueqat/blueqat-tutorials/blob/main/LICENSE">Apache Licence 2.0</a>
