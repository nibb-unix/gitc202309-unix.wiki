配布資料のページにあるpdfファイルの修正点です。（随時追記いたします）

### 0_intro.pdf

スライド p4： （受講生用のみです。聴講生の方はデスクトップの gitc/ ディレクトリの data/ ディレクトリにアクセスしてください） <br>
　誤） cd ~/data/0_intro <br>
　正） cd ~/gitc/data/0_intro

### 1_unix.pdf
p59 シェルスクリプト　　（受講生用のみ） <br>
　誤） もしくは絶対パス /Users/nibb/data/1_unix/bin/testpg<br>
　正） もしくは絶対パス /home/course00/gitc/data/1_unix/bin/testpg


### 3_statistics.pdf

スライド p71

誤） 誤差 <br>
正） 残差


### ch08_eijwat_230529

RESULTS

誤） qz_mu, qz_logvar = vae_exp.model.enc_z(x) # 学習後のエンコーダから平均と分散を得る <br>
正） qz_mu, qz_logvar = vae_exp.model.to('cpu').enc_z(x) # 学習後のエンコーダから平均と分散を得る