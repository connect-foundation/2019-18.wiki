https://github.com/connect-foundation/2019-18/pull/50

### env 파일을 작성했습니다. 추가적으로 더 감춰야할 정보가 있는지 궁금합니다.

아래 링크를 살펴보시면 좋을것 같습니다.
[github/gitignore:Node.gitignore@`master`](https://github.com/github/gitignore/blob/master/Node.gitignore)

- *.log
- typings/
- node_modules/
- .env

### 파일구조를 /route, /controller, /service, /model 식으로 만들었습니다. 장점은 코드의 depth가 얇고 왠지 친숙(MVC)합니다. 단점은 기능과 관련된 코드가 한 곳에 있지 않아 파악하기 힘들고 현재 코드가 controller, service, model 에 맞게 잘 나눴는지 의문이 듭니다.

개발자 취향에 맞게 취사선택하시면 될 것 같습니다. 재사용을 어떻게 할 것인가에 대한 관점에 따라 다를 것 같습니다.
참고로 [MS](https://github.com/Microsoft/TypeScript-Node-Starter/blob/master/src/controllers/user.ts)에서는 controller와 service를 합쳐 놓았네요

- 팀원들끼리 정한대로 진행하면 될듯

### npm 과 yarn으로 뭐가 더 좋은지 투닥투닥합니다. (저는 npm파 입니다.) 리뷰어님의 개인적인 의견을 듣고 싶습니다.

현재 npm과 yarn은 버전업되면서 점차적으로 보안, 성능, 안정성 측면에서 차이가 별로 없고 기능상 약간의 차이가 있는데요. 한번 공부해보시면 좋을 것 같습니다.
현재 이 프로젝트는 monorepo 구조로 진행하실 것 같은데요. `yarn workspaces`이나 `lerna`를 사용하셔야 할 것 같습니다.

- mono-repo: 소스를 컨트롤 하는 패턴중 하나이다. 모든 소스가 한 repo에 있다.
- multi-repo: 소스를 컨트롤 하는 패턴중 하나이다. 소스가 여러개의 repo에 나눠져있다.

### 기본 내장모듈에 대해 공부해보시면 좋을 것 같습니다.

- path모듈은 노드 기본 내장모듈이므로 따로 다운로드하지 않아도 될 것 같습니다.

### dependencies와 devDependencies의 차이를 공부하시면 좋을 것 같습니다.

- save vs save-dev
- npm insatll --save-dev vs npm insatll --save
- npm i -D vs npm i -S
- runtime ex) react, redux, express, Axios
- dev ex) nodemon, bable, eslint, test Framework

### ES6 모듈로 통일하시면 좋을 것 같습니다.

Examples of **incorrect** code for this rule:

```javascript
var foo = require('foo');
const foo = require('foo');
let foo = require('foo');
```

Examples of **correct** code for this rule:

```javascript
import foo = require('foo');
require('foo');
import foo from 'foo';
import express, { NextFunction, Request, Response } from 'express';
```

### 저는 개인적으로 사용하지 않는 파라미터는 prefix로 _를 붙이고 있습니다.

```javascript
app.use((err: any, req: Request, res: Response, _next: NextFunction) => {
  res.locals.message = err.message;
  res.locals.error = req.app.get('env') === 'development' ? err : {};

  res.status(err.status || 500);
  res.json('error');
});
```

https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-0.html#example-18

### global isNaN대신 Number.isNaN을 사용하는 것이 좋을 것 같습니다.

> Why? The global `isNaN` coerces non-numbers to numbers, returning true for anything that coerces to NaN. If this behavior is desired, make it explicit.

https://github.com/airbnb/javascript#standard-library--isnan

### 상수의 경우 uppercase를 주로 사용합니다.

```javascript
const SALT = 10;
```

