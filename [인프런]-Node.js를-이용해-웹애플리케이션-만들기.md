### **NodeJS의 장점**

- 속도가 상당히 빠른편
- event-blocking 등이 적합한 환경에서 매우 높은 성능을 보여줌

### NodeJS 설치 & 실행

- 홈페이지에서 설치 후
- 터미널

```bash
node --version
```

- `node 파일명.js` 로 파일 실행 가능

### 인터넷의 동작 방법

- 1960년대에 인터넷 등장으로, 컴퓨터와 컴퓨터가 서로 연결 가능해짐
- 클라이언트 (요청하는 쪽) - 인터넷 - 서버 (제공하는 쪽)
- 서버 컴퓨터 내의 여러 서버 어플리케이션 중 어떤 엎이 응답할지 어떻게 정하는지 ?
- 포트
    - 예> http://opentutorials.org:80
    - http 를 통해 접속할 때에는 포트 번호 80을 쓰자고 약속했기 때문에 :80 은 생략 가능

    ```jsx
    //web server를 만드는 코드 (출처 : nodejs.org/about/)

    const http = require('http'); //http 라는 이름을 가진 부품을 가져와서 이 코드에서 사용하겠다
    //즉 변수 http 에 모듈 http를 담은 것

    const hostname = '127.0.0.1';
    const port = 3000;

    const server = http.createServer((req, res) => {
      res.statusCode = 200;
      res.setHeader('Content-Type', 'text/plain');
      res.end('Hello World');
    });//http.Server 라는 객체가 return됨

    server.listen(port, hostname, () => {
      console.log(`Hihi Server running at http://${hostname}:${port}/`);
    }); //3000번이라는 port와 이 컴퓨터의 ip를 준 Hostname 을 인자로 넘겨줌. 
    // 즉, port 번호 3000을 listening하고 127.0.0.1로 접속한 유저에 대하여 hello world를 보여줌
    ```

### 모듈

**nodejs 가 이미 마련해둔 웹 서버를 가져다 쓰는 방법이 있다던데.. 어떻게 쓸 수 있을까 ?!?**

[Node.js v14.8.0 Documentation](https://nodejs.org/dist/latest-v12.x/docs/api/http.html#http_http_createserver_options_requestlistener)

위 문서에서 http.createServer 등의 문서 볼 수 있음

위 코드 다시 보기

- 변수 http 에 모듈 http를 담아요
- 변수 server 에 http.createServer 로 만든 http.Server 객체를 담아요
- 변수 server의 메써드 listen을 호출

**모듈 os 사용하기**

```jsx
var o = require('os');
console.log(o.platform());
```

실행 결과 darwin

**npm : Node Package Manager**

바로바로 Node 계의 앱스토어라고 할 수 있다 - 설치, 삭제, 업그레이드, 의존성 관리

**독립적인 앱 설치 실습> uglify-js 설치해보기**

- -g 옵션 붙여서 설치하면, 전역에서 사용가능한 독립적인 프로그램으로 설치됨
- `uglifyjs 파일명.js` 코드의 줄바꿈을 다 없애주어요 → 공간 절약 가능
- -m 옵션 사용하면 변수명을 간단하게 바꾸어줌
- `uglifyjs pretty.js -o uglified.js -m` uglified.js에 압축된 코드를 저장함

**다른 사람이 만든 모듈 가져오기> underscore**

- `npm init` 으로 현재 작업 폴더를 패키지화 하기 → `package.json` 파일이 생성됨
- `npm install underscore --save` 
→ `node_modules/underscore/...` 폴더가 생성됨 
     & `package.json` 파일의 dependencies에 underscore가 포함됨
         앞으로 이 프로그램에 계속하여 underscore가 사용될 것이라는 의미를 내포
- `underscore.js` 파일

    ```jsx
    var _ = require('underscore');
    var arr = [3,6,9,1,12];
    console.log(_.first(arr)); //console.log(arr[0]);
    console.log(_.last(arr)); //console.log(arr[arr.length-1]);
    ```

### 콜백 (Callback)

```jsx
> a = [3,1,2]; function b(v1,v2){return v2-v1}; a.sort(b); console.log(a);
[ 3, 2, 1 ]
undefined
> a = [3,1,2]; function b(v1,v2){return v1-v2}; a.sort(b); console.log(a);
[ 1, 2, 3 ]
undefined
> a = [3,1,2]; function b(v1,v2){return 0}; a.sort(b); console.log(a);
[ 3, 1, 2 ]
undefined
> a = [3,1,2]; function b(v1,v2){console.log('c',v1,v2);return 0}; a.sort(b); console.log(a);
c 1 3
c 2 1
[ 3, 1, 2 ]
undefined
> a = [3,1,2]; a.sort(function(v1,v2){return v2-v1}); console.log(a);
[ 3, 2, 1 ]
undefined
> a = [3,1,2]; a.sort(function(v1,v2){return -v2+v1}); console.log(a);
[ 1, 2, 3 ]
undefined
> function f(callback){callback();};
undefined
> f(function(){console.log('Hello')});
Hello
undefined
```

누군가에 의해 나중에 호출될 함수를 **Callback function** 이라고 함

### 동기(sync)와 비동기(async)

이메일 발송 시스템에서 10,000명에게 메일을 보낼때

동기적 : 1초/명 * 10,000명 = 10,000초가 소요될 동안 다른 작업을 할 수 없음

비동기적: 이메일을 보내는 작업은 백그라운드에서 일어남

**비동기 처리가 nodejs의 가장 특징적인 면**

sync_async.js

```jsx
var fs = require('fs');
//Sync
console.log(1);
var data = fs.readFileSync('data.txt', {encoding:'utf8'});
console.log(data); //위 명령이 실행이 끝난 이후에 실행됨

