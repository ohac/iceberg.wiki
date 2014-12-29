Uploadの例(ファイルaをトリップキーaでアップロード)

    $ curl -F file=@a -F tripkey=a http://localhost:4567/api/v1/upload
    {\
    "digest":"3f786850e387550fdab836ed7e6dc881de23001b",\
    "encdigest":"5618577aa4e6dc87931719ea26afbd7e886cb4e2",\
    "tripcode":"hvfkN.qlp.zh"}

* digest: 暗号化前のSHA-1
* encdigest: 暗号化後のSHA-1
* tripcode: トリップタグ(オプション)
