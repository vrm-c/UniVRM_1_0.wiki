* 0.X系であった機能が無くなっている場合はissueで報告していただければ対応いたします
* `UniVRM_1_0` ではVRM-1.0のEditor&Runtime用のCoreライブラリだけが入る予定です。その他のサンプルなどを [UniVRMUtlity](https://github.com/vrm-c/UniVRMUtility) に実装しています。

## 構成

### VrmLib(namespace VrmLib)

GLTFからバイト列を切り出して、index 参照を実体化して作業しやすくした中間の入れ物 `VrmLib.Model`。

### ProtobufSerializer

VRM-1.0 の読み書き。
ProtocolBufferで定義して、Jsonのシリアライザを生成したもの。

#### Google.Protobuf

Google.Protobuf

#### VrmProtobuf(namespace VrmProtobuf)

GLTFの Protobuf 定義から出力した C# コンテナとJSONシリアライザー。
`JSON(VRM-1.0) => C#(VrmProtobuf)` と `C#(VrmProtobuf) => JSON(VRM-1.0)` を実装する。

#### ProtobufSerializer(namespace VrmProtobuf)

C#にシリアライズされた入れ物から、中間形式の `VrmLib.Model` に移し替える。
`VrmProtobuf => VrmLib.Model` と `VrmLib.Model => VrmProtobuf` を実装する。

### Builder(namespace UniVRM10)
UnityBuilder               VRMBuilder
`VrmLib.Model => Unity` と `Unity => VrmLib.Model` を実装する。

* 右手系・左手系の変換
* スクリプトスレッドで実行する必要あり
* GLTF部分(Mesh, Texture, Material, GameObject, SkinnedMeshRendererなど)
* VRM部分(HumanoidAvatar, BlendShapeProxy, LookAt, FirstPersonなど)

### 実装状況
#### File IO
- [x] spec1.0形式のRuntime&Editorエクスポート
- [x] spec1.0形式のRuntime&Editorインポート
- [x] spec0.XのImport
- [x] Editorインポート時はScriptedImporterを使用する
- [x] Export時に強制で正規化をかける
- [ ] TPoseになっているかチェックする機能 
#### Material
- [x] MToonMaterialのインポート、エクスポート
- [x] UnlitMaterialのインポート、エクスポート
- [x] PbrMaterialのインポート、エクスポート
- [x] ColorPropertyをLinearに統一
- [x] MapTextureをLinearて取り扱うように修正
- [ ] jpegテクスチャ対応
- [ ] 入出力テストの追加
### BlendShape
- [x] Blink, LookAt, Mouthの排他設定を追加
- [x] LookAtの対象はHead決め打ちに変更
- [x] LookAtの座標系を右手系で出力するように修正
- [ ] MaterialBindの仕様を整理する
- [x] FirstParsonのMesh指定をNodeIndexに変更する
- [x] BlendShapeBindの指定をNodeIndexに変更する
### SpringBone
- [x] 座標系を右手系で出力するように修正
- [x] SpringBoneにカプセルコライダを追加する
- [x] 単独の拡張に移動させる(VRMC_springBone)

### Constraint
- [ ] Constraintの追加

### Schema 
- [ ] metaの内容変更に対応する

### Gltf拡張対応
- [X] KHR_materials_unlit
- [ ] KHR_texture_transform
- [ ] KHR_materials_pbrSpecularGlossiness
- [ ] MSFT_lod
- [ ] KHR_compressed_texture_transmission?

### Other
- [ ] IL2CPPのサポート、AOTの動作確認