//Async
console.log(2);
fs.readFile('data.txt',{encoding:'utf8'},function(err, data){
    console.log(3);
    console.log(data);
}) // 백그라운드에서 실행됨
console.log(4);
```

실행결과

```bash
hyesoo:server_side_js hyesoo$ node sync_async.js 
1
Hello sync and async
2
4
3
Hello sync and async
```

### Express

**express 설치**

`npm init` 후 `npm install --save express`

app.js

```jsx
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
    res.send('Hello World!')
}) //사용자가 홈으로 접속했을때의 응답

app.get('/login',function(req,res){
    res.send('Login please');
}) //사용자가 '/login'으로 접속했을때의 응답

app.listen(port, () => {
    console.log(`Example app listening at http://localhost:${port}`)
})
```

`app.get` 

- GET 방식으로 접속한 사용자를 처리함
- Callback 함수는 인자로 req(요청)와 res(응답)를 받아요

`res.send`

- 응답을 주는 함수

**연결성**

JavaScript와 NodeJS의 관계

Module과 npm의 관계

- module : 프로그램에 사용될 수 있는 부품 (예: express, underscore, Jade)
- npm : npm을 이용하여 모듈을 우리의 어플리케이션에 담을 수 있음

Router와 Controller

- Router : 사용자의 요청을 어떤 컨트롤러에 전달해 줄 것인가 연결자의 역할
- Controller : 회원가입, 홈페이지, 에러화면 등을 만들어주는 컨트롤러가 존재

    → 사용자의 요청을 router가 적절한 controller로 보내줌

**정적 파일 서비스**

`app.use(express.static('public'));` 정적인 파일을 public 폴더에 저장하겠다는 의미

`public` 폴더를 만들고, test.jpeg 파일을 넣은 후 , app.js를 다음과 같이 수정

```jsx
const express = require('express');
const app = express();
const port = 3000;

app.use(express.static('public'));  //추가된 부분 

app.get('/', (req, res) => {
    res.send('Hello World!')
})

app.get('/route', function(req, res){
    res.send('Hello Router, <img src="/test.jpeg">')
}) //추가된 부분

app.get('/login',function(req,res){
    res.send('Login please');
})

