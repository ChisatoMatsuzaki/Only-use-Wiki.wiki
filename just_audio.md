The date this article was written : 2021/05/08

## 🔹 環境

* Android Studio 4.1.3
* Dart 2.12.3
* Flutter 2.0.5

音声再生のプラグインは何種類かあったけど、

* Null safety
* WEB対応

この２つの点から、just_audio 0.7.4 を使ってみることにしました。

🔹 pub.dev : [just_audio | Flutter Package](https://pub.dev/packages/just_audio)]

🔹 just_audio library documents : [just_audio library - Dart API](https://pub.dev/documentation/just_audio/latest/just_audio/just_audio-library.html)]

### 1. プラグインのインストール
pubspec.yamlに以下を追記してpub getする
    
```
dependencies:
    just_audio: ^0.7.4
```
    
### 2. 音声ファイルをバンドルする
プロジェクトツリーのルート直下にassetsフォルダを作成する  
assetsの中にaudioというフォルダを作成し、その中に音声ファイルを追加する  
asset追加したらpubspec.yamlに記述を忘れずに！

### 3. インポート
以下のインポート文を追記する
    
```
import 'package:just_audio/just_audio.dart';
```
    
### 4. 初期化
statefulWidgetのclassにプレイヤーを定義する
    
```
final _player = AudioPlayer();
```

プレイヤーを初期化するためのメソッド_initAudio()を定義する
    
```
Future<void> _audioInit() async {
  await _player.setAsset('assets/audio/soundfile.mp3');
}
```
    
initState()で_audioInit()を呼ぶ
    
### 5. 再生
画面をタップしたら再生されるようにWidget buildの中に以下のコードを追記する
    
```
GestureDetector(
    onTap: () {
        _player.play();
    },
}
```
    
### 6. お片付け
dispose()をoverrideする
    
```
@override
void dispose() {
    _player.dispose();
    super.dispose();
}
```
    

今回は画面が表示されたらBGMが自動で再生されて〜という予定だったので、stop()は書いていません。  
画面表示で自動的にBGM再生は、モバイルアプリなら簡単です。  
_audioInit()の中でplay()をしちゃっても意図通りになります。  
Web版はChromeとSafari（他は調べてない）のポリシー変更により画面表示後自動再生ができないようなので、画面をタップしたら再生というとりあえずの実装にしました。

自動再生ポリシー変更については下記リンクを参照してね。

[Auto-Play Policy Changes for macOS](https://webkit.org/blog/7734/auto-play-policy-changes-for-macos/)]

[Autoplay policy in Chrome - Chrome Developers](https://developers.google.com/web/updates/2017/09/autoplay-policy-changes)]