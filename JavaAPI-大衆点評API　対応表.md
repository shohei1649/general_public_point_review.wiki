##APIの実行フロー

![API実行フロー](/Users/shohei.yamamoto/Desktop/plantuml-data/api_flow.svg)


##確認内容

###1. JavaAPIへの値のマッピング(パラメータ名、対応方法)が正しいかどうか？
###2. 大衆点評の注文APIの中でJavaAPI側で使用していないパラメータの中にデータベースに残す必要のあるパラメータが存在するかどうか？


##大衆点評の注文APIのパラメータ一覧(dianping.order.occupy)

###◯：該当、ー：該当しない、△：直接は該当しないが使用、×：必須でない


|No|param\_name|required|comment(eng)|java\_mapping|note|check
---|---|---|---|---|---|---|
|1|contact\_info.name|◯|Contact name|◯|予約者氏名||
|2|contact\_info.phone|◯|contact number|◯|予約者電話番号||
|3|contact\_info.email|◯|E\-mail address|◯|予約者のemail address||
|4|contact\_info.pickupAddress|◯|Pick\-up address|ー|不明。例が新美大(New American and)||
|5|contact\_info.hotelAddressEn|◯|Hotel address|ー|ホテル住所||
|6|contact\_info.mail address|◯|Mailing address|ー|例が上海新美大(Shanghai New American and)になっていたがホントにメールアドレス？||
|7|contact\_info.mailZipCode||Zip Code|ー|ZIPコード||
|8|contact\_info.startDate|◯|Departure Date|△|予約滞在時間算出に使用||
|9|contact\_info.endDate||End Date|△|予約滞在時間算出に使用||
|10|data.orderId|◯|New orders for big US ID|◯|注文ID||
|11|data.order price|◯|Total order|ー|注文価格||
|12|data.productId|◯|New American and product ID|ー|製品ID。使い道が不明||
|13|data.otaPid|◯|Supplier Product ID|◯|対応パラメータが合っているかどうか||
|14|data.otaPackageId|◯|Supplier Package ID|◯|対応パラメータが合ってるかどうか||
|15|data.contact info|◯|contact information|ー|構造体||
|16|data.orderItems|◯|Orders Child|ー|構造体||
|17|data.passengerInfos||People travel information|ー|構造体||
|18|data.wifiInfo|Wi\-Fi 必 传|Wi\-Fi 信息|ー|構造体||
|19|data.flightInfo|Wine machine will pass|flight information|ー|フライト情報。例がないため値不明。使い道があるかどうか？||
|20|data.hotelInfo|Wine machine will pass|hotel info|ー|ホテル情報。例がないため、値不明。使い道あるかどうか？||
|21|data.VisaInfo|Visa will pass|Visa information|ー|構造体||
|22|data.reserveConsumeTime||Food / recreational use of time|◯|予約日時？例が載っていないがフォーマットが"yyyy/MM/dd: hh:mm:ss"で来るのかどうか||
|23|data.remark||Remark|◯|意見||
|24|data.Cartype|The car will pass|Models|ー|車種。使い道あるかどうか？||
|25|OrderItem.orderId|◯|New orders for big US ID|◯|注文ID。data.orderIdとどう違うのか？||
|26|OrderItem.skuId|◯|New American and SKUID|ー|在庫ID。使い道あるかどうか？||
|27|OrderItem.otaSkuId|◯|Supplier SKUID|ー|サプライヤー在庫ID。使い道あるかどうか？||
|28|OrderItem.saleType|◯|Type of sale|ー|人物属性(大人、子供、幼児、老人)。||
|29|OrderItem.quantity|◯|quantity|ー|数量||
|30|OrderItem.skuPrice|◯|sku 单价|ー|在庫価格？||
|31|PassengerInfo.saleType|◯|Type of sale|ー|セールタイプ。OrderItem.saleTypeとどう違うのか。||
|32|PassengerInfo.name|◯|Play Name|◯|利用者氏名||
|33|PassengerInfo.firstName|◯|Names play|◯|姓||
|34|PassengerInfo.secondName|◯|Play man surnamed|◯|名||
|35|PassengerInfo.firstEnName|◯|Play Personal Name|◯|姓の別読み？游玩人名拼音||
|36|PassengerInfo.secondEnName|◯|Play man surnamed Pinyin|◯|名の別読み？游玩人姓拼音||
|37|PassengerInfo.idCardNumber||ID card|ー|カード番号。使い道あるかどうか？||
|38|PassengerInfo.passportNumber|◯|passport|ー|パスポート番号。使い道があるかどうか？||
|39|PassengerInfo.hkPassportNumber||Permit|ー|香港のパスポート番号？||
|40|PassengerInfo.twPassportNumber||Taiwan Pass|ー|台湾のパスポート番号？||
|41|RequestParameter.otaId|◯|Vendor ID|ー|ベンダー用のID?||
|42|RequestParameter.data|◯|Request data|ー|構造体||
|43|RequestParameter.sign|◯|Encryption field|ー|認証用||
|44|RequestParameter.agentId||Redundancy field|ー|otaIdの冗長値||
|45|ReturnParameter.code|◯|Return code|ー|返り値コード。新API内で生成||
|46|ReturnParameter.isSuccess|◯|Placeholder success|ー|成功の有無。新API内で生成||
|47|ReturnParameter.msg|◯|Tips|ー|返却メッセージ。ここの文言はどうするか？||
|48|ReturnParameter.otaOrderId|◯|Suppliers order ID|ー|サプライヤーの注文ID。何を返すべきか？||
|49|ReturnParameter.orderId||New orders for big US ID|ー|注文ID。リクエストパラメータのdata.orderIdの値をそのまま代入で良いか？||
|50|ReturnParameter.otaOrderStatus|◯|Order Status|ー|注文ステータス。Order Enumlationの表を参照する||
|51|Visinfao.getAddress|Wi\-Fi 必 传|Wi\-Fi 取 件 地址|ー|wifiの受信先IPアドレス？使い道あるかどうか？||
|52|Visinfao.returnAddress|Wi\-Fi 必 传|Wi\-Fi 还 件 地址|ー|wifiの送信先アドレス？使い道あるかどうか？||
|53|Visinfao.wifiCityName|Wi\-Fi 必 传|Wi\-Fi 城市|ー|wifiの都市名。使い道あるかどうか？||
|54|WifiInfo.visaCountry|Visa will pass|National Visas|ー|VISAの国？使い道あるかどうか？||
|55|WifiInfo.visaType|Visa will pass|Type of Visa|ー|VISAの種類？使い道あるかどうか？||