app.listen(port, () => {
    console.log(`Example app listening at http://localhost:${port}`)
})
```

**웹페이지를 표현하는 방법**

1. 정적으로 한다 : 한번 만들어지면 언제나 같은 모습인 html 파일을 생성한다.
    - public 폴더에 html 파일 만들기

    ```html
    <!--static.html-->
    <!DOCTYPE html>
    <html>
        <head>
            <meta charset="utf-8">
            <title></title>
        </head>
        <body>
            Hello, Static!
        </body>
    </html>
    ```

    - 서버를 켠 후, [localhost:3000/static.html](http://localhost:3000/static.html) 로 접속하면 html 파일이 렌더됨
    - 서버 켜진 상태에서 static 파일 변경하면 새로고침 시 그대로 반영됨
2. 동적으로 한다
    - 다음 코드를 app.js에 추가

    ```jsx
    app.get('/dynamic', function(req, res){
        var lis = '';
        for(var i=0; i<5; i++){
            lis += '<li>coding</li>';
        }
        var time = Date();
        var output = `
        <!DOCTYPE html>
        <html>
            <head>
                <meta charset="utf-8">
                <title></title>
            </head>
            <body>
                Hello, Dynamic!
                <ul>
                    ${lis}
                </ul>
                ${time};
            </body>
        </html>
        `;
        res.send(output);
    })
    ```

    - 서버 켠 상태에서 수정하면 새로고침해도 수정내역 반영되지 않음
    - 수정 후 서버를 끄고 다시 켜야만 수정내역이 반영됨

**Express, 템플릿 엔진 소개**

`npm install pug --save` 로 pug 설치 (기존의 jade가 저작권의 이유로 pug 라는 이름으로 바뀌었음)

`app.set('view engine','pug');` 를 `app.js` 에 추가하여 템플릿 엔진 연결

`app.set('views','./views');` 를 `app.js` 에 추가하고, `views` 라는 폴더 만들어주세요

```jsx
app.get('/template', function(req, res) {
    res.render('temp', {title: 'Hey', message: 'Hello there!',time: Date()}); 
});
//template이라는 경로로 들어온 사용자에게 temp라는 템플릿 파일을 웹페이지로 렌더링해서 전송한다.
```

위 내용을 `app.js` 에 추가하고, 아래 내용을 `views/temp.pug` 에 추가하기

```jsx
html
  head
    title= title
  body
    h1= message
    h2 Pug
    ul
        -for(var i=0; i<5; i++)
            li coding
    div= time
```

- 위에서 time, message, time 은 express에서 가져온 변수 ! 이런 애들을 쓸 때에는 `=` 를 사용해요
- 자바스크립트 문법을 쓰고 싶을 때에는 앞에 `-` 를 사용해요
- 들여쓰기에 주의 !!!
- 태그를 닫지 않아도 알아서 닫아주고, 태그 이름 옆에 있는 내용을 태그 안에 넣어줘요

**Espress, URL을 이용한 정보의 전달 - 쿼리스트링**

예> [`http://a.com/topic`](http://a.com/topic) 는 언제나 같은 정보를 보여줌

이 때, topic이라는 라우트로 접속했더라도 경우에 따라 다른 결과를 보여주고 싶다면

`[http://a.com/topic?id=1](http://a.com/topic?id=1)` 이런 식으로 할 수 있어요

이때 `?id=3` 과 같은 정보를 **query string** 이라고 해요

실습! app.js 에 다음 코드 추가

```jsx
app.get('/topic',function(req, res){
    res.send(req.query.id);
})
```

그럼 `/topic?id=블라블라` 에서 블라블라가 화면에 뜨게됨

`&` 로 여러 속성(?)을 연결할수도 있음

```jsx
app.get('/topic',function(req, res){
    res.send(req.query.id+','+req.query.name);
})
```

코드를 이렇게 수정하고

`/topic?id=1003&name=coco` 로 접속하면 1003,coco가 화면에 뜬다

실습 심화 !!!

```jsx
app.get('/topic',function(req, res){
    var topics = ['info','qna','story'];
    var output = `
    <a href="/topic?id=0"> club info </a><br>
    <a href="/topic?id=1"> club qna </a><br>
    <a href="/topic?id=2"> club story </a><br>
    ${topics[req.query.id]}
    `
    res.send(output);
})
```

a 태그를 눌러서 원하는 id 의 url로 이동할 수 있어용

**semantic url**

`/topic/0` 요런 url 체계 !!!

```jsx
app.get('/topic/:id',function(req, res){
    var topics = ['info','qna','story'];
    var output = `
    <a href="/topic/0"> club info </a><br>
    <a href="/topic/1"> club qna </a><br>
    <a href="/topic/2"> club story </a><br>
    ${topics[req.params.id]}
    `
    res.send(output);
})
app.get('/topic/:id/:mode',function(req,res){
    res.send(req.params.id+','+req.params.mode)
})
```

이렇게 하면, topic/0 혹은 topic/1/edit 이런 식으로 접속할 수 있다요

**GET과 POST**

