=====================
FlexConfirmMailの機能
=====================

このページでは、FlexConfirmMail for Outlookの機能と動作環境を紹介します。

.. contents::
   :local:
   :backlinks: none

機能紹介
============

FlexConfirmMail for Outlookは、メール送信時に起動します。確認が必要な項目を自動検出し、確認画面を表示し、送信者がすべての項目をチェックして初めて、メールを送信できます。
日々のメール送信時に起こりがちな誤送信を防止するために、実際の運用に合わせて必要な確認を行えるようにできます。

.. list-table::
   :widths: 5 10 10

   * - 宛先確認
     - To、Cc、Bccにある宛先の送信前チェックをするため、メールの送信時に右図（クリックで拡大）のような確認ダイアログが表示されるようになります。組織内として扱うドメインや、特に注意の必要なドメインを設定可能です。
     - .. figure:: _static/MainDialog.png
          :width: 95%
   * - BCCへの変換
     - To、Ccが一定数以上の場合に、BCCへの変換を促すことができます。宛先の数の閾値は設定可能です。
     - 
   * - 添付ファイルチェック
     - 送信前の添付ファイルについて、特定の拡張子や文字列を含むファイルに対しての警告表示が可能です。
     -
   * - 件名、本文チェック
     - | 送信前に件名と本文の確認が可能です。
       | 特定の文字列を含む本文に対しての警告表示が可能です。
     -
   * - メール送信前カウントダウン 
     - 送信ボタンを押してからあらかじめ設定した時間カウントダウン画面を表示し、カウントダウン後に実際に送信されます。
     - .. figure:: _static/CountDialog.png
          :width: 95%
   * - 会議通知連携
     - 会議の招待状を送信する際の宛先確認も可能です。
     - 

.. _feature-webserver:

一般的なOfficeアドインと違う点
=================================

FlexConfirmMail for Outlookは、外部のWebサーバーを必要としません。

一般的なOffice アドインは、提供元が用意したWebサーバーからアドインを読み込みます。
FlexConfirmMail for Outlookは、アドインを配信するWebサーバーも各PCにインストールするため、アドインの読み込みで外部のWebサーバーにアクセスすることはありません。
このWebサーバーはそのPCの中からのみ接続でき、外部には公開されません。

* **外部のWebサーバー障害の影響を受けない** — 外部のWebサーバーのダウンでアドインが読み込めず、メールを送信できなくなる、というリスクがありません
* **ネットワーク設定の変更が不要** — 外部へのアクセスが発生しないため、プロキシや通信許可の設定を見直す必要がありません

社内ポリシーで外部ドメインへの通信を許可できない環境、可用性要件が高い環境でもご導入いただけます。


.. _feature-vs-gateway:

ゲートウェイ型製品との違い
------------------------------

多くの誤送信防止製品は、メールを外部の専用サーバー経由で送信する方式です。FlexConfirmMailはOutlookのアドインとして送信前にチェックするため、メールの送信経路を変える必要がなく、誤送信対策のためのサーバーをメールが経由することもありません。

.. list-table::
   :widths: 22 39 39
   :header-rows: 1

   * - 項目
     - ゲートウェイ型（他社製品の典型）
     - FlexConfirmMail for Outlook
   * - **メールの経路**
     - 送信メールがベンダーのサーバーを通過する
     - **現在の経路のまま。誤送信対策のためのサーバーを経由しない。**
   * - **送信ルートの設定変更**
     - 必要（SMTPリレーの追加など）
     - 不要
   * - **DNSレコードの変更**
     - SPFレコードへの追加が必須
     - 不要
   * - **ファイアウォールの開放**
     - 専用ポートへの outbound を許可する必要がある製品がある
     - 不要（既存の送信設定のまま）
   * - **サービス停止時の影響**
     - ベンダー側障害でメールが送れなくなる可能性がある
     - アドイン自体はクライアント側で動作
   * - **上長承認・脱PPAP**
     - 対応製品がある
     - **非対応**
   * - **対応メーラー**
     - Outlook以外（Gmail、Thunderbird、Apple Mail等）に対応する製品がある
     - Outlook（新しいOutlook／クラシック2024以降／Outlook on the web）と Thunderbird



動作環境
==================

.. list-table::
   :widths: 10, 20

   * - 対応メールクライアント     
     - * Microsoft 365 Outlook（Outlook on the web）
          * Google Chrome
          * Mozilla Firefox
          * Microsoft Edge
       * Microsoft Outlook for Windows（デスクトップアプリ）
          * 新しいOutlook       
          * クラシックOutlook（バージョン2024以降）                      
   * - 対応OS
     - Microsoft Windows10, 11
   * - 設定集中管理
     - 可能
   * - 対応言語
     - 日本語、英語
   * - その他要件
     - メールサーバーは以下のいずれかであること
        * Microsoft 365
        * Exchange Online
        
.. _versions:
FlexConfirmMail のバージョンについて
========================================
FlexConfirmMailは、利用しているメールクライアントに合わせてバージョンを用意しています。どちらも送信前に確認ダイアログを表示し、宛先・添付ファイル・件名・本文をチェックするという基本の考え方は共通です。一方で、**版によってできることが異なる点**があります。特に「送信そのものを止めることができるか」については差があるため、このページを読み進める前に位置づけをご確認ください。
2014年の提供開始以来、FlexConfirmMailは**数万のユーザー**にご利用いただいています。

.. _version-outlook:
FlexConfirmMail for Outlook (VSTO版）
--------------------------------
このページの説明は**新しいOutlook** と **クラシックOutlook（バージョン2024以降）** 対応のFlexConfirmMail for Outlookの内容です。Microsoft 365 / Exchange Online 環境の Outlook でご利用いただけます。
一方で、Windows上の従来版Outlook（VSTO / COMアドイン対応版）で動作するバージョンもございますのでご希望の場合はお気軽にお問合せください。


.. _version-thunderbird:
FlexConfirmMail for Thunderbird
--------------------------------------
Thunderbird向けの版で、**2014年の提供開始以来の一番古い版であると同時に、最も実績のある版です。** **無償でダウンロードしてそのまま利用できます。** 現在も継続的に更新されています。
配布は Thunderbird Add-on サイトから行っています。用途に合わせて2種類から選べます。
* **企業利用向け安定板**　FlexConfirmMail Stable: https://services.addons.thunderbird.net/ja/thunderbird/addon/flex-confirm-mail-stable/
* **一般向け最新版**　FlexConfirmMail: https://addons.thunderbird.net/ja/thunderbird/addon/flex-confirm-mail/


.. raw:: html

   <hr class="fcm-divider">

実際の動作は、最長3ヶ月の評価版でご自身のOutlookでお試しいただけます。

.. include:: _includes/cta.rst
