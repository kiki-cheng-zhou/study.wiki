# S3
* とは：simple storage service(s3),でーたを完全に，容量制限なく，データ保存が可能．クラウド時代のオブジェクトストレージ
* ![image](https://cdn-ssl-devio-img.classmethod.jp/wp-content/uploads/2020/11/01-2.png)
* S3glacierはS3より安全性とコスト効率を重視した，あかアーカイブ向けのストレージである
* 用語　　
    * バケット：オブジェクトの保存場所
    * オブジェクト：データの本体．S３に格納されるファイルでURLが寄与される
    * キー：オブジェクトの格納urlパス
    * メタデータ：オブジェクトに付随（ふずい）する属性（ぞくせい）情報
    * リージョン：バケットを配置するAWSのロケーション
* naming schema
    * S3://exampleAWSbucket/logistics/packing-list.pdf
        * バケット:exampleAWSbucket
        * オブジェクトのキー名：logistics/packing-list.pdf
        * prefix（プレフィックス）：logistics
        * オブジェクト名：packing-list.pdf
* 操作　
    * GET　　　　　　　　　　　　　S3かfile　DL
    * PUT　　　　　　　　　　　　S3に対してfile upload
    * LIST　　　　　　　　　　　　S3中のobject一覧をがもらう
    * COPY　　　　　　　　　　　　S3中のobjectのcopy
    * DELETE　　　　　　　　　　　　S3に対してfile delete
    * HEAD　　　　　　　　　　　　 get meta data
    * RESTORE　　　　　　　　　　　　
    * SELECT　　　　　　　　　　　　一部を
* アクセス方法
    * 私(AWS CLI)
        * `aws s3 cp xxxx.mp4 s3://bucketname/`
        * `aws s3api get-object --bucket-name <bucket-name> --key<predfix/file-name>`
* 
# [20:31から](https://www.youtube.com/watch?v=oFG5kMZjKtc)
* 
* 
* 