app.js 에 다음 코드 추가

```jsx
app.get('/form',function(req,res){
    res.render('form');
});
app.get('/form_receiver',function(req,res){
    var title = req.query.title;
    var description = req.query.description;
    res.send(title+','+description)
})
```

`views/form.pug` 만들고 

```jsx
doctype html
html
    head
        meta(charset='utf-8')
    body
        form(action='/form_receiver' method='get')
            p
                input(type='text' name='title')
            p
                textarea(name='description')
            p
                input(type='submit')
```

이때, get 방식을 사용하면 submit 후에 `/form_receiver?title=블라&description=블라` 여기로 넘어가는데, post 방식을 사용하면 query string 없이 `/form_receiver` 로 넘어가서 cannot post /form_receiver 라는 메세지가 떠요

이를 해결하기 위해서는 body-parser라는 모듈을 설치하여 사용해야 !

`npm install body-parser --save`

그리고 body-parser를 app.js 안에 가져와요

```jsx
var bodyParser = require('body-parser')
app.use(bodyParser.urlencoded({extended: false}))
```

그리고 마지막으로 post방식으로 제출된 정보를 가져올 수 있도록 app.js에 코드를 추가

```jsx
app.post('/form_receiver',function(req,res){
    res.send(req.body.title+','+req.body.description);
})
```

그럼 정상적으로 잘 동작합니다아

**GET과 POST의 비교**

만약 아이디, 비밀번호를 입력받아 제출한다면, get 방식을 이용했을때 url 주소에 query string으로 아이디와 비밀번호가 노출되기 때문에, post 방식을 이용해야만 !!

그러나 post 방식도 보안성이 완전하지 않다. 보안은 https 등 다른 방법으로 해결해야만 !

또, 매우 긴 정보를 url의 query string으로 전송하는 경우 정보가 손실될 수 있기 때문에 post 방식으로 전송해야한다

### **웹어플리케이션 만들기 실습**

`npm install supervisor -g` 앞으로는 supervisor 로 서버 띄워서 변경 내용이 바로바로 서버에 적용되도록 !!!

설치할 모듈

- `npm install express --save`
- `npm install pug --save`
- `npm install body-parser --save`

이 웹어플에서는 아주 나쁜 !! 방법이긴 하지만 data 라는 폴더에 사용자가 입력한 데이터를 파일로 저장해요

**라우팅 & 본문저장**

app_file.js

```jsx
var express = require('express');
var bodyParser = require('body-parser');
//파일 시스템 제어하는 기본 모듈 fs 사용
var fs = require('fs');
var app = express();
//우리 app이 bodyParser를 이용하겠다 (패턴화해서 이해하세요)
app.use(bodyParser.urlencoded({extended:false})); 
//템플릿에 줄바꿈 해주도록
app.locals.pretty = true; 
app.set('views','./views_file');
app.set('view engine', 'pug');
app.get('/topic/new',function(req,res){
    res.render('new');
}) //라우팅
app.post('/topic',function(req,res){
    var title = req.body.title;
    var description = req.body.description;
    //파일을 생성하는데 data 디렉토리 안에 파일의 이름은 입력 받은 title로, 파일의 내용은 입력받은 description으로
    //fs.writeFile은 세번째 인자로 에러를 처리하는 callback func를 받아요
    fs.writeFile('dataa/'+title, description, function(err){
        if(err){
            console.log(err);
            res.status(500).send('Internal Server Error');
        }
        res.send('Success!');
    })
})
app.listen(3000, function(){
    console.log('Connected, 3000 port!')
})
```

views_file/new.pug

```jsx
html
    head
        meta(charset='utf-8')
    body
        form(action='/topic' method='post')
            p
                input(type='text' name='title' placeholder='title')
            p
                textarea(name='description')
            p
                input(type='submit')
```

**글 목록 만들기**

app_file.js

