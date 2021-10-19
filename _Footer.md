# 10.19（火）
## 特徴量重要度の算出 (LightGBM)について勉強した．
[見たサイト](https://mathmatical22.xyz/2020/04/12/%E3%80%90%E5%88%9D%E5%BF%83%E8%80%85%E5%90%91%E3%81%91%E3%80%91%E7%89%B9%E5%BE%B4%E9%87%8F%E9%87%8D%E8%A6%81%E5%BA%A6%E3%81%AE%E7%AE%97%E5%87%BA-lightgbm-%E3%80%90python%E3%80%91%E3%80%90%E6%A9%9F/)
* まず：
今回はLightGBMを使って特徴量重要度の算出、つまり「どの特徴量がモデルの精度に寄与（きよ）しているか」を数値化する方法，
情報は、「新たにモデルの精度に関係する特徴量」を作りだしたり、逆に「モデルにとって予測の妨げになる特徴量」を除いたりするといったことを行う際のヒント．
* 流れ：
データフレームの取得　→ プロット（PLOT）　→　グラフ
* データ分析：
jupyter notebook>my job>feature_importances
* 結論．正規化によって結果が変わる
<pre><code>f_importance = f_importance / np.sum(f_importance) # 正規化</code></pre>
## 正規化
[見たサイト](https://note.nkmk.me/python-list-ndarray-dataframe-normalize-standardize/)
### 正規化種類
*  min0,max1に正規化　　　❌
* 平均0、分散1に正規化　　　❌
* f_importance = f_importance / np.sum(f_importance)` YES
* でも何故か小数が出てくる？？？
## glob
`
import glob
glob.glob('/User/.../*.csv')
for x in glob.glob('*.log'):
  print x
`
## listdir
`
import os
path = './dir'
list1 = os.listdir(path)
`

# 2021.10.20
## shap可視化について
* SHAP（SHapley Additive exPlanations）




