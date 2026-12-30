# サポート

[Dictofon · HTML](https://artemleonich.github.io/dictofon-support/ja/support.html)

iPhone の設定画面で Dictofon の音声キーボードを追加し、オフラインで入力する手順を詳しく説明します。音声メッセージの読み込み方、認識できる言語、必要な空き容量や要約のメモリ要件を確認し、録音を共有せずにサポートへ連絡できます。

[会議の録音から言葉を探すには](https://artemleonich.github.io/dictofon-support/ja/support.html#find)

[SRT または VTT 形式で字幕を書き出す](https://artemleonich.github.io/dictofon-support/ja/support.html#captions) · [iCloud は何を同期しますか？](https://artemleonich.github.io/dictofon-support/ja/privacy.html#icloud)

## 音声キーボード

「設定 → 一般 → キーボード → キーボード」で Dictofon を追加し、フルアクセスを許可します。Dictofon で音声セッションを開始し、チャットに戻って地球儀で切り替えます。保護された欄や一部のアプリでは使えないのでメモで試してください。終了時は停止します。

プレビュー版 · 3.3.0 (35) Dictofon 3.3.0 でマイクとライブアクティビティを許可します。アプリのロックがオフの状態で、コントロールセンターに Dictate Anywhere を追加します。チャットで Dictofon キーボードを選び、コントロールを実行してコントロールセンターを閉じます。聞き取り開始後に話し、文と文の間に少し間を置きます。最後に Stop をタップします。

## 動作環境

iOS または iPadOS 26 以降。画面は英語、ロシア語、簡体字中国語。オフライン認識は欧州の25言語。数 GB の空き容量と任意の言語パック約 630 MB が必要です。要約と質問には 8 GB 以上のメモリが必要で、アプリを開いておきます。

Apple Watch の Dictofon で録音ボタンをタップして開始し、もう一度タップして停止します。ペアリングした iPhone に録音が転送されたら、iPhone でメモを開き、文字起こしを確認します。

iPhone で中国語の録音を文字にするには、文字起こしの言語に中国語を選び、必要に応じて Whisper をダウンロードします。お使いの端末で中国語の Apple Speech が表示される場合は、そちらも選べます。

## 会議の録音から言葉を探すには

1. 参加者の同意を得て録音し、締め切りの話が出たらブックマークを付けます。録音を止め、文字起こしを待ちます。ロシア語の場合は先に GigaAM 4 を選び、オフラインで一文試してください。

2. ノートを開き、虫眼鏡をタップして名前の一部を入力します。矢印で検索結果を移動し、該当箇所をタップして担当者と期限を聞き直します。名前が誤っている場合は前後の単語で検索します。

3. テキストを修正してから PDF または Markdown で共有します。要約とチャットには 8 GB 以上のメモリが必要です。アプリを開いたままにしてください。リマインダーに送る前に録音で日付を確認します。

候補も含めてタスクを確認し、一覧の下の「To Reminders」をタップします。必要に応じてアクセスを許可し、「リマインダー」のデフォルトリストで期限を確認します。

画面の表示言語と音声認識の対応言語は別です。

![「макеты」（デザイン案）は 2 件あり、最初の箇所はサンプルの 0:04 です。](https://artemleonich.github.io/dictofon-support/assets/search-ru.png)

ロシア語の例 · プレビュー版 · iPad シミュレータ · 3.3.0 (34) · RU · 「макеты」（デザイン案）は 2 件あり、最初の箇所はサンプルの 0:04 です。

03:06 · GigaAM 4 · RU · Mac 1.2 (5)

## 見学開始は 10:15 と 10:50 のどちら？

架空の博物館の講義原稿から、ロシア語の合成音声を 3 分 6 秒作成しました。Mac でプレビュー版の文字起こし、検索、字幕のコードを検証しました。iPhone のマイクは使用していません。

正しい時刻は 10:15 で、2:12 にもう一度出てきます。2:04 の 10:50 は誤りの例です。「Орлов」で検索すると、担当者の名前が 0:36 と 2:21 に見つかります。地図は 12 枚、参加者は 10 人で、予備は 2 枚です。

> 01:35 · ~~на основание~~ → **на основании** одного наблюдения

1:35 でロシア語の語尾に誤りがあり、原稿を確認して 1 語修正しました。この SRT は各文に同じ時間を割り当てるため、時刻は目安です。

[原稿 · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/reference-ru.txt)

[認識結果 · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/transcript-raw.txt)

[1 語修正後 · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/corrected-once.txt)

[字幕の例 · SRT](https://artemleonich.github.io/dictofon-support/assets/lesson/lecture.srt)

## SRT または VTT 形式で字幕を書き出す

文字起こしが終わったら、メモを開いて「…」から書き出しを選びます。SRT または VTT を選択し、確定して「ファイル」に保存します。

最初と最後の字幕を音声と照らし合わせます。発言ごとの時刻情報がない場合、Dictofon は文ごとに時間を推定します。ずれがあれば字幕エディタで調整します。

[見学開始は 10:15 と 10:50 のどちら？](https://artemleonich.github.io/dictofon-support/ja/support.html#lecture)

macOS 26+

## 会議と参加者

Mac の会議一覧から録音を検索し、話者と発言を確認します。端末内で処理するには外部サービスをオフのままにします。

iPhone のメモで「共有」をタップし、音声ファイルが含まれていることを確認してから Mac に送ります。Mac 版 Dictofon で「Transcribe File…」を選び、その音声ファイルを指定します。

![会議と参加者 · Dictofon](https://artemleonich.github.io/dictofon-support/assets/meetings-en.png)

会議と参加者 · プレビュー版 · macOS · 1.2 (5) · EN

プレビュー版 · iOS 3.3.0 (35)

## 一時停止中もマイクはオンですか？

録音画面の右上にあるキーボードのアイコンをタップします。必要に応じて設定画面が開きます。音声入力中はキーボード中央の一時停止ボタンをタップします。無音が45秒続くと自動で一時停止します。

この場合、マイクは最長10分間オンのままになります。一時停止中の新しい発話は保存も文字起こしもされません。直前の発話の処理は完了することがあります。

再開するにはキーボードの三角形をタップします。「Stop」をタップするとマイクがすぐにオフになります。コントロールセンターで一時停止した場合もマイクはオフになります。

[一時停止中もマイクはオン。中央に再開ボタン、右上に「Stop」があります。](https://artemleonich.github.io/dictofon-support/ja/guides/offline-voice-keyboard-iphone.html#microphone)

## よくある質問

### 音声入力を始めるには？

「設定 → 一般 → キーボード → キーボード」で Dictofon を追加し、フルアクセスを許可します。Dictofon で音声セッションを開始し、チャットに戻って地球儀で切り替えます。保護された欄や一部のアプリでは使えないのでメモで試してください。終了時は停止します。 Dictofon 3.3.0 でマイクとライブアクティビティを許可します。アプリのロックがオフの状態で、コントロールセンターに Dictate Anywhere を追加します。チャットで Dictofon キーボードを選び、コントロールを実行してコントロールセンターを閉じます。聞き取り開始後に話し、文と文の間に少し間を置きます。最後に Stop をタップします。

### 読み込めるファイルは？

音声、動画、Telegram や WhatsApp から保存した Ogg/Opus 音声を開けます。音声、TXT、PDF、Markdown、SRT・VTT 字幕に書き出せます。

### 要約を確認するには？

録音に質問し、要約から元の発言に戻って音声を確認。作業項目を Apple のリマインダーに送れます。

### 問い合わせには何を書きますか？

端末、OS、アプリのバージョン、手順、結果をお知らせください。個人的な録音や文字起こし、パスワード、認証コードは送らないでください。

## 問い合わせる

端末、OS、アプリのバージョン、手順、結果をお知らせください。個人的な録音や文字起こし、パスワード、認証コードは送らないでください。

[hoodoos-runaway5l@icloud.com ↗](mailto:hoodoos-runaway5l@icloud.com)

開発者 · Artem Leonov · iOS 26+ · iPadOS 26+ · watchOS 26+ · macOS 26+ · App Store · iOS 3.2.1 · 2026-12-29 · プレビュー版 · iOS 3.3.0 (35) · Mac 1.2 (5)

[App Store で見る](https://apps.apple.com/jp/app/id6755906319)
