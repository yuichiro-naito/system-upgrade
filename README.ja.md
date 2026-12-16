# system-upgrade

Package-base でインストールされた FreeBSD をアップグレードします。

## system-upgrade スクリプト

このスクリプトは、パッケージベースがインストールされているFreeBSDシステム（15.0-RELEASE以降）をアップグレードします。root権限で実行し、リリース引数（例：「15.0-RELEASE」または「15.1」）を指定してください。FreeBSDバージョン15より前のバージョンはサポートされていません。

ブート環境（bectl）が利用可能な場合、freebsd-updateと同様に、<version>_<timestamp>という名前のスナップショットを作成します。

非対話型確認（-y）で、FreeBSD-portsリポジトリからパッケージ自体をアップグレードします。

次に、ABIとOSVERSIONをターゲットリリースに合わせて上書きしながら、FreeBSD-baseをアップグレードします。

その後、FreeBSD-ports-kmodsリポジトリからカーネルモジュールパッケージをアップグレードします。

最後に、/etcと/usr/local/etcを検索し、確認が必要な.pkgnew競合ファイルを一覧表示します。


## loader-upgrade スクリプト

このスクリプトは、EFIシステムパーティション（ESP）上のFreeBSD EFIローダーファイルを更新します。root権限で引数なしで実行してください。

まず、/boot/loader.efiが存在し、実行可能であることを確認します。

次に、マシンアーキテクチャ（amd64→x64、arm64→aa64）を検出し、サポートされていないアーキテクチャは除外します。

マウントされているESPをefibootmgr -E -pコマンドで検索し、見つからない場合は終了します。ESP上に/boot/loader.efiと/efi/freebsd/loader.efiが既に存在する場合は、処理を終了します。

それ以外の場合は、新しいローダーをコピーする前に、既存の.efiファイルに.bakサフィックスを付けてバックアップを作成します。

/efi/boot/boot<arch>.efiが以前のFreeBSDローダーと一致する場合は、まず/efi/freebsd/loader.efiを更新します。

最後に、EFIローダーファイルの更新が完了すると「完了」と表示されます。
