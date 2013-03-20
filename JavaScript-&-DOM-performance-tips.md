This page contains list of performance tips important from the perspective of building a DOM-heavy grid editor.

## JavaScript

### Converting numbers: always use `parseInt(num, 10)`

Convert `"16"` to number: http://jsperf.com/number-vs-parseint-vs-plus/25  
Convert `"16px"` to number: http://jsperf.com/number-vs-parseint-vs-plus/26 

*Handsontable does not follow the above practice yet (0.8.15). This will change in future release*

## DOM

### Emptying nodes: always prefer `removeNode()` over `innerHTML = ''`

Comparison of popular techniques: http://jsperf.com/jquery-html-vs-empty-vs-innerhtml/9

*Handsontable does not follow the above practice yet (0.8.15). This will change in future release*

### Search for ID or by tag: prefer `getElementById` or `getElementsByTagName`

Comparison of popular techniques: http://jsperf.com/id-vs-getelementbyid/3

*Handsontable does not follow the above practice yet (0.8.15). This will change in future release*

### Get first element using DOM

Comparison of popular techniques: http://jsperf.com/jquery-first-vs-first2/10

*Handsontable does not follow the above practice yet (0.8.15). This will change in future release*

## Sources

- (The DOM isn’t slow, you are.)[http://blog.korynunn.com/javascript/the-dom-isnt-slow-you-are/]
- (Scrolling Performance)[http://www.html5rocks.com/en/tutorials/speed/scrolling/]
- (Profiling Long Paint Times with DevTools' Continuous Painting Mode)[http://updates.html5rocks.com/2013/02/Profiling-Long-Paint-Times-with-DevTools-Continuous-Painting-Mode]