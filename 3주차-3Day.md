* **column.dynamicStyles** : 컬럼 데이터들중 조건에 맞는 셀에 스타일이 적용된다.
* **body.dynamicStyles** : 하나의 행(Item)에 조건에 맞는 스타일이 적용된다.  (조건에 맞는 행의 모든 셀에게 스타일이 적용됨)
* **body.cellDynamicStyles** : 하나의 셀에 조건에 맞는 스타일이 적용된다.

***
-> 다이나믹 스타일의 종류에 스타일을 적용하는 방식
* **criteria**
* **function()**

```c
     var columns = [{
        name: "col0",
        fieldName: "field0",
        header : {
            text: "구분"
        },
        width : 60,
        dynamicStyles: function(grid, index, value) { 
            if (value == "개인") {
                return {
                    background:"#ffff0000"
                };
            } else if (value == "사업") {
                return {
                    background:"#ff0000ff"
                };
            }
        }   
    }, {   
    ..생략.. 
    }];
```