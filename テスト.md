このドキュメントは開発者が対象です。

1. composerで以下パッケージをインストール。
    - `$ composer req phpunit/phpunit --dev`
    - `$ composer req symfony/phpunit-bridge --dev`
1. composer.jsonのautoload-devでテスト対象を定義
1. phpunit.xml.distを作成

ref. 

- [PHPUnit Manual](https://phpunit.readthedocs.io/en/9.5/)

## SqsClientをMockする方法

- [Handlers and middleware in the AWS SDK for PHP Version 3](https://docs.aws.amazon.com/sdk-for-php/v3/developer-guide/guide_handlers-and-middleware.html)  
 
## 匿名クライアント

CircleCIでエラーが発生しました。

> Exception: Error retrieving credentials from the instance profile metadata service. 
 
下記のを参考にSqsClient作成時に`'credentials' => false`を渡して匿名クライアントにすることで解消しました。

- [AWS SDK for PHP を Mock する \#php](https://su-kun1899.hatenablog.com/entry/2022/03/11/090000)
- [Creating anonymous clients](https://docs.aws.amazon.com/sdk-for-php/v3/developer-guide/guide_credentials_anonymous.html)