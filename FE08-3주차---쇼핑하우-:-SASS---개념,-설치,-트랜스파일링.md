## FE08 3주차 - 쇼핑하우 : SASS - 개념, 설치, 트랜스파일링

<!-- <span style="color: magenta"></span> -->

### 1. 개념
- <span style="color: magenta">Sass(Syntactically Awesome StyleSheets)</span>는 CSS pre-processor로서 CSS의 한계와 단점을 보완하여  
    보다 가독성이 높고 코드의 재사용에 유리한 CSS를 생성하기 위한 **CSS의 확장(extension)** 이다.
- CSS와 비교하여 Sass는 이러한 장점이 있다!
    - CSS보다 심플한 표기법으로 CSS를 구조화하여 표현할 수 있다.
    - 스킬 레벨이 다른 팀원들과의 작업 시 발생할 수 있는 구문의 수준 차이를 평준화할 수 있다.
    - CSS에는 존재하지 않는 Mixin 등의 강력한 기능을 활용하여 CSS 유지보수 편의성을 큰 폭으로 향상시킬 수 있다.

### 2. 설치
- `npm i -g sass`로 `sass`모듈을 전역 설치를 해준다!   
- `sass --version` 해주면 설치된 sass의 버전정보를 가져온다.   
    - `1.32.8 compiled with dart2js 2.10.5` 이렇게 나오면 성공!    
    - 몇 시간 전까지 `Ruby Sass 3.5.6`이 나왔었음.
        - 이 문제는 예전에 jeykll로 블로그 만들어보려다가      
            jeykll bundler에서 같이 설치된 것 같다. (작업 노트북에 ruby도 설치되어 있는 상태)   
        - 먼저, 전역 설치되어 있던 sass를 제거해준 후 (`npm uninstall -g sass`)   
            `gem uninstall sass`를 통해 기존 설치되어있던 ruby sass를 제거.   
            다시 `npm i -g sass` 해주어 설치를 하니 `sass --version`를 입력하니 제대로 된 값이 나온다!

### 3. 트랜스파일링
#### 1) 명령어 (터미널 창에서!!)
- 현재 디렉토리에서 작업한 foo.scss를 트랜스파일링해서 foo.css를 생성   
    `$ sass foo.scss:foo.css`

#### 2) 간단히 명령어를 사용하는 방법
- 만약 현재 프로젝트가 `npm` 프로젝트라면? (`package.json` 활용)
    - `package.json`의 일부
        ```json
        "scripts": {
            "start": "nodemon app.js",
            "build:sass": "sass src/sass:public/stylesheets"
        },
        ```
        `package.json`의 `scripts`란에서 명령어를 지정해주면 되며,   
        이 글에서는 *build:sass* 이라는 이름으로 명령어를 정의 (key)    
        명령어의 내용은 `sass src/sass:public/stylesheets` (value)    
        **/src/sass**의 디렉토리에 있는 모든 파일이 트랜스파일링 되어 **/public/stylesheets** 디렉토리로 감.
    - 위 `package.json`에 정의한 명령어 실행   
        `$ npm run build:sass`

#### 3) 만약 컴파일 할 때 스타일을 변경해주고 싶다면?
- --style 옵션을 통해서 할 수 있음!
    - nested : 뎁스별로 구분해서 컴파일
    - compact : 요소에 스타일이 속성을 한줄씩 정렬해서 컴파일
    - expanded : 요소에 모든 스타일을 한줄에 컴파일
    - compressed : 모든 요소를 공백없이 컴파일 (압축스타일)
- 예시   
    `$ sass --style compressed src/sass:public/stylesheets`

#### 4) scss가 변경될 때 마다 자동으로 트랜스파일링하려면?
- --watch 옵션으로 가능!
- 예시   
    `$ sass --watch src/sass:public/stylesheets`

#### 5) 조합하여 사용예시  [ 3)번, 4)번 ]
- 예시   
    `$ sass --watch --style compressed src/sass:public/stylesheets`

### **참고 링크**
- [Sass 공식 사이트](https://sass-lang.com/)
- [Sass의 소개, 설치와 간단한 명령어 사용법](https://poiemaweb.com/sass-basics)
- [Sass(SCSS) 완전 정복!](https://heropy.blog/2018/01/31/sass/)
- [[사스(Sass)] Sass 기본 사용법 (컴파일 및 명령어)](https://i-fiction.tistory.com/9)

<hr/>

### 오늘의 작업
- 오늘은 SASS와 열심히 씨름을 한 것 같다..   
    열심히 SASS 설치를 하고, 트랜스파일링이 안돼서 몇시간을 맴돌고 있었고   
    분명 디렉토리가 맞는데 아니라고하니 의문을 가지고 다시 열심히 바꿔서 써보다가 해결.   
    (하지만 불안정.. 아래 글에서 해결됨!)  
- 그리고 계속!!!!! sass를 설치했는데 Dart-sass가 아닌 Ruby-sass로 나오는 것..   
    **위 글에서 썼듯,** 
    예전에 설치해둔 jeykll bundler에서 같이 설치되었거나   
    Ruby를 설치하면서 Ruby-sass 로컬에 자동 설치된 것 같았다 (그것도 구버전으로..)   
    그래서 직접 `gem uninstall sass`를 해주니 기존에 있던 Ruby-sass가 제거됨!   
    그 후, 다시 npm global로 sass를 설치했더니 아주 잘되고..   
    계속 트랜스파일링 안되는 것도 안정화되었다.