# bitBuyerプロジェクト（[0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)）
[bitBuyerプロジェクト](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a/wiki)は、[Shohei KIMURA](https://share.evernote.com/note/13987e43-d704-0046-8e37-595bdb942672)が2023年10月29日に社会貢献活動として個人で開始した「暗号資産（仮想通貨）自動取引アプリケーション開発プロジェクト」です。[暗号資産](https://www.google.com/search?q=%E6%9A%97%E5%8F%B7%E8%B3%87%E7%94%A3%20%E3%81%A8%E3%81%AF)とは[ビットコイン](https://www.google.com/search?q=%E3%83%93%E3%83%83%E3%83%88%E3%82%B3%E3%82%A4%E3%83%B3%20%E3%81%A8%E3%81%AF)（BTC）や[イーサリアム](https://www.google.com/search?q=%E3%82%A4%E3%83%BC%E3%82%B5%E3%83%AA%E3%82%A2%E3%83%A0%20%E3%81%A8%E3%81%AF)（ETH）のことを指し、このプロジェクトは、端的に表現すれば「ビットコイン対円の自動取引を行う」アプリケーションを開発するものとなります。このプロジェクトは[オープンソース](https://www.google.com/search?q=%E3%82%AA%E3%83%BC%E3%83%97%E3%83%B3%E3%82%BD%E3%83%BC%E3%82%B9%20%E3%81%A8%E3%81%AF)であり、誰でも無料で[ソースコード](https://www.google.com/search?q=%E3%82%BD%E3%83%BC%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89%20%E3%81%A8%E3%81%AF)にアクセスすることができ、個人利用の範囲内であれば自由にソースコードを変更することが許可されております。また、ライセンス「[GPLv3](https://www.google.com/search?q=%E3%82%B8%E3%82%A7%E3%83%8D%E3%83%A9%E3%83%AB%E3%83%91%E3%83%96%E3%83%AA%E3%83%83%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%BB%E3%83%B3%E3%82%B9%20%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%203%20%E3%81%A8%E3%81%AF)」に従うことで、第三者が改良を施したソースコードを再配布することも許可されております。オリジナル版の名前として用いられている『bitBuyer 0.8.1.a』の “0.8.1.a” は、これがオリジナル版であり、第三者による改訂版ではないことを示すものです。従って、これはアプリケーションのバージョンを表すものではありません（現在、アプリケーションは未完成なため、バージョン表記は行っておりません）。

## プロジェクトの背景
[bitBuyerプロジェクト](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a/wiki)は、2023年10月時点で「暗号資産取引を自動で行うアプリケーションが存在していない（少なくともShohei KIMURAが探した限りでは見当たらない）」こと、「暗号資産取引所が各種API（[アプリケーションプログラミングインターフェース](https://www.google.com/search?q=%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%95%E3%82%A7%E3%83%BC%E3%82%B9%20%E3%81%A8%E3%81%AF)）を公開することは通常の慣例となっている」こと、かつ「[ChatGPT](https://chatgpt.com/)の登場により、[個人でも迅速に開発を行うことが可能となっている](https://www.google.com/search?q=ChatGPT%20%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%20%E5%80%8B%E4%BA%BA%20%E8%BF%85%E9%80%9F%20%E9%96%8B%E7%99%BA)」ことを踏まえ、「誰でも簡単に暗号資産取引を自動で行うことができるようにする」ことを目標として発足いたしました。

## プロジェクトの目的
[bitBuyerプロジェクト](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a/wiki)は、「誰でも簡単に暗号資産取引を自動で行うことができるようにする」ことを目標として掲げていることから、その一環として、ソースコード内には「可能な限り分かりやすいプログラミング初学者向けのドキュメント」を豊富に配置する方針を採用しております。これは、[近年の日本の教育現場でのプログラミング科目の必修化](https://www.google.com/search?q=%E6%97%A5%E6%9C%AC%20%E6%95%99%E8%82%B2%20%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0)に配慮したものであり、ドキュメントは「ソースコードがそのまま教材として機能する」ように整備されております。開発言語として、[高レベルに抽象化](https://www.google.com/search?q=%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E8%A8%80%E8%AA%9E%20%E9%AB%98%E3%83%AC%E3%83%99%E3%83%AB%20%E6%8A%BD%E8%B1%A1%E5%8C%96%20%E3%81%A8%E3%81%AF)されていてプログラミング初学者でも比較的理解しやすい[Python](https://www.google.com/search?q=Python%20%E3%81%A8%E3%81%AF)を採用しているのもこの教育目的のためであり、アプリケーションが実行する自動取引アルゴリズムに若干のパフォーマンス影響を及ぼすことも考慮に入れた上で、「誰でも簡単に」を追求することを優先しております。

## プラットフォーム互換性
[bitBuyer 0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)はShohei KIMURAの開発環境、macOSで動作するように設計されておりますが、これはWindows等の他のプラットフォームとの互換性を排除するものではありません。開発の基本方針として、OS固有の機能を使用する部分は可能な限り少なくし、依存関係を排除できない部分については明確に分離し、[サードパーティ](https://www.google.com/search?q=%E3%82%B5%E3%83%BC%E3%83%89%E3%83%91%E3%83%BC%E3%83%86%E3%82%A3%20%E3%81%A8%E3%81%AF)の開発者が他のプラットフォーム向けに最適化する際の手間を最大限排除する方針を採用しておりますため、サードパーティの開発者は比較的容易に互換性の拡張を行うことが可能となっております。互換性の拡張または確保のために行わなければならない主な事項としては、以下のものが挙げられます。

* [Appleシリコン](https://www.google.com/search?q=Apple%E3%82%B7%E3%83%AA%E3%82%B3%E3%83%B3%20%E3%81%A8%E3%81%AF)の[ARMアーキテクチャ](https://www.google.com/search?q=ARM%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%81%E3%83%A3%20%E3%81%A8%E3%81%AF)に依存する[ライブラリ](https://www.google.com/search?q=%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%20%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%20%E3%81%A8%E3%81%AF)の変更（再パッケージング）。
* [Apple Neural Engine](https://www.google.com/search?q=Apple%20Neural%20Engine%20%E3%81%A8%E3%81%AF)を使用したAI処理部分の変更。

特に後者に関しては、より高度な知識と技術が必要な作業となるため、プログラミング初学者はChatGPT等の[生成AI](https://www.google.com/search?q=%E7%94%9F%E6%88%90AI%20%E3%81%A8%E3%81%AF)の支援を受けながら作業を行うことが推奨されます。

## コア機能
[bitBuyer 0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)は自動取引アルゴリズムにAI技術を採用する方針であり、主に[オンライン機械学習](https://www.google.com/search?q=%E3%82%AA%E3%83%B3%E3%83%A9%E3%82%A4%E3%83%B3%E6%A9%9F%E6%A2%B0%E5%AD%A6%E7%BF%92%20%E3%81%A8%E3%81%AF)の機能を通じてAIモデルをトレーニングし、トレーニングデータから取り引きの最適解を導き出すことで自動取引を実現いたします。トレーニングされたAIモデルは[GitHubリポジトリ](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)に含まれる予定であり、ユーザーはダウンロードしたAIモデルを使用してすぐに自動取引を開始することが可能になる予定です。このため、従来の為替取引アプリケーションのような複雑な[インターフェース](https://www.google.com/search?q=%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%95%E3%82%A7%E3%83%BC%E3%82%B9%20%E3%81%A8%E3%81%AF)になることはなく、また、取引開始前に専門用語が頻出する設定を行わなければならないということもございません。全ては事前に設定済み、及び学習済みであるため、ユーザーは為替取引の未経験者でもストレスを感じることなくアプリケーションの利用を開始することができます。ただし、暗号資産取引において発生しうるリスクや[納税義務](https://www.google.com/search?q=%E6%9A%97%E5%8F%B7%E8%B3%87%E7%94%A3%20%E5%8F%96%E3%82%8A%E5%BC%95%E3%81%8D%20%E7%B4%8D%E7%A8%8E%E7%BE%A9%E5%8B%99)が生じることがある点についての知識を持っておくことが重要であることに変わりはないため、この点については注意が必要です。

また別の注意点として、[bitBuyer 0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)の動作テストは暗号資産取引所「[bitFlyer](https://bitflyer.com/ja-jp)」でのみ行われるため、これ以外の[取引所または販売所](https://www.google.com/search?q=%E6%9A%97%E5%8F%B7%E8%B3%87%E7%94%A3%20%E5%8F%96%E5%BC%95%E6%89%80%20%E8%B2%A9%E5%A3%B2%E6%89%80%20%E9%81%95%E3%81%84)での利用には互換性の点で問題が生じる可能性がございます。[bitBuyer 0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)は高いレベルの汎用性を追求した設計とするため、「[bitbank](https://github.com/bitbankinc/bitbank-api-docs/blob/master/README_JP.md)」「[BitTrade](https://api-doc.bittrade.co.jp/)」「[Coincheck](https://coincheck.com/ja/documents/exchange/api)」「[GMOコイン](https://api.coin.z.com/docs/?python)」のAPIドキュメントも参照して、これらの取引所の仕様にも対応し、さらに[HTTP APIリクエスト](https://www.google.com/search?q=HTTP%20API%20%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%20%E3%81%A8%E3%81%AF)時の[リクエストボディ](https://www.google.com/search?q=HTTP%20API%20%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%20%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%83%9C%E3%83%87%E3%82%A3%20%E3%81%A8%E3%81%AF)には、一般的に採用されている[JSON形式](https://www.google.com/search?q=JSON%E5%BD%A2%E5%BC%8F%20%E3%81%A8%E3%81%AF)に加えて[XML形式](https://www.google.com/search?q=XML%E5%BD%A2%E5%BC%8F%20%E3%81%A8%E3%81%AF)や単なる[URLクエリ](https://www.google.com/search?q=URL%E3%82%AF%E3%82%A8%E3%83%AA%20%E3%81%A8%E3%81%AF)にも対応しております（HTTP APIへのリクエスト実行部分は現在開発中）。また認証方式（[署名](https://www.google.com/search?q=API%20%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%20%E7%BD%B2%E5%90%8D%20%E3%81%A8%E3%81%AF)）は[HMAC-SHA256](https://www.google.com/search?q=HMAC-SHA256%20%E3%81%A8%E3%81%AF)に標準対応とし、さらに別の認証方式にも対応することを検討しております。また、レスポンスデータからのデータの抽出及び正規化も、どのようなレスポンスデータが返されても対応できるように設計されております。これらの対応からお分かりの通り、取引所との互換性の点で問題が生じる可能性は可能な限り排除する設計となっておりますが、アプリケーションが設計時に参照していない取引所で自動取引を行うには、「接続先編集」画面で、その取引所のAPIドキュメントに記載の仕様に則った設定を行う必要がございます。[bitBuyer 0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)の唯一の難点を挙げるとすれば、この設定部分です。

## 追加機能
[bitBuyer 0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)はビットコイン等の暗号資産の自動取引を行うという特性上、24時間365日稼働し続けることが要求されます。このため、AI処理部分やその他のコンポーネント（部品）のパフォーマンス、及びメモリの使用効率を最大限効率化し、ユーザーの使用環境のリソース占有率を可能な限り抑える必要がございます。このための配慮の一環として、システムログが一定量以上溜まらないようにする機能が実装されております。[bitBuyer 0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)はエンターテインメント性の提供を目的として、画面左部にシステムログを表示するサイドバーを設けており、ここに日本語で、現在行っている処理の内容をリアルタイムで表示いたします。このシステムログのテキストは[デバッグ](https://www.google.com/search?q=%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%20%E3%81%A8%E3%81%AF)目的に使用可能なものでもありますが、基本的にはエンターテインメント性の提供が目的であるため、これが必要以上に蓄積されないようにすることでメモリの使用効率の向上を図っております。とはいえ、どちらかと言えばAI処理部分がリソース占有率の大部分を占めるため、目下の課題はこちらのパフォーマンスの向上にございます。

* 利益試算機能：エンターテインメント性の提供の一環として、現在の[トレーディングパフォーマンス](https://www.google.com/search?q=FX%20%E3%83%88%E3%83%AC%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%91%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%B3%E3%82%B9%20%E3%81%A8%E3%81%AF)に基づいた将来の利益の試算機能を実装予定です。
* [ヒストリカルデータ](https://www.google.com/search?q=FX%20%E3%83%92%E3%82%B9%E3%83%88%E3%83%AA%E3%82%AB%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%20%E3%81%A8%E3%81%AF)の[CSV](https://www.google.com/search?q=CSV%E5%BD%A2%E5%BC%8F%20%E3%81%A8%E3%81%AF)保存機能：通常、暗号資産取引所では取引成績を報告書にまとめる機能が提供されておりますが、[bitBuyer 0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)では複数の取引所（最大五つ）に同時に接続して同時に異なる取り引きを行う機能が実装されるため、それぞれの取引成績を一つのCSVファイルにまとめて保存する機能を実装予定です。ただし、似たようなことはChatGPT等の生成AIでも行えるため、この機能の実装の優先度は低めです。

## 現在の開発状況
[bitBuyer 0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)は現在、HTTP APIへのリクエスト実行部分を開発中です。開発済みの機能は以下にまとめます。

※2024年6月末から10月末までの開発休憩期間を経て、現在は[公式サイト](https://coin-clash-lab.com/)の充実に取り組んでおります。これが終わり次第、開発を再開いたします（[最新のお知らせ](https://coin-clash-lab.com/2024/11/20/%E3%81%8A%E7%9F%A5%E3%82%89%E3%81%9B-%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E5%8F%B2-%E6%9B%B4%E6%96%B0-%E4%BB%8A%E5%BE%8C-%E3%81%A4%E3%81%84%E3%81%A6)）。

* 全体的なGUI（[グラフィカルユーザーインターフェース](https://www.google.com/search?q=%E3%82%B0%E3%83%A9%E3%83%95%E3%82%A3%E3%82%AB%E3%83%AB%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%95%E3%82%A7%E3%83%BC%E3%82%B9%20%E3%81%A8%E3%81%AF)）。
* システムログ表示機能。
* システムログの必要に応じた省略機能。
* システムログの必要に応じた削除機能。
* レスポンスデータからのデータの抽出及び正規化機能（1,400行超）。
* 上記の機能に応じた「接続先編集」画面のGUI。
* [APIキー](https://www.google.com/search?q=API%E3%82%AD%E3%83%BC%20%E3%81%A8%E3%81%AF)及び[APIシークレット](https://www.google.com/search?q=API%E3%82%B7%E3%83%BC%E3%82%AF%E3%83%AC%E3%83%83%E3%83%88%20%E3%81%A8%E3%81%AF)の[AES暗号化](https://www.google.com/search?q=AES%E6%9A%97%E5%8F%B7%E5%8C%96%20%E3%81%A8%E3%81%AF)機能。

以下は今後の開発予定です。

1. HTTP APIへのリクエスト実行部分に応じた「接続先編集」画面のGUIの更新。
1. 暗号化キーの定期時間毎の変更機能。
1. AI処理部分（詳細な開発フローは今後ChatGPTと協議）。
1. エンジン（自動取引アルゴリズム）稼働状況画面のGUI。
1. 利益試算機能。
1. ヒストリカルデータのCSV保存機能。

開発予定は進捗に応じて適宜追加及び変更されます。

## こだわり
Shohei KIMURAは重複処理の記述を最大限行わない効率的な[コーディング](https://www.google.com/search?q=%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%20%E3%81%A8%E3%81%AF)を行いつつ、一つのメインモジュールの行数が増加していくことを楽しんでおりますため、このメインモジュールを複数のモジュールに分割することは考えておりません（[モノリシック](https://www.google.com/search?q=%E3%83%A2%E3%83%8E%E3%83%AA%E3%82%B7%E3%83%83%E3%82%AF%20%E3%81%A8%E3%81%AF)方式）。このため、あくまでオリジナル版（[0.8.1.a](https://github.com/ShoheiKIMURA389/The-Cryptocurrency-Auto-Trading-Application-bitBuyer-0.8.1.a)）はメインモジュールのみで構成されます。従って、単に複数のモジュールに分割したものを改訂版として再配布することも許可されております（モジュール化）。

また、Pythonでは関数名は[スネークケース](https://www.google.com/search?q=%E3%82%B9%E3%83%8D%E3%83%BC%E3%82%AF%E3%82%B1%E3%83%BC%E3%82%B9%20%E3%81%A8%E3%81%AF)で記述することが一般的ですが、Shohei KIMURAはこれを好まないため、[アッパーキャメルケース](https://www.google.com/search?q=%E3%82%A2%E3%83%83%E3%83%91%E3%83%BC%E3%82%AD%E3%83%A3%E3%83%A1%E3%83%AB%E3%82%B1%E3%83%BC%E3%82%B9%20%E3%81%A8%E3%81%AF)を使用しております。さらに変数名もアッパーキャメルケースにしております。これはこのプロジェクトの目的である教育的価値の提供に反するものではございますが、この点についてはShohei KIMURAの好みを優先しております。従って、単にこれを変更したものを改訂版として再配布することも許可されております。

## ご寄付いただけますか？
このプロジェクトは完全なオープンソースプロジェクトとして、[アフィリエイト](https://www.google.com/search?q=%E3%82%A2%E3%83%95%E3%82%A3%E3%83%AA%E3%82%A8%E3%82%A4%E3%83%88%20%E3%81%A8%E3%81%AF)を含め、営利活動を一切行っておりません。このため、開発者Shohei KIMURAは完全な社会貢献活動としてこのプロジェクトに取り組んでおります。もし、ご寄付いただけると、それは大きなモチベーションに繋がります。

お気持ちだけでも構いません。あなたの手で、このプロジェクトを応援してみませんか？<br>
[寄付ページはこちら](https://www.paypal.com/ncp/payment/94AVNEYF53NCA)。