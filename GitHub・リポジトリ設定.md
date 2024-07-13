## 用意するリポジトリ（1種類）
- [primal](https://github.com/sakataku1991/primal)


## 用意する環境（3種類）
- ローカル環境（`local`）
    - 開発メンバー個人個人の作業環境
    - Docker Compose
        - `compose.yml`
- ステージング環境（`staging`）
    - 開発メンバーのテスト用 兼 クライアントの最終チェック環境
    - Docker Compose
        - `compose-staging.yml`
- 本番環境（`production`）
    - 一般に公開される環境
    - Docker Compose
        - `compose-production.yml`


## Dockerの開発環境・ディレクトリ構成
- [Docker開発環境](https://github.com/sakataku1991/primal/wiki/Docker%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83)
- [ディレクトリ構成](https://github.com/sakataku1991/primal/wiki/%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E6%A7%8B%E6%88%90)


## リポジトリのアクセス権
### Teamの設定
- `primal`（開発メンバーを全員追加＆1つ割り当て）

### Teamの設定
- Team `primal`
    - 坂本

### リポジトリへのアクセス権の設定
- primal・1リポジトリ
    - `primal` チームを `Admin` で追加

### レビュアーの設定
- 「Settings」>「Code and automation」>「Branches」>「Branch protection rule」>「Protect matching branches」>「Require review from Code Owners」にチェックを入れ、`.github/CODEOWNERS` を作成する。
- 以下のPRにて諸々設定した！
    - [PR作成時にレビュアーが自動でアサインされるようにした #000]()


## 【全リポジトリ共通】GitHubリポジトリの環境設定（「Settings」）
- [ ] 「General」>「Default branch」を「develop」に変更する（PR作成時のデフォルトmerge先を「develop」にする）
- [ ] 「General」>「Features」>「Projects」をオフにする
- [ ] 「General」>「Pull Requests」>「Allow rebase merging」をオンにする（PRのrebaseとmergeを選べるようにする）
- [ ] 「General」>「Pull Requests」>「Always suggest updating pull request branches」をオンにする（PRの「アップデートボタン」を使えるようにする）
- [ ] 「General」>「Pull Requests」>「Automatically delete head branches」をオンにする（mergeされたブランチは自動削除する、developブランチなど一部の消えてほしくないブランチは保護設定する）
- [ ] 「Code and automation」>「Branches」>「Branch protection rules」にて、各ブランチごとに「Branch protection rules」を細かく設定する
    - [ ] `main` ブランチの `Do not allow bypassing the above settings` にチェックを入れる（`Admin` 権限の member だったとしても、ブランチ保護ルールをバイパスさせない）
    - [ ] `develop` ブランチの `Do not allow bypassing the above settings` にチェックを入れる（`Admin` 権限の member だったとしても、ブランチ保護ルールをバイパスさせない）
- [ ] 「Security」>「Code security and analysis」>「Dependabot」>「Dependabot alerts」をEnableにする（脆弱性のあるライブラリの警告）
- [ ] 「Security」>「Code security and analysis」>「Dependabot」>「Dependabot security updates」をEnableにする（脆弱性のあるライブラリを自動アップデートする）
- [ ] 「Security」>「Code security and analysis」>「Dependabot」>「Dependabot version updates」をEnableにする（脆弱性のあるライブラリを自動バージョンアップする）
- [ ] 「Security」>「Secrets and variables」>「Actions」>「Repository secrets」>「ACTIONS_RUNNER_DEBUG」を `true` にする（workflowログがデバッグログレベルまで確認できるようになる）
- [ ] 「Security」>「Secrets and variables」>「Actions」>「Repository secrets」>「ACTIONS_STEP_DEBUG」を `true` にする（workflowログがデバッグログレベルまで確認できるようになる）
