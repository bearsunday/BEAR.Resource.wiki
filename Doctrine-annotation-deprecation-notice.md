## Deprecation

doctrine annotationは[公式ページ](https://www.doctrine-project.org/projects/doctrine-annotations/en/stable/index.html#deprecation-notice)においてdoctrine annotationがdeprecateになりメンテナンスのみを行うことを告知しています。

> PHP 8 introduced [attributes](https://www.php.net/manual/en/language.attributes.overview.php), which are a native replacement for annotations. As such, this library is considered feature complete, and should receive exclusively bugfixes and security fixes.

BEAR.Resourceアプリケーションでもアトリビュートの利用を推奨しますが、**後方互換性確保のため引き続きアノテーションはサポートされます**。

BEAR.Resourceを利用するアプリケーションは引き続き`Doctrine\Common\Annotations\Reader`インターフェイスに対して、PHP8アトリビュート、Doctrineアノテーション双方の読み込みが可能な[DualReader](https://github.com/koriym/Koriym.Attributes)がインジェクトされます。

## アノテーション

アトリビュートとアノテーション双方を利用にするライブラリの場合、アノテーションの読み込みはアノテーションリーダーを注入して利用するのではなく、Ray.Aopのリフレクションを使って行ってください。

```php
Ray\Aop\ReflcetionClass::getAnnotations()
Ray\Aop\ReflcetionClass::getAnnotation()
Ray\Aop\ReflcetionMethod::getAnnotations()
Ray\Aop\ReflcetionMethod::getAnnotation()

```