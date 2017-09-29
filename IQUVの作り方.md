## IQUVの作り方
---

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

    - ORCA-FLASH4.0 、XEVA-640、GE1650のいずれかをクリック

5. Directoryの入力

    - ex) /mnt/HDD3TBn17/DST/sp/20170827/camera01/

6. Darkの作成

    - dark* と入力し`Enter`をクリック
    - file数が出てくる
    - `[Prep]`を押すとdarkが自動的にsaveされる

7. flatの作成

    - flat* と入力し`Enter`をクリック
    - file数が出てくる
    - `[Prep]`を押すとwindowが出る
    - click center between left and right images (左右２偏光のimageの間をクリック)
    - click a spectral line  **(why?)**
    - click the same spectral line 
    - flatが自動的にsaveされる

8. +Qの作成 **(原理と目的を知りたい)**

    - ref* と入力し`Enter`をクリック
    - file数が出てくる
    - `[Prep]`を押すとwindowが出る
    - click center between left and right images (左右２偏光のimageの間をクリック)
    - click left hair line; click right hair line; click lower spectral line; click upper spectral line 
        - を２つの画像に対して行う
    - window 1に位置合わせの結果が表示される
    - save this result? y or n   
    - yを押すと kxky.sav が作成される　**(左右のimgの位置合わせ?)**
    - start calculation of retardation and offset angle  **(回転波長板の？詳しく)**　
    - click left-lower corner; click right-upper corner; **(スペクトル含めた広範囲？　詳しく, intensityの変化は縦軸と横軸ほしい)**
    - ref.savが作成される : retardation(deg), frame rate(Hz), offset angle(deg), pol.deg 

9. Hour Angle & Zenith Distance のデータ作成

    - Directoryを選択
    - 'PREP'を押すとhazd.savが作成される **(hour angle と zenith distanceでplot変えた方がよいかも)**

10. 🔭のMuller Matirxを選択

    - **(which?)**

11. 円偏光のVの符号を指定

    - とりあえず+Vを選択

12. 黒点のデータのdemodulation

    - FILEに sp* と入力し`Enter`をクリック
    - file数が出てくる
    - reductionをクリックするとIQUVが出る
    - Vの符号をHMIと比較して確認（N極の黒点は短波長側が+V　**?**）  

13. Prominenceのデータのdemodulation

    - FILEに prm1* と入力し`Enter`をクリック
    - file数が出てくる
    - sunを選択し、reductionをクリックするとIQUVが出る

14. 結果を花山天文台のhomepageにupload

    - Write Stokes spectra on HTML fileをクリック
    - target : prominence
    - observer : ...

15. Exit

    - yes : programを保存する


---


