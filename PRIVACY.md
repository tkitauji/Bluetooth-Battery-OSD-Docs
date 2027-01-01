# プライバシーポリシー

最終更新日: 2026年12月6日

Bluetooth Battery OSD（旧名称: DS Battery OSD）は、表示・通知に必要な機器情報をPC内で扱います。バージョン1.5以降は、対応状況の改善を調べるため、機種コード・アプリの版・残量の取得成否・取得できた残量値をMicrosoftへ自動送信します。既定ONで、機器一覧の設定からOFFにできます。設定名と場所は以下を参照してください。初回の選択画面はありません。開発登録・別IDでは実送信しません。

## PC内で使用・保存する情報

- 機器名、識別情報、接続状態、残量、取得できる場合は充電状態を読み、一覧・オーバーレイに表示します。
- 表示位置、機器別の表示・通知設定、言語、文字サイズ、背景、テーマを保存します。機器別設定には識別情報を変換した値を使い、機器名や元の識別情報を設定ファイルへ保存しません。
- ペアリング済みの対応Bluetooth機器から標準の電池情報を読みます。自動ペアリングや機器設定の変更は行いません。
- 有効な場合、機器名と残量をWindows標準通知へ渡します。通知センター等に残る場合があり、表示・音はWindowsの設定に従います。通知のために外部サーバーは使いません。
- 未取得機器の候補は起動中のメモリ内で保持します。候補の表示名や個体IDは外部送信しません。
- 自動送信設定と、重複防止用の機種コード・パッケージ版・結果別の試行済み記録・試行時刻をPC内へ保存します。送信した残量値の履歴は保存しません。

## 取得状況の自動送信（1.5以降）

安全な共有機種コードを特定できる機器が対象です。既存のMicrosoft Store関連基盤を使い、追加の分析SDKや独自の受付サーバーは使用せず、欠けているフレームワークを追加インストールしません。

アプリがイベント名へ渡す項目は、機種コード、実際に起動しているStoreパッケージの4桁バージョン、取得成否、成功時の0〜100%の残量です。未取得は数値なし（NA）とし、0%として扱いません。機種コードは既知の共有表記（例: `INZONE_H9_H7`）か、非固有のメーカー・製品コード（例: `VID_054C_PID_0E53`）です。H9とH7を自動で区別した結果ではありません。

利用者が付けた表示名、ContainerId、MACアドレス、シリアル番号、HIDパス、個体ID、ゲーム情報、生ログ、画面画像はイベント名に含めません。安全な機種コードを得られない機器は送りません。成功はアプリが有効な値を持っていることを示し、値の精度や対応保証を意味しません。

同じ機種・パッケージ版では成功／未取得を各1回、最大2回まで試行します。残量変化、再接続やアプリ再起動では成功を繰り返しません。未取得を試行した後に値が得られた場合は、成功を別に1回試行できます。未取得は対象候補で60秒間値が得られなかった場合です。失敗した送信の再試行や過去の値のまとめ送りはせず、既存試行記録は削除しません。未取得は不具合の確定報告ではなく、有線機器や電源OFF等を含む場合があります。

