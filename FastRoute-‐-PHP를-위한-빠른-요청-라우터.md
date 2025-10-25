이 라이브러리는 정규 표현식 기반 라우터의 구현을 제공합니다.
이 문서는 FastRoute 문서를 한글로 번역한 것입니다.

## 설치

Composer로 설치하는 경우 아래와 같이 입력합니다.

```bash
composer require nikic/fast-route
```

PHP 8.1 이상이 필요합니다.

## 사용법

기본적인 사용 예는 다음과 같습니다.

```php
<?php

require '/path/to/vendor/autoload.php';

$dispatcher = FastRoute\simpleDispatcher(function(FastRoute\ConfigureRoutes $r) {
    $r->addRoute('GET', '/users', 'get_all_users_handler');
    // {id} must be a number (\d+)
    $r->addRoute('GET', '/user/{id:\d+}', 'get_user_handler');
    // The /{title} suffix is optional
    $r->addRoute('GET', '/articles/{id:\d+}[/{title}]', 'get_article_handler');
});

// Fetch method and URI from somewhere
$httpMethod = $_SERVER['REQUEST_METHOD'];
$uri = $_SERVER['REQUEST_URI'];

// Strip query string (?foo=bar) and decode URI
if (false !== $pos = strpos($uri, '?')) {
    $uri = substr($uri, 0, $pos);
}
$uri = rawurldecode($uri);

$routeInfo = $dispatcher->dispatch($httpMethod, $uri);
switch ($routeInfo[0]) {
    case FastRoute\Dispatcher::NOT_FOUND:
        // ... 404 Not Found
        break;
    case FastRoute\Dispatcher::METHOD_NOT_ALLOWED:
        $allowedMethods = $routeInfo[1];
        // ... 405 Method Not Allowed
        break;
    case FastRoute\Dispatcher::FOUND:
        $handler = $routeInfo[1];
        $vars = $routeInfo[2];
        // ... call $handler with $vars
        break;
}
```

### 경로 정의

라우트는 `FastRoute\simpleDispatcher()` 함수를 호출하여 정의되며, 이 함수는 `FastRoute\ConfigureRoutes` 인스턴스를 인수로 받는 콜러블을 받습니다.

라우트는 수집 인스턴스에서 `addRoute()`를 호출하여 추가합니다.
```php
$r->addRoute($method, $routePattern, $handler);
```

`$method`는 특정 라우트와 일치하는 HTTP 메서드 문자열입니다.
```php
// 여러 개의 경로
$r->addRoute('GET', '/test', 'handler');
$r->addRoute('POST', '/test', 'handler');
```

여러 개의 유효한 메서드를 지정하는 경우 배열을 사용합니다.
```php
// 여러 개의 경로
$r->addRoute('GET', '/test', 'handler');
$r->addRoute('POST', '/test', 'handler');
// 하나의 경로로 동일하게 지정할 수 있습니다
$r->addRoute(['GET', 'POST'], '/test', 'handler');
```

기본적으로 `$routePattern`은 정규 표현식 `[^/]+`과 일치하고 `{foo}` 구문을 사용하여 이름이 `foo`인 자리 표시자를 지정합니다.

자리 표시자가 일치하는 패턴을 임의로 조정하려면 `{bar:[0-9]+}`과 같이 정규식을 사용하여 사용자 지정 패턴을 정의할 수 있습니다.

아래는 몇 가지 예시입니다.
```php
// 경로는 /do/72 와 일치하지만, /do/apple 은 아닙니다.
$r->addRoute('GET', '/do/{id:\d+}', 'handler');

// 경로는 /do/asis 와 일치하지만, /do/as/is 는 아닙니다.
$r->addRoute('GET', '/do/{name}', 'handler');

// 경로는 /do/as/is 에도 일치합니다.
$r->addRoute('GET', '/user/{name:.+}', 'handler');
```

라우트의 사용자 정의 패턴은 캡처 그룹으로 패턴 매칭 결과를 받아오는 기능이 존재하지 않습니다. 예를 들어 {lang:(en|de)}는 소괄호가 캡처 그룹이므로 유효한 자리표시자가 될 수 없습니다.

위의 경우 캡처 그룹이 존재하지 않는 `{lang:en|de}`, 혹은 `{lang:(?:en|de)}`를 사용해야 정상적으로 동작합니다.

또한 `[...]`로 묶인 경로 부분은 선택적 요소로 간주됩니다. 따라서 `/as[is]`는 `/as`와 `/asis` 모두에 일치합니다. 선택적 요소는 경로 중간이 아닌 마지막 위치에서만 지원됩니다.

```php
// 라우트 경로 설정
$r->addRoute('GET', '/user/{id:\d+}', 'handler');
$r->addRoute('GET', '/user/{id:\d+}/{name}', 'handler');
// 아래 경로는 상단 두 줄의 경로 설정과 동일하게 동작합니다.
$r->addRoute('GET', '/user/{id:\d+}[/{name}]', 'handler');

// 여러 개로 감싸진 선택적 요소도 문제없이 동작합니다.
$r->addRoute('GET', '/user[/{id:\d+}[/{name}]]', 'handler');

// 아래 경로는 선택적 요소가 마지막에 위치하지 않으므로 올바르지 않습니다.
$r->addRoute('GET', '/user[/{id:\d+}]/{name}', 'handler');
```

