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
