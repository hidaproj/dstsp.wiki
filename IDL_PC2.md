**`()`: アイコン** 

**`[]`: ボタン** 

---

## PC2
---

1. IDLを立ち上げる

	- `(IDL6.4)`をクリック

2. 観測プログラムをを立ち上げる

	```
    IDL> .r hsp_sub
	```

![](http://www.kwasan.kyoto-u.ac.jp/~anan/shed/hsp_sub_1.png)

3. preview

	- `[Preview start]` をクリック
	- 出てきた window で画面上のどこかをクリック
		> 注意：画像をこれから微調整するので、まだ preview を exit しなくていい。
		- exitするには、[preview stop]をクリックすればいい

4. 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。

	- exp: 200,000 usec 
	- キーボード`[enter]`を押す

5. gain

	- gain: 0
	- キーボード`[enter]`を押す

6. binning。prominence光量足りないので、binxとbinyを`4`にしたほうがいい。光球の場合は`1`

	- binx: 4 
	- キーボード`[enter]`を押す
	- biny: 4  
	- キーボード`[enter]`を押す

7. 同期を確保するための待つ時間（臨機応変）

	- Waiting: 12 sec
	- キーボード`[enter]`を押す

8. cadence modeまだできてないので、

	- `[free on]` をチェック。cadenceは効かなくなる

9. 波長対応関係

	- Wavelength: 8662 A
	- - キーボード`[enter]`を押す

10. 波長板の名前

	- Wave plate: LUCEO127#2

11. filename を決める。これはデータの名前の頭になる。

	- Fname: pro 　（prominenceの場合）
	- キーボード`[enter]`を押す

---
[previous step](https://github.com/hidaproj/dstsp/wiki/IDL_PC3)[next step](https://github.com/hidaproj/dstsp/wiki/IDL_PC1)


