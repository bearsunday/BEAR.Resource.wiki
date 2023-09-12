## Deprecation

doctrine annotation is [official page](https://www.doctrine-project.org/projects/doctrine-annotations/en/stable/index.html#deprecation-notice) to announce that doctrine annotations have been deprecated and will only be maintained.

> PHP 8 introduced [attributes](https://www.php.net/manual/en/language.attributes.overview.php), which are a native replacement for As such, this library is considered feature complete, and should receive exclusively bugfixes and security fixes.

Resource applications are also encouraged to use attributes, but annotations will continue to be supported for **backward compatibility**.

Resource applications will continue to use the `Doctrine\Common\Annotations\Reader` interface, which can read both PHP8 attributes and Doctrine annotations [DualReader DualReader](https://github.com/koriym/Koriym.Attributes) which can read both PHP8 attributes and Doctrine annotations will be injected against the `interface`.

## Annotations

For libraries that use both attributes and annotations, annotations should not be read by injecting an annotation reader, but by using the Ray.Aop reflection.

```php
Ray\Aop\ReflcetionClass::getAnnotations()
Ray\Aop\ReflcetionClass::getAnnotation()
Ray\Aop\ReflcetionMethod::getAnnotations()
Ray\Aop\ReflcetionMethod::getAnnotation()

```

----
# Japanese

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

