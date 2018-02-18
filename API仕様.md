RunPluginビルトイン関数を用いて、他のKodiアドオンからLINE Notifyハンドラを利用できます。
以下は、“mytoken”と名前をつけたトークンを用いてメッセージ“hello”をLINE Notify送信する簡単な実行例です。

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
|message|メッセージ文字列をURLエンコードしてください|