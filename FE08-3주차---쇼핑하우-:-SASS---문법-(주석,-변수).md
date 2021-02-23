## FE08 3주차 - 쇼핑하우 : SASS - 문법 (주석, 변수)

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


<hr/>

### **참고 링크**
- [<SASS> sass의 기본 문법 6가지](https://grace-go.tistory.com/57)

