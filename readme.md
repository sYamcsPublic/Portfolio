# sYamcs Portfolio

C/Sやwebアプリの開発保守に従事し、日々業務改善に取り組んでいるエンジニアです。バックエンドを中心に、フロントエンドやインフラを含め、幅広い経験を積んでいます。

## 開発言語などのスキルと経験

|実務年数|開発言語などのスキル
|:-|:-
|5年～|GAS、HTML、CSS、JavaScript、Excel、VBA、VBS、C、C++、C#、COBOL、JAVA、Shell、DB2、zOS
|3年～|Python、PostgreSQL、Oracle、Apache、Linux(CentOS、RedHat、Ubuntu)、Git、Subversion
|1年～|Ruby、PHP、TypeScript、React、Angular、Cloudflare

これらのスキルは他の方に教えることができるレベルです。（実際に教えています）

## 作品紹介

### HomePilot - PCをスマートグラスやスマートフォンから操作する統合型PWA

Github：https://github.com/sYamcsPublic/HomePilot

開発言語等：React、TypeScript、Vite、PWA、Cloudflare Workers、Cloudflare Tunnel、Node.js、OpenCode、EvenHub SDK、Even Realities G2

HomePilotは、自宅PCのファイル操作とAI Agentを、パソコン・スマートフォン・Even Realities G2スマートグラスから利用できるようにした統合型PWAです。PC上のファイルをスマートフォンやスマートグラスから閲覧・操作できるExplorer機能に加え、OpenCodeと連携したAI Agentによるファイル操作や対話機能を実装しています。

PC上で動作するGatewayとCloudflare Tunnelを組み合わせることで、自宅PCのファイルシステムへ外部デバイスから安全にアクセスできる構成とし、PC・スマートフォン・スマートグラスという異なるデバイス間でAgentのセッションや状態を共有できるよう設計しています。また、音声入力にも対応し、スマートフォンおよびEven Realities G2からAI Agentとの対話が可能です。

実際の開発では、ChatGPTを設計・調査・デバッグ・実装方針の検討に活用し、OpenCode/MiMoによるコード実装と、自身によるビルド・実機検証を組み合わせたAI支援開発を実践しています。

### Docs Reader for EvenHub - Googleドキュメント専用のスマートグラス向け読書アプリ
URL：https://docsreader4eh.syamcspublic.workers.dev/

Github：https://github.com/sYamcsPublic/DocsReader4EH

開発言語等：Cloudflare Workers、React、TailwindCSS、Google Identity Services (GIS)、Google Drive API、Google Docs API、PWA、(Google Apps Script (GAS))

Docs Reader for EvenHubは、Even Realities G2スマートグラス上でGoogleドキュメントを快適に閲覧するための読書支援アプリです。Google Drive内の特定フォルダに保存されたGoogleドキュメントを取得し、テキスト情報をスマートグラス向けに最適化して表示します。自動スクロール・自動更新機能を備え、日本語・英語のマルチバイト文字にも対応しています。PWAとして実装しており、スマートフォンやPCからの導入性も高く、ウェアラブルデバイスとの連携を意識したUI/UXを設計・開発しました。

### Cal Watch - Even G2向け月間カレンダーウィジェット＆プラグイン

Github：https://github.com/sYamcsPublic/CalWatch

開発言語等：TypeScript、Vite、EvenHub SDK、Cloudflare Workers、Even Realities G2

Cal Watchは、Even Realities G2スマートグラスに1か月分のカレンダーグリッドそのものを表示する月間カレンダーです。今日の予定ではなく月全体の見取り図を、ダッシュボードウィジェット・タップ時全画面・プラグインの3つの表示面に常駐させ、今日の日付は括弧で示します。スワイプで前月・翌月をめくれるほか、日付書式（YYYY/MM/DD・M/D/YYYY・和暦）、週の開始曜日、タイムゾーン（世界時計）、スクロールロックなどの設定を、スマートフォン側画面とグラス側メニューの両方から変更できます。アカウント登録やカレンダーサービスへのサインインは不要で、予定データ自体は読み取りません。

