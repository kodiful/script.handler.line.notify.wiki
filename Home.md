## Kodiアドオン：LINE Notifyハンドラ

LINE Notifyへメッセージを送信するためのKodiアドオンです。
Kodiアドオンからメッセージを送信し、LINEで受け取ることができます。

RunPluginビルトイン関数を用いて、他のKodiアドオンからLINE Notifyへメッセージを送信できます。
他のKodiアドオンからの接続方法については[API仕様](API仕様)をご覧ください。

事前に[LINE Notifyのマイページ](https://notify-bot.line.me/my/)（LINE IDでのログインが必要）において、パーソナルアクセストークンを発行してください。
初回起動時に[アドオン設定画面](2.アドオン設定)が表示されますので、発行されたトークンの文字列を設定してください。