##JavaAPI


__JAVA\_API=(java\_param\_name,required,comment)__

__OCCUPY\_API=(occupy\_param\_name,required,note)__

|No|java\_param\_name|required|comment|occupy\_param\_name|required|note　　　　　　　　　　　　　　　　　　　　|check|
---|---|---|---|---|---|---|---|
|0|rid|◯|エンドポイントID|ー|ー|新API内で予約 APIに対応する値(rsv_entry)を生成||
|1|sitecd|◯|サイトコード|data.otaPid|◯|マッピングテーブルは必要か？||
|2|shopid|◯|店舗ID|data.otaPackageId|◯|マッピングテーブル必要か？||
|3|rsvdate\_year|◯|利用年月日の年|data.reserveConsumeTime|×|data.reserveConsumeTimeがない時は新API内で生成？||
|4|rsvdate\_month|◯|利用年月日の月|data.reserveConsumeTime|×|data.reserveConsumeTimeがない時は新API内で生成？||
|5|rsvdate\_day|◯|利用年月日の日|data.reserveConsumeTime|×|data.reserveConsumeTimeがない時は新API内で生成？||
|6|rsvtimehour|◯|利用時間の時間|data.reserveConsumeTime|×|data.reserveConsumeTimeがない時は新API内で生成？||
|7|rsvtimemin|◯|利用時間の分|data.reserveConsumeTime|×|data.reserveConsumeTimeがない時は新API内で生成？||
|8|lastname|◯|姓(漢字)|PassengerInfo.lastName|◯|data.passengerInfosがない場合はどうするか||
|9|firstname|◯|名(漢字)|PassengerInfo.firstName|◯|data.passengerInfosがない場合はどうするか||
|10|lastnamekana|◯|姓(カナ)|ー|ー|PassengerInfo.secondEnNameと同じ値を入れるかどうか？data.passengerInfosがない場合はどうするか||
|11|firstnamekana|◯|名(カナ)|ー|ー|PassengerInfo.firstEnNameと同じ値を入れるかどうか？data.passengerInfosがない場合はどうするか||
|12|rsvperson|◯|利用人数|data.passengerInfos|×|data.passengerInfosは必須でないため、ない場合はどうするか？||
|13|telno|◯|連絡先電話番号|ContactInfo.phone|◯|ー||
|14|mailaddress|◯|メールアドレス|ContactInfo.email|◯|contact_info.mail addressはどう取り扱うか？||
|15|extlinkflg|◯|外部連携フラグ|ー|ー|新API内で生成(True)||
|16|rsvstaytime|×|予約滞在時間|ー|ー|contact\_info.endDate-contact\_info.startDateで算出？||
|17|bussingtime\_flg|×|バッシングタイムフラグ|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|18|rsvpersonchild|×|利用人数(子供)|PassengerInfo.saleType,PassengerInfoの数|◯|PassengerInfo.saleが人の世代を表す(大人、子供、赤ちゃん、老人)ためそれを基に算出||
|19|courseid|×|コースID|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|20|courseitemnum|×|コース個数|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|21|courseid1|×|コースID1|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|22|coursenum1|×|コース数1|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|23|courseid2|×|コースID2|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|24|coursenum2|×|コース数2|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|25|demandid|×|要望ID|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|26|rsvwebdemandother|×|その他の要望|data.remark|×|||
|27|addinqanswer1|×|追加の質問答え1|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|28|addinqanswer2|×|追加の質問答え2|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|29|addinqanswer3|×|追加の質問答え3|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|30|rsvwebentmailmaganizeflg|×|メルマガ登録|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|31|rsvwebplanid|×|プランID|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|32|inflowid|×|流入経路ID|||？||
|33|cmniflowid|×|共通流入経路ID|||？||
|34|extsysvid|×|外部連携予約ID|data.orderId|◯|ー||
|35|rsvwebsmokekbn|×|禁煙・喫煙区分|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|36|rsvwebsheetctid|×|席カテゴリーID|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|37|rsvlangcd|×|言語コード|ー|ー|中国語に該当するコードを指定？||
|38|rsvinflowcmpcd|×|流入キャンペーンコード|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|39|extmbrlinksitecd|×|外部会員連携 サイトコード|||？||
|40|extmbrlinkmbrid|×|外部会員連携 会員ID|||？||
|41|rsvextsyscd|×|外部システムコード|||？||
|42|epark\_access\_token|×|EPARK連携アクセストークン|||？||
|43|notnotifyflg|×|非通知フラグ|ー|ー|対応するパラメータが存在しないため、キーを指定しない||
|44|personnolimitflg|×|予約人数非制限フラグ|ー|ー|対応するパラメータが存在しないため、キーを指定しない||



