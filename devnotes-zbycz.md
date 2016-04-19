Dev notes


# Wrong - Outset using offset filter 
```
<filter id="dropshadow" height="130%" width="130%">
  
  <feOffset dx="10" dy="10" result="offset"></feOffset> 
  <feMerge> 
    <feMergeNode></feMergeNode> 
    <feMergeNode in="SourceGraphic"></feMergeNode> 
  </feMerge>
</filter>
```
![screen shot 2016-04-19 at 12 38 53](https://cloud.githubusercontent.com/assets/385047/14636544/6810a536-062c-11e6-9d57-e63409cbcad3.png)
