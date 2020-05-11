* 0.X系であった機能が無くなっている場合はissueで報告していただければ対応いたします。
* `UniVRM_1_0` ではVRM-1.0のEditor&Runtime用のCoreライブラリだけが入る予定です。
* `UniVRM_1_0` の使用例などは [UniVRMUtlity](https://github.com/vrm-c/UniVRMUtility) にあります。
* `UniVRM_1_0` のドキュメントは https://vrm.dev/dev/univrm-1.xx/ で作業中です。

# 実装状況
## File IO
- [x] spec1.0形式のRuntime&Editorエクスポート
- [x] spec1.0形式のRuntime&Editorインポート
- [x] spec0.XのImport
- [x] Editorインポート時はScriptedImporterを使用する
- [x] Export時に強制で正規化をかける
- [ ] TPoseになっているかチェックする機能 

## Material
- [x] MToonMaterialのインポート、エクスポート
- [x] UnlitMaterialのインポート、エクスポート
- [x] PbrMaterialのインポート、エクスポート
- [x] ColorPropertyをLinearに統一
- [x] MapTextureをLinearて取り扱うように修正
- [ ] jpegテクスチャ対応
- [ ] 入出力テストの追加

## BlendShape
- [x] Blink, LookAt, Mouthの排他設定を追加
- [x] LookAtの対象はHead決め打ちに変更
- [x] LookAtの座標系を右手系で出力するように修正
- [ ] MaterialBindの仕様を整理する
- [x] FirstParsonのMesh指定をNodeIndexに変更する
- [x] BlendShapeBindの指定をNodeIndexに変更する

## SpringBone
- [x] 座標系を右手系で出力するように修正
- [x] SpringBoneにカプセルコライダを追加する
- [x] 単独の拡張に移動させる(VRMC_springBone)

## Constraint
- [ ] Constraintの追加

## Schema 
- [ ] metaの内容変更に対応する

## Gltf拡張対応
- [X] KHR_materials_unlit
- [ ] KHR_texture_transform
- [ ] KHR_materials_pbrSpecularGlossiness
- [ ] MSFT_lod
- [ ] KHR_compressed_texture_transmission?

## Other
- [ ] IL2CPPのサポート、AOTの動作確認
