# 発行する際の挙動について
## TableがProjectにあって、発行先にない場合
* create tableが実行される。

## TableがProjectと発行先の両方にある場合
* 定義に差分がなければ、何もしない。
* 定義に差分がある場合は、alter tableが実行される。
* ただしデータが存在し、かつNotNull制約があるColumnを追加しようとした場合は、RAISERRORが呼び出される。

## TableがProjectになくて、発行先にある場合
* drop tableが実行される。
* ただしデータが存在する場合は、RAISERRORが呼び出される。