##新API→大衆点評APIレスポンス


|No|Case|code|ota\_order\_status|msg|is\_success|note|
---|---|---|---|---|---|---
|1|正常系|200|102|OK|true||
|2|認証エラー|401?501?|103?203?|Authorazation failure.|false||
|3|値エラー|400|103?203?303?|Invalid param (◯,◯,◯)|false||
|4|サーバー障害|500|103?203?|Server Error.Please connect ebisol.co.jp.|false||








##疑問点・懸念事項
- 定義域情報が載っていない(文字数制限,数値の最小値・最大値,文字列のフォーマット)
- 大衆点評APIのlong型からGoaのInteger型へのコンバートが問題なくできるか
　
- リクエストパラメータのsignの作成に使用するsecurityCodeはどこから取得されるのか。

- 予約APIはJavaAPI以外にebiso-api-go(open_api／reservations)にも存在するが今回の用途では使用しなくていいのか？

- 大衆点評側のレスポンスパラメータで要求されるcodeやOrderStatusの値がエラー時は結構曖昧であるため、設計の際はある程度フィーリングで決めて良いのか
<br>※codeに入れる値が包含関係にあるケースが存在し、その場合、より詳細な方を返すべきか。(例、リクエストパラメータに謝りがある場合、Bad Request(400)を返すべきであるが、その値がProduct IDだった場合、Prodcut Id dose not exist or an error(1001)を返すべきか？また、Parameter is null+\[specific parameters\](1007)なども存在したりする。)








