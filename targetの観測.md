## targetの観測
---

**`()`: アイコン** 

**`[]`: ボタン** 

---

![](http://www.kwasan.kyoto-u.ac.jp/~anan/shed/xeva_1.png)

1. PC2, PC3, PC4をExternal trigger待ち状態にする
    
	- PC2, PC3, PC4の`GET(POL)start`をクリック

2. PC1のstartを押して観測を開始する
	
        -　PC1の' GET(POL)start'をクリック

3. PC1, PC2, PC3, PC4でデータが取れたことを確認する

4. ２セット目のデータを取得する

　　　　 -  PC1の'GET(POL)start'を再びクリック
 
5. 手順3、4を繰り返し、必要なデータを取得する

6. targetの観測を終了する
　　　　
　　　　 -  IDLにwaiting の表示が出ている間に PC2, PC3, PC4の'GET(POL)stop'をクリック
 

	

　　　　```
    IDL> .r xeva640_obs
	```


3. preview

	- `[Preview]` をクリック
	- 出てきた window の `[START]` をクリック 
	- 同じ window 画面上のどこかをクリック。しばらく待つと、カメラの温度は 260K まで下がる
		> 注意: 画像をこれから微調整するので、まだ preview を exit しなくていい。
	- できたら、同じ window の `[EXIT]` をクリック

4. 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。

	- exp: 200,000 usec 
	- キーボード`[enter]`を押す

5. 毎回撮る画像の枚数

	- Frames: 100 
	- キーボード`[enter]`を押す

6. 同期を確保するための待つ時間（臨機応変）

	- Waiting: 12 sec
	- キーボード`[enter]`を押す

7. cadence modeまだできてないので、

	- `[free on]` をチェック。cadenceは効かなくなる

8. 波長対応関係

	- Wavelength: 10830 A
	- キーボード`[enter]`を押す

9. 波長板の回転周期（ここはfilenameに残すため）

	- Period: 10 sec/rev
	- キーボード`[enter]`を押す

10. 波長板の名前

	- Wave plate: LUCEO127#2

11. filename を決める。これはデータの名前の頭になる。

	- Fname: pro （prominenceの場合）
	- キーボード`[enter]`を押す


---
[previous step](https://github.com/hidaproj/dstsp/wiki/IDL_slitjaw)[next step](https://github.com/hidaproj/dstsp/wiki/IDL_PC3)