매개 `$handler`변수는 반드시 콜백일 필요는 없으며, 컨트롤러 클래스 이름이나 경로와 연결하려는 다른 종류의 데이터일 수도 있습니다. FastRoute는 URI에 해당하는 핸들러만 알려주며, 이를 어떻게 해석할지는 사용자에게 달려 있습니다.

#### 일반적인 요청 방법에 대한 단축키 방법

`GET`, `POST`, `PUT`, `PATCH`, `DELETE`및 요청 메서드 의 경우 `HEAD`단축 메서드를 사용할 수 있습니다.

```html
$r->get('/get-route', 'get_handler');
$r->post('/post-route', 'post_handler');
```

위 경로는 다음과 같습니다.

```html
$r->addRoute('GET', '/get-route', 'get_handler');
$r->addRoute('POST', '/post-route', 'post_handler');
```

#### 경로 그룹

그룹 내에서 경로를 지정할 수 있습니다. 그룹 내에 정의된 모든 경로는 공통 접두사를 갖습니다.

예를 들어, 경로를 다음과 같이 정의합니다.

```php
$r->addGroup('/admin', function (FastRoute\ConfigureRoutes $r) {
    $r->addRoute('GET', '/do-it', 'handler');
    $r->addRoute('GET', '/do-other', 'handler');
    $r->addRoute('GET', '/do-else', 'handler');
});
```

다음과 같은 결과가 나옵니다.

```php
$r->addRoute('GET', '/admin/do-it', 'handler');
$r->addRoute('GET', '/admin/do-other', 'handler');
$r->addRoute('GET', '/admin/do-else', 'handler');
```

그룹 내부에 하위 그룹을 중첩할 수도 있으며, 이 경우 최종적으로 모든 중첩된 그룹의 접두사가 경로에 결합됩니다.

### 캐싱

`simpleDispatcher`경로 정의를 위해 콜백을 허용하는 이유는 원활한 캐싱을 가능하게 하기 위함입니다. `simpleDispatcher`대신 `cachedDispatcher`를 사용하면 생성된 라우팅 데이터를 캐싱하고 캐시된 정보로 디스패처를 구성할 수 있습니다.

```php
<?php

$dispatcher = FastRoute\cachedDispatcher(function(FastRoute\ConfigureRoutes $r) {
    $r->addRoute('GET', '/user/{name}/{id:[0-9]+}', 'handler0');
    $r->addRoute('GET', '/user/{id:[0-9]+}', 'handler1');
    $r->addRoute('GET', '/user/{name}', 'handler2');
}, [
    'cacheKey' => __DIR__ . '/route.cache', /* required */
    // 'cacheFile' => __DIR__ . '/route.cache', /* will still work for v1 compatibility */
    'cacheDisabled' => IS_DEBUG_ENABLED,     /* optional, enabled by default */
    'cacheDriver' => FastRoute\Cache\FileCache::class, /* optional, class name or instance of the cache driver - defaults to file cache */
]);
```

함수의 두 번째 매개변수는 옵션 배열로, 캐싱에 파일을 사용하는 경우에 파일 위치를 저장하는 캐시 키, 캐싱 드라이버 등을 지정하는 데 사용할 수 있습니다.

### URI 전송

생성된 디스패처의 `dispatch()` 메서드를 호출하여 URI를 디스패치합니다. 이 메서드는 HTTP 메서드와 URI를 받습니다. 이 두 가지 정보를 가져오고 적절하게 정규화하는 일은 이제 여러분의 몫입니다. 이 라이브러리는 PHP 웹 SAPI에 종속되지 않습니다.

이 `dispatch()`메서드는 첫 번째 요소에 상태 코드가 포함된 배열을 반환합니다. 이 배열은 `Dispatcher::NOT_FOUND`, `Dispatcher::METHOD_NOT_ALLOWED`, `Dispatcher::FOUND` 중 하나입니다. 

메서드를 찾을 수 없는 `NOT_FOUND` 상태인 경우, 두 번째 요소에는 아무것도 존재하지 않음을 의미하는 `null`이 있습니다.

메서드가 허용되지 않는 `METHOD_NOT_ALLOWED` 상태인 경우, 두 번째 요소에는 제공된 URI에 허용되는 HTTP 메서드 목록이 배열으로 포함됩니다.
```
[FastRoute\Dispatcher::METHOD_NOT_ALLOWED, ['GET', 'POST']]
```

> **참고:** HTTP 사양에 따르면 `405 Method Not Allowed` 응답에는 요청된 리소스에 대해 사용 가능한 메서드를 상세히 설명하는 `Allow:` 헤더가 포함되어야 합니다. FastRoute를 사용하는 애플리케이션은 405 응답을 전달할 때 이 헤더를 추가하기 위해 두 번째 배열 요소를 사용해야 합니다.

