#コマンドのショートカット(Aliase)
このプラグインはちょっとコマンド名が長めなので頭文字をとって"nhh"にしたいとかの時、SpigotのAliaseを使うと便利です  

##注意事項 
* spigotを使ってね  

##短縮する
commands.ymlに追記します

      nhh:  
      - nohonehose $1-

これにより、`nhh reload`と打つと`nohonehose reload`と打ったのと同じになります  
__末尾の`$1`を忘れないように!!__(忘れるとオプションが機能しません)
