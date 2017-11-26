## diskcenter
 
目的：IからQ、U、Vへのクロストークを調べる

方法 ： 無偏光の光を望遠鏡に導入する

---

1.  望遠鏡をdisk centerに向ける

2.  intensityの調整（ND）

4. データを取る（5セット程度）

    1. PC2、PC3の`[GET(POL)start]`、PC4のT-C mode continuous `[Start]`をクリック

    2. PC1の`[GET(POL)]`をクリック

    3. 全てのPCでデータが取れたことを確認

    4. PC1の`[GET(POL)]`をクリックして次のセットの取得

5. 終了

    > IDLでwaitingの表示が出ている間に、
    - PC2、PC3の`[GET(POL)stop]`、PC4のT-C mode continuous `[Stop]`をクリック