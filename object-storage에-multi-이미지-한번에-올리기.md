
* object storage의 업로드 다운로드는 기본적으로 stream을 사용한다.*

## stream이란?

> A stream is an abstract interface for working with streaming data in Node.js.
>
> Streaming involves breaking a resource that you want to receive over a network down into small chunks, then processing it bit by bit. 

스트림은 배열이나 문자열같은 데이터 컬렉션이다. 엄청 큰 데이터를 다룰 때나, 외부 소스로부터 데이터를 한번에 한 청크(chunk)씩 가져올때 사용된다. 노드의 많은 내장 모듈은 스트림 인터페이스를 구현한 것이다.

우리가 자주 사용하는 request to an HTTP server, response to an HTTP client 을 까보면 안에 stream 을 이용한걸 볼 수 있다.

![strem](https://user-images.githubusercontent.com/31717060/69399367-3d3a2200-0d31-11ea-9b4c-31b344ec7379.png)

[이미지출처](https://github.com/FEDevelopers/tech.description/wiki/Node.js-Stream-당신이-알아야할-모든-것)

## stream을 이용하는 이유는?

만약 server가 용량이 엄청 큰 **big.file**을 client에게 response한다고 가정해봅시다. 

```javascript
const fs = require('fs');
const server = require('http').createServer();

server.on('request', (req, res) => {
  fs.readFile('./big.file', (err, data) => {
    if (err) throw err;
    res.end(data);
  });
});

server.listen(8000);
```

server 가 **big.file**을 자신의 **메모리**에 load를 하겠죠. **전부**를 load를 해야 response에 실어 담을 수 있는데  server 의 **메모리** 상태는 괜찮을까요? 

- 평화롭다가 갑자기 **peak**를 찍는걸 볼 수 있습니다. 이러면 서버가 다른 일을 하지 못합니다.

어떻게 해야할까요?

- 파일을 **분할**해서 읽고 읽자마자 **바로** 보내버립시다.
- HTTP응답 객체는 write stream 이 가능한 객체입니다. 그러므로 big.file 을 읽는 부분을 read stream으로 바꿔서 read stream 과 write stream을 파이프로 이어주면 위 와같은 문제를 해결할 수 있습니다.

```javascript
const fs = require('fs');
const server = require('http').createServer();

server.on('request', (req, res) => {
  const src = fs.createReadStream('./big.file');
  src.pipe(res);
});

server.listen(8000);
```



## 다시 본론으로

### 클라이언트측

사용자가 이미지를 여러개 선택하면 react 는 이미지 file 을 배열에 저장하고 있다가 사용자가 업로드 버튼을 누르면 배열에 저장되어 있던 이미지 file 을 FormData() 형식으로 바꿔준다음 post 요청을 합니다.

```javascript
// 배열에 저장되어 있던 이미지 file 을 FormData() 형식으로 바꿔준다.
const makeFormData = () => {
  const formdata = new FormData();
  let format:string;
  pictures.forEach((element) => {
    if (element.type === 'image/jpeg') {
      format = '.jpg';
    } else if (element.type === 'image/png') {
      format = '.png';
    }
    const nameUuid = uuidv4();
    formdata.append('multi-files', element, nameUuid + format);
  });
  return formdata;
};
```

```javascript
// 이미지를 object storage 에 올리고 url을 return 받는 post 요청
const getImageUrl = async () => {
  const formdata = makeFormData();
  const { data } = await axios.post('http://localhost:3050/upload/getImageUrl', formdata);
  const { objectStorageUrls } = data;
  return objectStorageUrls;
};
```



### 서버측

```javascript
import { getUrl, uploadWorkImage } from '../controllers/upload';
import { multerUpload } from '../middleware/multer';

const router = require('express').Router();

// 요청을 받는다. 중간에 multerUpload라는 middleware를 거친다.
router.post('/getImageUrl', multerUpload, getUrl);
export default router;
```

```javascript
// multerUpload() in /middleware/multer
import multerS3 from 'multer-s3';
import { S3 } from '../middleware/aws';

import multer = require('multer');

const bucket = process.env.OS_BUCKET_NAME;

const multerUpload = multer({
  storage: multerS3({
    s3: S3,
    bucket,
    metadata: (req, file, cb) => {
      cb(null, { fieldName: file.fieldname });
    },
    key: (req, file, cb) => {
      cb(null, file.originalname);
    },
  }),
}).array('multi-files', 10);

export { multerUpload };
```

엥 stream없는데라고 생각할 수 있지만 사실 multer 코드를 살펴보면 `fs.createWriteStream()` 을 볼 수 있다.

```javascript
// node_modlue/multer/storage/disk.js
DiskStorage.prototype._handleFile = function _handleFile (req, file, cb) {
  var that = this
  that.getDestination(req, file, function (err, destination) {
    if (err) return cb(err)
    that.getFilename(req, file, function (err, filename) {
      if (err) return cb(err)
      var finalPath = path.join(destination, filename)
      var outStream = fs.createWriteStream(finalPath)
      file.stream.pipe(outStream)
      outStream.on('error', cb)
      outStream.on('finish', function () {
        cb(null, {
          destination: destination,
          filename: filename,
          path: finalPath,
          size: outStream.bytesWritten
...
```

### 결과 

Ncloud object storage에 잘 올라간다.

<img width="807" alt="스크린샷 2019-11-22 오후 2 03 12" src="https://user-images.githubusercontent.com/31717060/69399409-5f33a480-0d31-11ea-8a90-27530560ab29.png">



