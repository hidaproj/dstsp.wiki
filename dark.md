## dark dataの取得
 
目的：カメラの暗電流の測定

> 注意 : target観測とflatで露出時間を変えた場合は、それぞれの露出時間のdarkをとる。

**`[]`: ボタン** 

---

1.  image rotator の蓋（×２）をしめる

2.  観測室の電気を消す

3. データを取る（5セット程度）

    1. PC2、PC3の`[GET(POL)start]`、PC4のT-C mode continuous `[Start]`をクリック 

    2. PC1の`[GET(POL)]`をクリック

    3. 全てのPCでデータが取れたことを確認

    4. PC1の`[GET(POL)]`をクリックして次のセットの取得

5. 終了

    > IDLでwaitingの表示が出ている間に、
    - PC2、PC3の`[GET(POL)stop]`、PC4のT-C mode continuous `[Stop]`をクリック