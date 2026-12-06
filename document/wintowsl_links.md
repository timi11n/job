# Windows・WSL 連携・環境設定メモ

対象環境: Ubuntu 26.04.1 LTS（WSL2） / Windows 11 / Extreme SSD（D: ドライブ）
リンクパス: `~/links/youtube` -> `/mnt/d/YouTube`

## 1. `/etc/wsl.conf`（Windowsドライブのマウント設定）
Windows側のファイル権限維持と、WSLからの実行ファイル（`code` コマンド等）呼び出しを両立するための設定。

    [automount]
    enabled = true
    options = "metadata,umask=022,fmask=011"

※変更後は Windows PowerShell で `wsl --shutdown` を実行して反映する。

## 2. 外付けSSD（D:ドライブ）のマウントおよびシンボリックリンク作成

    # D:ドライブを /mnt/d にマウント
    sudo mount -t drvfs D: /mnt/d

    # シンボリックリンクの作成
    mkdir -p ~/links
    ln -s /mnt/d/YouTube ~/links/youtube

## 3. 動作確認コマンド

    # マウントオプション（metadata）の確認
    mount | grep /mnt/c

    # リンク先パスの確認
    ls -ld ~/links/youtube
    # 期待される出力: /home/noa/links/youtube -> /mnt/d/YouTube

    # ファイル読み書き・削除テスト
    touch ~/links/youtube/_wsl_test.txt
    rm ~/links/youtube/_wsl_test.txt

## 4. 運用時の注意事項
- **再起動後の再マウント:** `sudo mount` によるマウントはPCやWSLの再起動でリセットされるため、再起動後に `/mnt/d` が空になっている場合は再度 `sudo mount -t drvfs D: /mnt/d` を実行する。
- **SSD取り外し時の手順:** WSL側で `~/links/youtube` 配下のディレクトリやファイルを開いていない状態にしてから、Windows側で「ハードウェアの安全な取り外し」を実行する。
- **誤削除・一括変更の防止:** `/mnt/d` 配下で `rm -rf` や `chmod -R` を実行する際は、必ず `pwd` で現在地を確認し、対象サブフォルダに絞って実行する。