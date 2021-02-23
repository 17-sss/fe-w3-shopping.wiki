## FE08 3주차 - 쇼핑하우 : SASS - 문법 (주석, 변수, 선택자 중첩)

<!-- <span style="color: magenta"></span> -->

### **[1]** 주석
1. 한줄 주석: `//`   
2. 블록 주석: `/**/`   
3. 참고      
    - 블록 주석처리에 한줄 주석처리 들어갈 수 있음 
    - 한줄 주석처리는 .css 파일에서 안보임
    - 한글 주석 처리를 위해, 최상단에 `@charset "UTF-8"`을 넣어줘야 함.

### **[2]** 변수
1. 변수 선언: $변수명: 속성값; 
2. 변수 사용: $변수명       
    ```scss
    $orange-color: #ffaa50;     // 변수 선언

    body {
        color: $orange-color;   // 변수 사용
    }
    ```
3. global, local 변수   
    _global_: 모든 영역에서 사용 가능      
    _local_: 해당 소괄호에서만 사용 가능   
    ```scss
    $font-color: red;   // global

    span.global {
        color: $font-color;     // 여기선 global, 값은 red
    }

    span.local {
        $font-color: green;
        color: $font-color;     // 여기선 local, 값은 green
    }
    ```
4. (global, local 변수) !default & !global   
    - local변수를 global변수로 만들기   
        변수선언 뒤에 _!global_
        ```scss
        $font-color: red;

        span.local {
            $font-color: green !global;         
            color: $font-color;     // green 
        }

        span.global {
            color: $font-color;     // red여야 할 것 같지만 green
        }

        ```
    - 변수 사용 못하게 하기    
        변수 선언 뒤에 _!default_   
        ```scss
        $font-color: green !default;
        ```

### **[3]** 선택자 중첩
1. 기존의 자식선택자에 속성 넣기 (CSS)
```css
.content {
    width: 200px;
    height: 200px;
}

.content .view {
    width: 10%;
    height: 50px;
    background-color: red;
}

.content .view .sub-view {
    color: #fff;
}
```
2. 자식선택자 중첩하여 속성 넣기 (SCSS)
```scss
// 구조는 다르지만, 위 CSS 예시와 같은 표현임. 
.content {
    width: 200px;
    height: 200px;

    .view {    
        width: 10%;
        height: 50px;
        background-color: red;

        .sub-view {
            color: #fff;
        }   
    }
} 
```

3. 소괄호 안에서 hover 사용하기!   
- 그냥 사용하면 자식태그에게 hover가 붙는다고 함.   
- 또한, 앞에 <span style="font-weight: bold; color: blue">&</span>를 붙여주면 띄어쓰기 (_자식태그의 의미_)가 없어진다.ㅠㅠ 
    ```scss
    .open {
        height: 200px;
        width: 200px;
        border: 10px solid red;

        @at-root.close{     // @at-root 선택자는 추후 공부해보는걸로!
            width: 100px;
            height: 100px;
            background: blue;

            .aa {
                color: #fff;
            }
        }
        // 컴파일된 css 파일에서 .open .close 가 .close로 바뀐다...

        &:hover {
            // & 안붙이면 자식에게 Hover가 붙고
            // &를 붙이면 css 파일에서 띄어쓰기가 사라진다. (자식태그 BYE..)
            color: blue;
        }
    }
    ```

### **참고 링크**
- [<SASS> sass의 기본 문법 6가지](https://grace-go.tistory.com/57)

<hr/>

### 오늘의 작업
- 오늘도 열심히 SASS 작업을 하였습니다.. 스타일의 프로토타입은 완성된 기분!        
    더 수정을 해야겠지만?
- 하지만 너무 햇갈리고 뭐지? 이런 부분이 있다.   
    이 부분은 바로 위 글에서 **[3] 선택자 중첩 - 3번**   
    태그명 편히 쓰려고 & 활용하며 작업했었는데, 아니나 다를까..   
    분명 소괄호 안에 또 자식이 있는 기분인데 적용이 되질 않는다.
    ```scss
    .test {
        width: 1280px;

        &-sub {
            height: 920px;
        }
    } 
    ```   
    이렇게하면   
    ```css
    .test .test-sub {
         width: 1280px;
    }
    .test-sub {
        height: 920px;
    }
    ```
    이렇게 될줄 알았다..      
    최종 컴파일된 CSS는 다음과 같다   
    ```css
    .test {
         width: 1280px;
    }
    .test-sub {
        height: 920px;
    }
    ```
    *왜 이렇게 되는 건가... ㅠㅠㅠ 좀 더 사용해봐야 알 것 같다*



