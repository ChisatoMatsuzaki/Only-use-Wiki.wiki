The date this article was written : 2021/04/30

## 🔹 環境

* Android Studio 4.1.3
* Dart 2.12.3
* Flutter 2.0.5　　

## 🔹 flutter_launcher_icon

flutter_launcher_icons 0.9.0 を使って、アプリアイコンをオリジナルのものに変更してみました。<br>
Null Safetyなのは0.9.0からのようなので、Null Safety対応まだだよ〜という方は0.8.0を使うのがよいかもですね。

pub dev : [flutter_launcher_icons | Dart Package](https://pub.dev/packages/flutter_launcher_icons)]

### 1. アイコンデータの準備<br>
1024px x 1024pxの透明部分のないPNG画像を用意する<br>
プロジェクトツリーのルート直下にassetsフォルダを作成する<br>
assetsの中にiconというフォルダを作成し、その中に画像ファイルを追加する<br>

### 2. プラグインのインストール<br>
pubspec.yamlに以下を追記してpub getする<br>
    
    ```yaml
    dev_dependencies:
        flutter_launcher_icons: '^0.9.0'
    
    flutter_icons:
        android: 'launcher_icon'
        ios: true
        image_path: 'assets/icon/icon.png'
    ```
    
### 3. Android Studioのターミナルで下記のコマンドを実行する
    
    ```bash
    flutter packages pub run flutter_launcher_icons:main
    ```
    
### 4. AndroidやiOSの実機にアプリを転送（デバッグ実行）してアイコンが設定されているのを確認する

---

iOSの実機で確認できたのでおしまい。
アプリにアイコンが設定されているとモチベ上がるよね〜✨