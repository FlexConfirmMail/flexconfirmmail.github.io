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
     - To、Cc、Bccにある宛先の送信前チェックをするため、メールの送信時に右図（クリックで拡大）のような確認ダイアログが表示されるようになります。確認項目は任意で設定できます。

       * 組織内として扱うドメイン、メールアドレス指定
       * 特に注意が必要な外部ドメイン、メールアドレスが含まれる場合の警告表示/送信禁止
       * 返信時に今まで含まれていないドメインのメールアドレスが追加された場合の警告表示
       * 特定の文字列がメールアドレスが含まれる場合の警告表示
     - .. figure:: _static/address-check.png
          :width: 95%
   * - BCCへの変換
     - To、Ccが一定数以上の場合に、BCCへの変換を促すことができます。宛先の数の閾値は設定可能です。
     - .. figure:: _static/bcc-check.png
          :width: 95%
   * - BCC変換
     - To、Ccに一定数の宛先が存在する場合に、BCCへ変換することが可能です。To、Ccに一定数のドメインが含まれる場合の警告表示も可能です。
     -
   * - 添付ファイルチェック
     - 送信前の添付ファイルについて、特定の拡張子や文字列を含むファイルに対しての警告表示が可能です。
     - .. figure:: _static/attachment-check.png
          :width: 95%
   * - 件名、本文チェック
     - | 送信前に件名と本文の確認が可能です。
       | 特定の文字列を含む本文に対しての警告表示が可能です。
     - .. figure:: _static/title-check.png
          :width: 95%
   * - メール送信前カウントダウン
     - 送信ボタンを押してからあらかじめ設定した時間カウントダウン画面を表示し、カウントダウン後に実際に送信されます。
     - .. figure:: _static/countdown.png
          :width: 95%
   * - 会議通知連携
     - 会議の招待状を送信する際の宛先確認も可能です。
     -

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

FlexConfirmMail の種類について
========================================

このページの説明は **新しいOutlook** と **Outlook on the web** 、 **クラシックOutlook（バージョン2024以降）** 対応のFlexConfirmMail for Outlookの内容です。
FlexConfirmMailは、メールクライアントごとに異なる種類をご用意しています。いずれも送信前に確認ダイアログを表示し、チェックするという基本の考え方は共通です。
利用環境に合った種類をご提案しますので、お気軽にお問合せ下さい。

.. _version-outlook:

FlexConfirmMail for Outlook (VSTO版）
--------------------------------------
Windows上のクラシックOutlookでのみ動作するVSTO版（COMアドイン版）のアドインです。
利用できる機能は一部異なりますが、メールサーバーの制限はなく、Microsoft 365、Exchange Online以外でのメールサーバーでもご利用いただけます。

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
