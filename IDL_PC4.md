**`()`: アイコン** 

**`[]`: ボタン** 

---

## PC4
---

1. IDLを立ち上げる
    
	- `(IDL6.2)`をクリック

2. 観測プログラムをを立ち上げる
	
	```
    IDL> .r xeva640_obs
	```
![](http://www.kwasan.kyoto-u.ac.jp/~anan/shed/xeva_1.png)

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

	- **Waiting: 12 sec**
	- キーボード`[enter]`を押す

7. cadence modeまだできてないので、

	- `[free on]` をチェック。cadenceは効かなくなる

8. 波長対応関係

	- **Wavelength: 10830 A**
	- キーボード`[enter]`を押す

9. 波長板の回転周期（ここはfilenameに残すため）

	- Period: 10 sec/rev
	- キーボード`[enter]`を押す

10. 波長板の名前

	- ** Wave plate: LUCEO127#2 **

11. filename を決める。これはデータの名前の頭になる。

	- ** Fname: pro **（prominenceの場合）
	- キーボード`[enter]`を押す


---
[previous step](https://github.com/hidaproj/dstsp/wiki/IDL_slitjaw)[next step](https://github.com/hidaproj/dstsp/wiki/IDL_PC3)
