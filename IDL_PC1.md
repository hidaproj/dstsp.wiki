**`()`: アイコン** 

**`[]`: ボタン** 

---

## PC1
---

1. IDLを立ち上げる

	- (IDL6.4)をクリック

2. 観測プログラムをを立ち上げる

	```
    IDL> .r hsp
	```

![](http://www.kwasan.kyoto-u.ac.jp/~anan/shed/hsp_1.png)

3. preview

	- `[Preview　start]` をクリック
	- 出てきた window で画面上のどこかをクリック
		> 注意：画像をこれから微調整するので、まだ preview を exit しなくていい
		- exitするには、[preview stop]をクリックすればいい

4. 露出。スペクトルを撮るカメラ同士の間に露出を揃える必要はある。

	- exp: 200,000 usec
	- キーボード`[enter]`を押す

5. gain

	- gain: 0  
	- キーボード`[enter]`を押す

6. binning。prominence光量足りないので、`4`にしたほうがいい。光球の場合は`1`

	- bin: 4 
	- キーボード`[enter]`を押す

7. 波長対応関係

	- Wavelength: 5876 A 
	- キーボード`[enter]`を押す

8. 波長板の名前

	- Wave plate: LUCEO127#2

9. filename を決める。これはデータの名前の頭になる。

	- Fname: pro 　（prominenceの場合）
	- キーボード`[enter]`を押す

12. 波長板の回転周期を決める

	- Period of rotating wave plate: 10 
	- キーボード`[enter]`を押す
		- 押すと、回転波長板が回り始める。

---
[previous step](https://github.com/hidaproj/dstsp/wiki/IDL_PC2)
[back to IDLセッティング](https://github.com/hidaproj/dstsp/wiki/IDLセッティング)
