## FE08 3주차 - 쇼핑하우 : 이벤트 델리게이션 & CSS transform / transition

<br/>

### **1**. 이벤트 버블링. 이벤트 델리게이션 기법
<span style="color: skyblue; font-weight: bold">이벤트 버블링</span>   
    이벤트 버블링은 하위태그에서 발생한 이벤트를 상위태그에서 감지하는 것으로   
    `table > tbody > tr > td` 와 같은 태그 계층 구조에서 td에서 발생한 이벤트를   
    table 태그나 tbody 태그 등에서 감지할 수 있게 하는것이 이벤트 버블링.

    
<span style="color: skyblue; font-weight: bold">이벤트 델리게이션 기법을 사용해야 할 때는?</span>   
    만약 많은 요소에 이벤트를 설정해주어야 한다면,   
    브라우저는 이벤트 발생 유무를 감지하기 위해 자원을 소모하는데 이벤트 갯수가 많아질수록   
    모니터링이 많아져 브라우저 성능은 저하하게 되므로 너무 많은 이벤트를 사용하면 안됨!


<span style="color: skyblue; font-weight: bold">이벤트 델리게이션 패턴 적용 예시</span>   

```js
const ul = document.querySelector("ul");
ul.addEventListener("click", (e) => {
    if(e.target.className === "bigItem") {
        alert('나 큰거임')
    } else if (e.target.className === "smallItem") {
        console.log('나 작은거임')
    }
});
```

<br/>

### **2**. CSS transform / transition
<span style="color: skyblue; font-weight: bold">transform</span>  

- rotate 회전   
    각도의 범위는 0~360도. 마이너스 각도는 시계 반대 방향으로 회전   
    ```css
    transform:rotate(45deg);
    ```

- scale 확대/축소   
    이미지(개체)의 크기를 조절할 수 있으며, 비율을 지정하여 크기를 조절하고 n배로 확대 수치 지정/ 소수점도 가능
    ```css
    transform:scale(1.5);
    transform:scaleX(3); //가로의 3배 확대 / Y로 쓰면 세로의 3배 확대
    ```

- skew 기울임   
    주어진 각도로 기울일 수 있으며, X축은 좌/우로 Y축은 상/로 기울이는 효과를 줌   
    - X축 : + 각도는 우측 / - 각도는 좌측
    - Y축 : + 각도는 아래쪽으로 / - 각조는 윗쪽
    ```css
    transform:skewX(+-10deg);
    ```
- translate 위치이동   
    위치를 이동시킬 수 있으며, 좌/우/상/하로 위치 조정   
    scale과 마찬가지로 X축, Y축으로 지정 가능
    ```css
    transform:translate(10px, 20px); 
    transform:translateX(10px);
    ```

<span style="color: skyblue; font-weight: bold">transition</span>   
마우스를 클릭하거나 hover 상태에 변화를 줌   

- transition-property: 색상이나 위치 등 변화의 대상이 되는 css 속성 지정
- transition-duration: 변화할 때 걸리는 시간을 초단위로 지정
- transition-delay: 변화되기 전 시간을 초단위로 지정
- transition-timing-function: 진행시간 (속성값은 animation 속도형태 속성과 동일)

한 줄 정의 예시      
```css
transition: opacity 2s 1s ease;
/* transition-property : opaticy */
/* transition-duration : 2s */
/* transition-delay : 1s */
/* transition-timing-function : ease */
```

<br/>

### **참고자료 및 링크**
- 크롱의 학습자료!! ⭐️⭐️⭐️⭐️
- [[javascript] 이벤트 델리게이션 패턴](https://sub0709.tistory.com/14)
- [css3 animation / tranform / transition](https://bbol-world.tistory.com/65)

<hr/>


### 오늘의 작업
<br/>
어제 못다한 더보기 버튼 기능의 에러를 수정하고   
맛만 보고 넘어갔던 이벤트 델리게이션을 공부하며 코드를 수정했다.   
    
IndexControl.js에서 click 이벤트를 body에다가 걸어놓고
클릭한 target이 어떠한 동작을 해야하는 node가 맞다면 실행되게 만들어놓았었다.   
근데 아무리봐도.. 이건 아닌 것 같아서 검색을 해봤는데   
역시 Body에는 이벤트를 거는게 아니더라..    

다시 공부하면서 코드를 수정하고     
그 후엔 상단의 캐러셀을 만들기 위해    
css transition, transform을 공부하며 상단 캐러셀의 버튼 동작을 완성하고
어제처럼 계속 한 문제에서 머무는 시간이 길지 않아서 다행이었던 하루였다.    

**내일도 반드시 나아질테니까 걱정말고 자야겠다.**