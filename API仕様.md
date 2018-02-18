RunPluginビルトイン関数を用いて、他のKodiアドオンからLINE Notifyハンドラを利用できます。
以下は、 _mytoken_ と名前をつけたトークンを用いて、メッセージ _hello_ を、LINE Notifyへ送信する簡単な実行例です。

<pre>
xbmc.executebuiltin('RunPlugin(plugin://script.handler.line.notify/?action=send&name=mytoken&message=hello)')
</pre>

***

### API仕様

LINE NotifyハンドラのアドオンIDおよび引数は以下の通りです。

|アドオンID|
|:---|
|script.handler.line.notify|

|引数名|内容|その他|
|:---|:---|:---|
|action|send（固定文字列）|省略不可|
|name|トークン名の文字列|省略不可|
|message|メッセージの文字列|省略不可|

***

### データを変数に格納して送信する例

引数を辞書に格納してurllib.urlencodeした文字列を、RunPluginビルトイン関数の引数として記述します。

<pre>
name = 'mytoken'
message = 'こんにちは'
values = {'action':'send', 'name':name, 'message':message}
postdata = urllib.urlencode(values)
xbmc.executebuiltin('RunPlugin(plugin://script.handler.line.notify/?%s)' % (postdata))
</pre>