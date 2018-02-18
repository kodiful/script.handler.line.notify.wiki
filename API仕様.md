RunPluginビルトイン関数を用いて、他のKodiアドオンからLINE Notifyハンドラを利用できます。
以下は、“mytoken”と名前をつけたトークンを用いて、メッセージ“hello”を、LINE Notifyへ送信する簡単な実行例です。

<pre>
xbmc.executebuiltin('RunPlugin(plugin://script.handler.line.notify/?action=send&name=mytoken&message=hello)')
</pre>

***

### API仕様

音声合成ハンドラは以下の引数をサポートします。

|引数名|内容|
|:---|:---|
|action|send|
|name|トークン名をURLエンコードしてください|
|message|メッセージの文字列をURLエンコードしてください|

***

### トークン名、メッセージを変数に格納して送信する例

引数を辞書に格納し、urllib.urlencodeしてRunPluginビルトイン関数に受け渡します。

<pre>
name = 'mytoken'
message = 'こんにちは'
values = {'action':'send', 'name':name, 'message':message}
postdata = urllib.urlencode(values)
xbmc.executebuiltin('RunPlugin(plugin://script.handler.line.notify/?%s)' % (postdata))
</pre>

