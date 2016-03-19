Welcome to the test wiki!

* git for windowsインストール（git version2.7.4.windows.1）
  * ウィルスソフトは一時停止
  * $ git config --global user.name "<ユーザ名>"
  * $ git config --global user.email "<メールアドレス>"
  * $ git config --global color.ui auto # gitの出力をカラーリング
  * $ git config --global alias.co checkout # エイリアス設定
  * $ git config --global alias.b branch
  * $ git config --global alias.s status
  * $ git config --global -l # 設定確認用
* github アカウント作成（karunin）
* sshキー作成(git bash上)
  * ssh-keygen
  * エンターキー3回
  * 登録した公開鍵をアカウントに追加
    * $ clip < ~/.ssh/id_rsa.pub
  * $ ssh -T git@github.com # 接続テスト用
* gitリポジトリ作成
```ruby
mkdir test
cd test
echo "# test" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin git@github.com:karunin/test.git
git push -u origin master # -uは次回から git push だけで勝手に origin master で push してくれる。
```