送信先はMicrosoftです。通信に伴う情報やMicrosoft側の処理は、[Microsoftのプライバシーステートメント](https://privacy.microsoft.com/privacystatement)を参照してください。開発者はStoreの集計を機種・版ごとの改善傾向の確認に使います。同じ利用環境が両結果に含まれ得るため、件数を利用人数、取得成功率、同じ個体が直った証拠として扱いません。API呼出成功はStoreでの受領確認ではありません。

OFFにすると、アプリは新たな送信処理を開始しません。既に処理へ渡した情報の取り消しは行いません。設定の保存に失敗した場合も、その起動中は自動送信を止め、エラーを表示します。再起動後は保存済み設定が適用されるため、設定を確認してください。

## 設定名（1.6.1以降）

1.6.1以降は、歯車→「ベータ機能と改善への協力」→「機器対応の改善に協力」から自動送信をOFFにできます。以前の「残量の取得状況を自動送信」と同じ設定で、OFFの選択を引き継ぎます。Logitechの取得設定も同じサブメニューへ移動し、取得と送信はそれぞれ独立して停止できます。送信内容・既定値・回数上限は変わりません。

## Logitech USB取得（ベータ、1.6以降）

Logitech USB機器の通信方式と残量機能を自動判定するベータ機能です。既定ONで、1.6.0では歯車→「Logitech USB取得（ベータ）」、1.6.1以降では歯車→「ベータ機能と改善への協力」→「Logitech USB取得（ベータ）」から停止できます。情報の取得だけを行い、ペアリングや機器設定を変更しません。取得中は子機の個体情報を端末内で照合し、表示・通知の設定には変換した識別子を使います。個体情報の実値は送信しません。取得成功は残量の物理的な正確さや公式ソフトとの共存を保証するものではありません。

従来の報告とは区別できる専用イベントで、受信機の製品コード、照会先機器の共通機種コード、実行中のパッケージ版、取得成否、取得できた残量、取得方式、短いエラー区分をMicrosoftへ送ります。子機の機種が未確定の場合は未確定とし、受信機のコードを子機の個体IDとして扱いません。エラーは未準備・未対応・個体未確認・不正応答・タイムアウト・アクセス不可・ビジー・通信エラーの区分だけです。生パケット、例外メッセージ、表示名、個体IDは含めません。

同じ受信機機種・照会先機種の組み合わせとパッケージ版につき、Logitech方式の成功と未取得を各1回、最大2回まで追加で試行します。機種未確定の結果は受信機単位の別区分です。残量変化や再起動で繰り返さず、送信失敗も再試行しません。新しい分析SDKや送信サーバーは使用せず、自動送信のOFF設定はこの専用報告にも適用します。

### Logitechの段階取得成功（この計測を含むStore版）

「機器対応の改善に協力」がONの場合、Logitechの段階残量を取得できた共有機種コード、実行中のStoreパッケージ版、段階取得成功の印を、既存のStore基盤でMicrosoftへ送ります。段階値、百分率、受信機コード、機器名、個体情報はこのイベントに含めません。同じインストール環境では共有機種・パッケージ版ごとに最大1回試行し、段階や受信機が変わっても繰り返しません。既存の送信OFF設定が適用され、失敗した送信は再試行しません。

### Logitechの電圧取得成功（この計測を含むStore版）

「機器対応の改善に協力」がONの場合、電圧を取得できた共有機種コード、実行中のStoreパッケージ版、電圧取得成功の印を、既存のStore基盤でMicrosoftへ送ります。電圧、充電状態、受信機コード、機器名、個体情報はこのイベントに含めません。同じインストール環境では共有機種・パッケージ版ごとに最大1回試行し、既存の送信OFF設定が適用されます。失敗した送信は再試行しません。

## Razer USB取得（ベータ、1.7以降）

1.7以降は既知のNaga V2 HyperSpeed／BlackWidow V3 Mini HyperSpeedのUSB経路へ、電池情報だけを問い合わせる独立したベータ取得を追加します。既定ONで、歯車→「ベータ機能と改善への協力」→「Razer USB取得（ベータ）」からOFFにできます。公式ソフトの起動を理由とする一律休止やプロセス一覧の取得は行いません。支障がある場合はRazer取得をOFFにできます。公式ソフトやドライバーの変更・停止は行いません。PC内の設定キーは照会したUSB経路を表す変換値で、受信機の子機個体を識別したものではありません。

「機器対応の改善に協力」がONの場合、Razerの共有製品コード、実際のStoreパッケージ版、取得方式、取得成否、取得できた残量、未準備・未対応・不正応答・タイムアウト・アクセス不可・ビジー・通信エラーの区分を、従来と区別したイベントでMicrosoftへ送ります。機器名、個体識別子、HIDパス、生パケット・ログは含めません。同一の製品コードとパッケージ版で成功／未取得を各1回、最大2回まで追加で試行します。送信失敗を再試行せず、既存の送信OFF設定を適用します。受信機コードは照会した経路の機種を表し、子機個体を特定した結果ではありません。件数を人数・物理精度・成功率として扱いません。追加SDKや独自サーバーは使いません。

## SONiX USB取得（この計測を含むStore版）

「機器対応の改善に協力」がONの場合、対応するUSB受信機の共有コード、実際のStoreパッケージ版、SONiX方式での取得成否、取得できた残量％をMicrosoftへ送ります。共有コードが同じ別方式の受信機と取得結果を区別するために使います。製品記述子、機器名、個体ID、HIDパス、生ログは含めません。同じ共有コードと版で成功・未取得を各1回まで試行します。別の通信で照会を見送ったときは未取得を送りません。既存の送信OFF設定を適用します。

## CompX USB取得（この計測を含むStore版）

「機器対応の改善に協力」がONの場合、CompX受信機の共有USBコード、実際のStoreパッケージ版、取得方式と成否、取得できた残量％をMicrosoftへ送ります。受信のみで取得した場合、アプリの照会後に取得した場合、照会後に有効な値が届かなかった場合を区別します。同じ共有コードと版で各結果の送信を1回まで試行します。機器名、個体ID、HIDパス、生ログ、公式ソフトの起動状況は送信しません。既存の送信OFF設定を適用します。

## 接続方式別の残量取得状況（この計測を含むStore版）

「機器対応の改善に協力」がオンの場合、Bluetooth周辺機器とアプリが識別できる一部のUSB受信機について、接続方式・検出数・残量％を取得できた数をMicrosoftへ送信します。接続が安定したときの集計で、各接続方式につき同じ利用環境とアプリの版で一度まで送信を試みます。機器名、機種コード、個々の残量値や機器を識別する値はこの集計に含めません。「機器対応の改善に協力」をオフにすると送信を停止できます。

## Storeの日次利用状況（この計測を含むStore版）

Microsoft Storeの利用状況の一部として、アプリが稼働したUTC日付、その日にWindowsのスタートアップから起動したか、機器一覧と残量オーバーレイをそれぞれ表示したかを集計し、既存のStore基盤でMicrosoftに送ります。送信する項目は日付と3つの有無だけです。パッケージ版はStoreの集計に含まれます。

この集計はWindowsユーザーごとのStoreアプリの保存領域を単位とし、前日分を翌日の稼働時に最大1回送信します。「機器対応の改善に協力」は上記の機器報告に適用されます。日次利用状況にはアプリ内の切り替え設定はありません。開発者はStore上の集計を、自動起動やオーバーレイの利用状況の把握に使います。

## それ以前のバージョン

1.4の公開版は未取得機種コードのみで、同じ機種・パッケージ版ごとに最大1回試行します。残量値や取得成否を追加した新形式では送りません。1.3以前には機種情報の自動送信はありません。

## お問い合わせ

[GitHub Issues](https://github.com/tkitauji/DS-Battery-OSD/issues)からお問い合わせください。

---

# Privacy Policy

Last updated: December 6, 2026

Bluetooth Battery OSD (formerly DS Battery OSD) uses device information on your PC for its display and notifications. Version 1.5 and later automatically send model codes, the app version, reading outcomes and available battery percentages to Microsoft to research device support. Reporting is ON by default. Turn off **Automatically report battery data** in the device window's gear menu to stop. There is no first-run selection dialog. Development registrations and other package identities do not send live reports.

## Information used and saved on your PC

- Device names, identifiers, connection status, battery levels and available charging status are read for the list and overlay.
- Display position, per-device display and notification settings, language, text size, background and theme are saved locally. Device settings use transformed identifiers; their files do not store device names or original identifiers.
- Standard battery information is read from paired, supported Bluetooth devices. The app does not automatically pair devices or change their settings.
- When enabled, names and battery levels are passed to Windows notifications and may remain in Notification Center. Windows controls banners and sounds. No external server is used for battery notifications.
- Devices without a reading are retained as candidates in memory while the app runs. Candidate display names and individual IDs are not sent externally.
- The reporting setting, model codes, package versions, outcome-specific attempt markers and attempt times are saved locally to prevent duplicates. No history of reported percentages is saved.

## Automatic acquisition reporting (1.5 and later)

Devices for which a safe shared model code can be identified are eligible. The existing Microsoft Store framework is used. No additional analytics SDK or custom reporting server is used. Missing frameworks are not downloaded or installed.

Each event name contains a model code, the four-part version of the actual running Store package, the reading outcome and a 0–100% integer on success. Unavailable uses NA, never zero. Model codes are shared labels such as `INZONE_H9_H7` or nonunique manufacturer/product codes such as `VID_054C_PID_0E53`. The label does not distinguish H9 from H7.

Custom names, ContainerIds, MAC addresses, serial numbers, HID paths, individual device IDs, game information, raw logs and screenshots are excluded. Devices without safe model information are not sent. Success means the app has a valid retained reading, not proof of accuracy or guaranteed compatibility.

Each model/package version has at most one attempt per outcome, at most two in total. Percentage changes, reconnection and restart cannot repeat success. A later successful reading can be reported after an unavailable attempt. Unavailable requires an eligible candidate without a reading for 60 seconds. Failed sends are not retried, historical readings are not queued and existing attempt markers are retained. Unavailable is not proof of a fault and can include wired or powered-off devices.

Microsoft is the recipient. For communications information and Microsoft's processing, see the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement). The developer uses aggregated model/version reports to investigate improvements. One environment may contribute to both outcomes, so counts are not unique users, a population success rate or proof that the same individual device was repaired. An API call succeeding is not confirmation of Store receipt.

Turning reporting OFF prevents new sending work from being admitted by the app. Work already handed off cannot be withdrawn. If saving the setting fails, reporting stops for that session and an error is shown. Previously saved settings apply after restarting, so please check the setting then.

## Setting names in version 1.6.1 and later

In version 1.6.1 and later, turn off **Help improve device support** under gear → **Beta features and feedback** to stop automatic reporting. This is the same setting previously named **Automatically report battery data**; existing OFF choices are preserved. The Logitech acquisition setting also moves into this submenu. Acquisition and reporting can be disabled independently. Reported fields, defaults and attempt limits are unchanged.

## Logitech USB acquisition (beta, version 1.6 and later)

This beta automatically checks the communication protocol and battery capabilities of Logitech USB devices. It is ON by default and can be stopped under **Logitech USB battery (beta)** in the gear menu; version 1.6.1 and later place it under **Beta features and feedback**. It only reads information and does not change pairing or device settings. Per-unit information is compared locally during acquisition; display and notification preferences use transformed identifiers. Per-unit values are not sent. A successful reading does not guarantee physical accuracy or coexistence with official software.

A separate Logitech event sends receiver product codes, shared model codes for the queried device, the running package version, the outcome, an available battery percentage, the acquisition method and a short error category to Microsoft. Unknown child models remain unknown; a receiver code is not treated as a child unit ID. Error categories are not-ready, unsupported, identity-unconfirmed, invalid-response, timeout, access-denied, busy and transport-error. Raw packets, exception messages, display names and individual IDs are excluded.

For each receiver/device model-code pair and package version, the Logitech method has at most one success attempt and one unavailable attempt, two additional attempts in total. Unknown models form a separate receiver-level group. Percentage changes and restart do not repeat reports; failed sends are not retried. No new analytics SDK or reporting server is used. The existing **Automatically report battery data** OFF setting also applies to these method-specific reports.

### Logitech battery stage success (Store releases that include this measurement)

When **Help improve device support** is ON, a successful Logitech battery stage reading sends the shared model code, the running Store package version and a stage-success marker to Microsoft through the existing Store framework. The event contains no stage value, percentage, receiver code, device name or unit information. Each installation attempts this event at most once per shared model and package version, across stage and receiver changes. The existing reporting opt-out applies. Failed sends are never retried.

### Logitech battery voltage success (Store releases that include this measurement)

When **Help improve device support** is ON, a successful voltage reading sends the shared model code, the running Store package version and a voltage-success marker to Microsoft through the existing Store framework. The event contains no voltage, charging state, receiver code, device name or unit information. Each installation attempts the event at most once per shared model and package version. The existing reporting opt-out applies. Failed sends are never retried.

## Razer USB beta (version 1.7 and later)

Version 1.7 adds an independent battery-only USB beta for known Naga V2 HyperSpeed and BlackWidow V3 Mini HyperSpeed profiles. It defaults ON and can be disabled under gear → Beta features and feedback → Razer USB battery (beta). Official software running does not suppress acquisition; no process list is inspected. If problems occur, turn off Razer acquisition. Official software and drivers are never stopped or reconfigured. Local settings use a transformed key for the queried USB endpoint, not a verified receiver child identity.

When Help improve device support is ON, a separate Razer event sends the shared product code, actual Store package version, method, outcome, available battery percentage and a finite category (not-ready, unsupported, invalid-response, timeout, access-denied, busy or transport-error) to Microsoft. No names, individual identifiers, HID paths, raw packets or logs are included. Each product/package version has at most one success and one unavailable attempt, two additional attempts total, without retries. The existing reporting opt-out applies. Receiver codes identify the queried model/route rather than a verified child unit. Counts are not people, physical accuracy or population success rates. No additional SDK or custom server is used.

## SONiX USB acquisition (Store releases that include this measurement)

When **Help improve device support** is on, SONiX battery reports send the shared USB receiver code, running Store package version, SONiX acquisition result, and available battery percentage to Microsoft. This distinguishes the acquisition method for receivers that share the same USB code. Reports omit product descriptors, device names, individual IDs, HID paths, and raw logs. Each code and version allows one success attempt and one unavailable attempt. Deferring a request due to other traffic does not report an unavailable result. The existing reporting opt-out applies.

## CompX USB acquisition (Store releases that include this measurement)

When **Help improve device support** is on, CompX reports send the shared USB receiver code, running Store package version, acquisition method and outcome, and available battery percentage to Microsoft. Reports distinguish readings received without a local request, readings received after the app issued a request, and requests with no valid reading. Each shared code and version permits one attempt for each outcome. Reports omit device names, individual IDs, HID paths, raw logs, and vendor software activity. The existing reporting opt-out applies.

## Battery percentage coverage by connection (Store releases that include this measurement)

When Help improve device support is on, the app sends Microsoft the connection type, detected count, and count with a battery percentage for Bluetooth peripherals and some USB receivers the app can identify. The counts are sampled after the connections stabilize. The app tries to send at most one snapshot per connection type, installation and app version. The snapshot contains no device names, model codes, individual battery values or device identifiers. Turn off Help improve device support to stop these reports.

## Daily Store usage (Store releases that include this measurement)

We use the existing Microsoft Store reporting service to send Microsoft the UTC date the app ran and whether Windows started it at sign-in, the device list was shown, and the battery overlay was shown that day. The event contains only the date and three yes/no flags. Store reports include the package version.

The app attempts to report the previous UTC day at most once per Windows user and Store app data environment when the app is running the next day. **Help improve device support** applies to the device reports above. The app has no separate switch for daily usage reporting. We use Store aggregates to understand startup and overlay usage.

## Earlier versions

Published 1.4 reports only unavailable model codes, at most once per model/package version, without the expanded outcome/percentage format. Version 1.3 and earlier have no automatic model reports.

## Contact

Please contact us through [GitHub Issues](https://github.com/tkitauji/DS-Battery-OSD/issues).
