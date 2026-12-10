# AutoRunCLI-release

[English version](README.md)

AutoRunCLIは、車両の制御や外部センサーおよびAutoRunUIアプリケーションとの通信を行うWindowsアプリケーションです。

## 起動前の準備

ダウンロード後、`.exe`ファイルを実行するとアプリケーションを起動できます。起動前に、必要なハードウェアがすべて接続され、正しく設定されていることを確認してください。

## 必要なハードウェア

以下の機器をWindows PCに接続してください。

- GNSS受信機
- VectorNav IMU
- Lawicel CAN-USBアダプター

## ネットワーク要件

Windows PCをモバイルWi-Fiルーターや無線LANなどのローカルネットワークに接続してください。

アプリケーションを起動する前に、Windows PCのIPv4アドレスを確認してください。このアドレスはAutoRunUIの設定に必要です。

コマンドプロンプトを開き、次のコマンドを実行するとIPv4アドレスを確認できます。

```cmd
ipconfig
```

## センサーとCANの設定

`AutoRunConfig.json`を開き、ハードウェア構成に合わせて`Port`セクションを編集してください。

### GNSSポート

**NMEA GGA**メッセージを出力するGNSS受信機のCOMポート番号を指定します。

例:

```json
"GNSS": "COM3"
```

### IMUポート

**VNYMR**メッセージを出力する**VectorNav IMU**のCOMポート番号を指定します。

例:

```json
"IMU": "COM4"
```

### CAN-USBアダプター

**Lawicel CAN-USB**デバイスのアダプター名を指定します。

例:

```json
"LawicelCANUSB": "LW7662TD"
```

### LAWICEL CANUSB DLL

ライセンス上の制約により、このリリースには`canusbdrv.dll`は含まれていません。AutoRunCLIの実行にこのDLLが必要な場合は、[LAWICEL公式CANUSBサポートページ](https://www.canusb.com/support/canusb-support/)からCANUSB DLLドライバーパッケージをダウンロードし、**32-bit版の`canusbdrv.dll`**を`AutoRunCLI.exe`と同じフォルダーに配置してください。

AutoRunCLIでは、Windowsが32-bitか64-bitかにかかわらず、32-bit版DLLを使用します。インストールの詳細は公式サポートページを確認してください。

## AutoRunUIの設定

`config.json`を開き、`UI`セクションを設定してください。

**AutoRunUI**をインストールしたAndroidタブレットのIPアドレスを指定します。

例:

```json
"UI": {
    "TabletIPAddress": "192.168.1.100"
}
```

### 重要事項

- Windows PCとAndroidタブレットを同じローカルネットワークに接続してください。
- AndroidタブレットにAutoRunUIをインストールしてください。
- `config.json`に設定するIPアドレスは、Androidタブレットの現在のIPアドレスと一致させてください。
- Androidタブレットからローカルネットワーク経由でWindows PCに接続できる必要があります。

## 起動前チェックリスト

AutoRunCLIを起動する前に、次の項目を確認してください。

- [ ] GNSS受信機が接続され、NMEA GGAメッセージを送信している。
- [ ] VectorNav IMUが接続され、VNYMRメッセージを送信している。
- [ ] Lawicel CAN-USBアダプターが接続され、Windowsに認識されている。
- [ ] `AutoRunConfig.json`に正しいCOMポート番号が設定されている。
- [ ] `AutoRunConfig.json`に正しいCAN-USBアダプター名が設定されている。
- [ ] 必要な場合、LAWICEL公式ページから取得した適切な`canusbdrv.dll`が`AutoRunCLI.exe`と同じフォルダーに配置されている。
- [ ] Windows PCがネットワークに接続されている。
- [ ] AutoRunUIの設定に使うWindows PCのIPv4アドレスを確認している。
- [ ] AndroidタブレットがWindows PCと同じローカルネットワークに接続されている。
- [ ] `config.json`にAndroidタブレットの正しいIPアドレスが設定されている。

## アプリケーションの起動

ハードウェアの接続と設定を確認したら、付属の`.exe`ファイルを実行してAutoRunCLIを起動してください。

設定が正しく、すべての機器が接続されていれば、AutoRunCLIはGNSS受信機、VectorNav IMU、CAN-USBアダプターおよびAutoRunUIとの通信を開始します。
