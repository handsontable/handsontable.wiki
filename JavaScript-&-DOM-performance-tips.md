This page contains list of performance tips important from the perspective of building a DOM-heavy grid editor.

## JavaScript

### Converting numbers: always use `parseInt(num, 10)`

Convert `"16"` to number: http://jsperf.com/number-vs-parseint-vs-plus/25  
Convert `"16px"` to number: http://jsperf.com/number-vs-parseint-vs-plus/26 

*Handsontable does not follow the above practice yet (0.8.15). This will change in future release*

## DOM

### Emptying nodes: always prefer `removeNode()` over `innerHTML = ''`

Comparison of popular techiques: http://jsperf.com/jquery-html-vs-empty-vs-innerhtml/9

*Handsontable does not follow the above practice yet (0.8.15). This will change in future release*