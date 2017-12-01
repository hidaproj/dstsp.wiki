## dsthssp_calの使い方
---

通常の観測では、望遠鏡に入ってくるIQUV (+Qはリムに平行な方向)

キャリブレーション観測は、スリットでのIQUVが求まる（+Qはスリットにたいして45度）

メモ　：　IQUVは`/sp_pub/save/`の下に保存される

**`[]`: ボタン** 

---


1. dst-spでdstsvrにlogin

    ```
    $ssh dst-sp@10.225.224.201
    ```

2. SSWidlを起動

    ```    
    $SSWidl
    ```

3. programの起動
   
   ```
   IDL> dsthssp_cal
   ```    
 
4. cameraの選択

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_camera.png)

    - ORCA-FLASH4.0 、XEVA-640、GE1650のいずれかをクリック

5. Directoryの選択

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_Dir.png)

6. Darkの作成

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_dark.png)

    - dark* と入力し`Enter`をクリック
    - file数が出てくる
    - `[Prep]`を押すとdarkが自動的にsaveされる

7. flatの作成

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_flat.png)

    - flat* と入力し`Enter`をクリック
    - file数が出てくる　(キャリブレーション観測のときはflatをとらないので０になる)
    - `[Prep]`を押すとwindowが出る（ファイル数が０のときは、成分がすべて１のflatができる）
    - click center between left and right images (左右２偏光のimageの間をクリック)
    - click a spectral line  (spectrumの傾きをなおして、スリット方向に平均するため)
    - click the same spectral line 
    - flatが自動的にsaveされる

8. +Q : 左右の画像の位置合わせ、回転波長板のパラメータの計算

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_Q.png)

    - ref* と入力し`Enter`をクリック
    - file数が出てくる
    - `[Prep]`を押すとwindowが出る
    - click center between left and right images (左右２偏光のimageの間をクリック)
    - click left hair line; click right hair line; click lower spectral line; click upper spectral line を２つの画像に対して行う
    - window 1に位置合わせの結果が表示されるのでsaveするかどうか決める
    - yを押すと kxky.sav が作成される　(位置合わせのsave file)
    - start calculation of retardation and offset angle 　
    - click left-lower corner; click right-upper corner (スペクトル含めた広範囲でよい)
    > **intensityの変化は縦軸と横軸ほしい,offsetの図, 原理**
    - ref.savが作成される ; retardation(deg), frame rate(Hz), offset angle(deg), pol.deg のsave file

9. Hour Angle & Zenith Distance のデータ作成

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_HAZD.png)

    - Directoryを選択
    - 'PREP'を押すとhazd.savが作成される **(hour angle と zenith distanceでplot変えた方がよいかも)**

10. 🔭のMuller Matirxを選択

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_DSTMM.png)

    - He10830の場合は　2016-12-02w10830.sav
    - キャリブレーション観測の時は、適当に１つを選択

11. 円偏光のVの符号を指定

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_signV.png)

    - とりあえず+Vを選択

12. 黒点のデータのdemodulation（**Vの符号きめるため**）

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_reduction.png)

    - FILEに sp* と入力し`Enter`をクリック
    - file数が出てくる
    - reductionをクリックするとIQUVが出る
    - Vの符号をHMIと比較して確認（Vの短波長側の色がHMIと同じかどうか、Qでゼーマン効果が出ているか）  
    > ref.index はcalibration用なので気にしなくてよい

13. Prominenceのデータのdemodulation

    ![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_reduction.png)

    - FILEに pr* と入力し`Enter`をクリック
    - file数が出てくる
    - sunを選択し、reductionをクリックするとIQUVが出る(キャリブレーション観測のときはスリットを選択)
    - IDLのstepperというプログラムで結果を確認する

14. 結果を花山天文台のhomepageにupload

    - Write Stokes spectra on HTML fileをクリック
    - observer : name
    - Target : prominence
    

15. Exit

    - yes : programを保存する
    - http://www.hida.kyoto-u.ac.jp/DST/SP/DSTSP_2017.html にスペクトルがuploadされる

---