발견된 `FOUND` 상태인 경우, 두 번째 요소는 경로와 연관된 핸들러이며, 세 번째 요소는 플레이스홀더 이름을 키로 가진 값의 배열입니다.
```php
/* GET /user/nikic/42 에 대응되는 결과입니다.
 * $r->addRoute(
 *    'GET', '/user/{name}/{id:[0-9]+}', 'handler'
 * );
 */
[
    FastRoute\Dispatcher::FOUND, 
    'handler', 
    ['name' => 'nikic', 'id' => '42']
]
```

### 경로 파서 및 디스패처

라우팅 프로세스는 경로 파서, 데이터 생성기, 디스패처라는 세 가지 구성 요소를 사용합니다. 세 가지 구성 요소는 다음 인터페이스를 따릅니다.

```php
<?php

namespace FastRoute;

interface RouteParser {
    public function parse($route);
}

interface DataGenerator {
    public function addRoute($httpMethod, $routeData, $handler);
    public function getData();
}

interface Dispatcher {
    const NOT_FOUND = 0, FOUND = 1, METHOD_NOT_ALLOWED = 2;

    public function dispatch($httpMethod, $uri);
}
```

경로 파서는 경로 패턴 문자열을 받아 경로 정보 배열로 변환합니다. 각 경로 정보는 다시 각 부분을 구성하는 배열입니다. 이 구조는 다음 예를 통해 가장 잘 이해할 수 있습니다.

```php
// /user/{id:\d+}[/{name}] 는 아래 배열로 변환됩니다.
[
    [
        '/user/',
        ['id', '\d+'],
    ],
    [
        '/user/',
        ['id', '\d+'],
        '/',
        ['name', '[^/]+'],
    ],
]
```

이 배열은 데이터 생성기의  `addRoute()`메서드에 전달됩니다. 모든 경로가 추가되면 `getData()`생성기의 메서드가 호출되어 디스패처에 필요한 모든 라우팅 데이터를 반환합니다. 이 데이터의 형식은 별도로 지정되지 않으며, 해당 디스패처와 밀접하게 결합되어 있습니다.

디스패처는 `dispatch()` 생성자를 통해 라우팅 데이터를 받고, 우리에게 익숙한 메서드를 제공합니다.

경로 파서는 다른 패턴 구문을 사용하기 위해 사용자가 임의로 덮어쓸 수 있지만, 데이터 생성기와 디스패처는 항상 쌍으로 변경해야 합니다. 데이터 생성기의 출력은 디스패처의 입력과 밀접하게 결합되어 있기 때문입니다. 생성기와 디스패처가 분리된 이유는 캐싱을 사용할 때 데이터 생성기만 필요하기 때문입니다.

위에서 언급한 `simpleDispatcher` 또는 `cachedDispatcher` 함수를 사용할 때 오버라이드는 options 배열을 통해 이루어집니다:

```html
<?php

$dispatcher = FastRoute\simpleDispatcher(function(FastRoute\ConfigureRoutes $r) {
    /* ... */
}, [
    'routeParser' => 'FastRoute\\RouteParser\\Std',
    'dataGenerator' => 'FastRoute\\DataGenerator\\MarkBased',
    'dispatcher' => 'FastRoute\\Dispatcher\\MarkBased',
]);
```

위의 옵션 배열은 기본값에 해당합니다. `MarkBased`를 `GroupCountBased`로 대체하면 다른 디스패치 전략으로 전환할 수 있습니다.

### HEAD 요청에 대한 참고

HTTP 사양에서는 서버가 [GET 및 HEAD 메서드를 모두 지원](http://www.w3.org/Protocols/rfc2616/rfc2616-sec5.html#sec5.1.1 "RFC 2616 섹션 5.1.1") 해야 합니다 .

> GET 및 HEAD 메서드는 모든 범용 서버에서 지원되어야 합니다.

사용자가 각 리소스에 대해 HEAD 경로를 수동으로 등록해야 하는 번거로움을 피하기 위해, 주어진 리소스에 대해 사용 가능한 GET 경로를 매칭하는 방식으로 대체합니다. PHP 웹 SAPI는 HEAD 응답에서 엔티티 본문을 투명하게 제거하므로, 이러한 동작은 대다수 사용자에게 영향을 미치지 않습니다.

그러나 사용자 지정 서버와 같은 웹 SAPI 환경 외부에서 FastRoute를 사용하는 구현자는 HEAD 요청에 대한 응답으로 생성된 엔티티 본문을 전송해서는 안 됩니다. SAPI 사용자가 아닌 경우, 이는 _사용자의 책임_ 입니다 . FastRoute는 이러한 경우 HTTP 통신을 방해하는 것을 방지할 권한이 없습니다.

마지막으로, 애플리케이션은 이 동작을 완전히 우회하기 위해 주어진 리소스에 대한 자체 HEAD 메서드 경로를 항상 지정할 수 있습니다.

### 크레딧

[이 라이브러리는 Levi Morrison](https://github.com/morrisonlevi) 이 Aerys 서버에 구현한 라우터를 기반으로 합니다 .

[Daniel Lowrey](https://github.com/rdlowrey) 는 수많은 테스트와 HTTP 규정 준수 고려 사항을 제공했습니다 .