グラス側は固定フォントのテキスト表示で、使えるテキストコンテナは1画面8個までという制約の中、ヘッダー1個＋曜日列7個の構成で列位置を固定し、実機・シミュレータで文字幅を実測して空白量を校正することで、桁ずれのない月間グリッドを実現しました。ウィジェットの表示データはCloudflare Workersのバックエンドが生成し、表示設定だけをクエリで受け取るため、予定や個人情報は扱いません。

### Memorize - 暗記をサポートする学習アプリ
URL：https://memorize.pekemalu.workers.dev/

開発言語等：Cloudflare(Workers, KV)、Google Apps Script (GAS)、Gemini、React(PWA)

Memorizeは、効率的な暗記をサポートする学習アプリです。小学生から社会人の学びなおしまで、幅広い層をターゲットとしています。パソコン・スマートフォンなどデバイスを選ばず、スキマ時間で手軽に学習できるよう設計しています。

### Maze - 無限に続く迷路アプリ
URL：https://maze-28d.pages.dev/

開発言語等：Cloudflare(Pages, KV)、HTML/CSS/VanillaJavaScript、PWA

Mazeはクリアする度に形が変わる無限に続く迷路アプリで、子供向けに制作しました。スマートフォンやタブレットでの操作性を重視しています。

### SiriTori - 一人用のしりとりアプリ
URL：https://syamcspublic.github.io/SiriTori/  

Github：https://github.com/sYamcsPublic/SiriTori/

開発言語等：Google Apps Script (GAS)、HTML/CSS/VanillaJavaScript、PWA

SiriToriは一人用のしりとりアプリで、子供向けに使いやすいUIを重視しています。GASを使用して定期的にGoogleサジェストからしりとりのネタを収集しています。

### ConsoleJS - webアプリのデバッグを支援するライブラリ
URL：https://syamcspublic.github.io/ConsoleJS/

Github：https://github.com/sYamcsPublic/ConsoleJS/

開発言語等：~Google Apps Script (GAS)~、Google Identity Services (GIS)、HTML/CSS/VanillaJavaScript、PWA

ConsoleJSはwebアプリのデバッグを支援する独自のライブラリで、"console.log"をフックしてログを表示します。さらに、一部の機能(IndexedDB等)はデバッグ以外の用途にも利用できるようにしました。

### YouTubeTool - YouTube情報の取得

デモ版をご覧いただくには[こちらのリンク](https://docs.google.com/spreadsheets/d/1gqsHAIswcyhJtCK5gZ05JnLJlLXTB3L9hXpDAm9bITQ/edit#gid=0)をパソコンからご参照ください。（スマートフォンから参照することも可能ですが、スプレッドシートの特性により正常に動作しない可能性がございます）

開発言語等: Google Apps Script (GAS)、Googleスプレッドシート

YouTubeToolはYouTubeのチャンネルURLからチャンネル情報や動画情報を取得して、Googleスプレッドシートに出力するツールです。デモ版では一部の機能を制限していますが、導入をご検討される際はお気軽にご連絡ください。

## 開発支援ツール — Pekemalu Works

個人開発で得た知見を活かし、Webアプリ開発や動作検証などで役立つ小さな開発支援ツールを制作・公開しています。

現在は、ブラウザ内でファイルやフォルダを扱うためのJavaScript / TypeScriptライブラリ、Webアプリのトラブル切り分けを支援する診断ツール、HTTPレスポンスを再現するローカルテストサーバーなどを公開しています。

商品一覧： [Pekemalu Works（BOOTH）](https://pekemalu.booth.pm/)

## 最後に
もし興味がございましたら syamcspublic+business@gmail.com もしくは、[クラウドワークス](https://crowdworks.jp/) の [sYamcs](https://crowdworks.jp/public/employees/156976) までお気軽にお問い合わせください。

最後まで読んでいただき、ありがとうございました！


