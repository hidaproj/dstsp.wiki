## dsthssp_calibの使い方
---

[IQUVの作り方](https://github.com/hidaproj/dstsp/wiki/IQUV%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)で求めたキャリブレーションデータのIQUVから望遠鏡のMuller Matrixを作る
 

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
   IDL> dsthssp_calib
   ```    

![](https://www.kwasan.kyoto-u.ac.jp/~okada/pictures/hsp_manual/dsthssp_calib.png)

4. calibration dataを指定 ('/sp_pub/save/' の下に入っている)


5. Data taken by first triggered camera を指定 (turretの情報はfirst trigger cameraにしか入っていないため)

6. calibrationをクリック

    - 横軸Intensityのヒストグラムが出てくるので、thresholdを決めてクリックする。（明るいところを使う）
    - iterationでfitting parameterを決める（46個、image rotatorのparameterは固定）