```jsx
var express = require('express');
var bodyParser = require('body-parser');
//파일 시스템 제어하는 기본 모듈 fs 사용
var fs = require('fs');
var app = express();
//우리 app이 bodyParser를 이용하겠다 (패턴화해서 이해하세요)
app.use(bodyParser.urlencoded({extended:false})); 
//템플릿에 줄바꿈 해주도록
app.locals.pretty = true; 
app.set('views','./views_file');
app.set('view engine', 'pug');
app.get('/topic/new',function(req,res){
    res.render('new');
}) //라우팅
app.get('/topic',function(req,res){
    fs.readdir('data',function(err,files){
        if(err){
            console.log(err);
            res.status(500).send('Internal Server Error');
        }
        res.render('view',{topics:files});
    })
})

app.get('/topic/:id',function(req,res){
    var id = req.params.id;
    fs.readdir('data',function(err,files){
        if(err){
            console.log(err);
            res.status(500).send('Internal Server Error');
        }
        fs.readFile('data/'+id,'utf8', function(err, data){
            if(err){
                console.log(err);
                res.status(500).send('Internal Server Error');
            }
            res.render('view', {topics:files, title:id, content:data})
        })
    })
})

app.post('/topic',function(req,res){
    var title = req.body.title;
    var description = req.body.description;
    //파일을 생성하는데 data 디렉토리 안에 파일의 이름은 입력 받은 title로, 파일의 내용은 입력받은 description으로
    //fs.writeFile은 세번째 인자로 에러를 처리하는 callback func를 받아요
    fs.writeFile('data/'+title, description, function(err){
        if(err){
            console.log(err);
            res.status(500).send('Internal Server Error');
        }
        res.send('Success!');
    })
})
app.listen(3000, function(){
    console.log('Connected, 3000 port!')
})
```

`app.get('/topic/:id',function(req,res){...}`  이 부분 제대로 이해하기 !!

views_file/view.pug

```jsx
doctype html
html
    head
        meta(charset='utf-8')
    body
        h1 Server Side JavaScript
        ul
            each topic in topics
                li
                    a(href='/topic/'+topic)= topic
        article
            h2= title
            = content
```

**코드의 개선**

app_file.js

```jsx
var express = require('express');
var bodyParser = require('body-parser');
var fs = require('fs');
var app = express();
app.use(bodyParser.urlencoded({extended:false})); 
app.locals.pretty = true; 
app.set('views','./views_file');
app.set('view engine', 'pug');
//글 새로 쓰는 페이지에 현재 글들의 목록이 뜨도록 수정
app.get('/topic/new',function(req,res){
    fs.readdir('data',function(err,files){
        if(err){
            console.log(err);
            res.status(500).send('Internal Server Error');
        }
        res.render('new',{topics:files})
    })
})
// '/topic' 과 '/topic/:id' 의 get 방식 코드에 중복되는 부분 한번에 처리
// [] 로 url 주소를 묶어줌
app.get(['/topic','/topic/:id'],function(req,res){
    fs.readdir('data',function(err,files){
        if(err){
            console.log(err);
            res.status(500).send('Internal Server Error');
        }
        var id = req.params.id;
        if(id){
            fs.readFile('data/'+id,'utf8',function(err,data){
                if(err){
                    console.log(err);
                    res.status(500).send('Internal Server Error');
                }
                res.render('view',{topics:files, title:id, content:data})
            })
        } else {
            res.render('view',{topics:files, title:"Welcome", content: "Javascript"});
        }
    })
})

//새로운 글을 작성한 후 redirect 하도록 수정
app.post('/topic',function(req,res){
    var title = req.body.title;
    var description = req.body.description;
    fs.writeFile('data/'+title, description, function(err){
        if(err){
            console.log(err);
            res.status(500).send('Internal Server Error');
        }
        res.redirect('/topic/'+title);
    })
})

app.listen(3000, function(){
    console.log('Connected, 3000 port!')
})
```

new.pug

```jsx
doctype html
html
    head
        meta(charset='utf-8')
    body
        h1
            a(href='/topic') Server Side JavaScript
        ul
            each topic in topics
                li
                    a(href='/topic/'+topic)= topic
        form(action='/topic' method='post')
            p
                input(type='text' name='title' placeholder='title')
            p
                textarea(name='description')
            p
                input(type='submit')
```

view.pug

```jsx
doctype html
html
    head
        meta(charset='utf-8')
    body
        h1 
            a(href='/topic') Server Side JavaScript
        ul
            each topic in topics
                li
                    a(href='/topic/'+topic)= topic
        article
            h2= title
            = content
        
        div
            a(href='/topic/new') new
```

**참고**

[노드 문서](https://nodejs.org/api/)

[express 문서](http://expressjs.com/ko/4x/api.html)

[pug 문법](https://pugjs.org/language/iteration.html)