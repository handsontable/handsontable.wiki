The eight commandments of Handsontable coding style:

1. We aim to provide a clean and performant code that is bug free, easy to maintain and extend. 

2. We improve the code quality with every release.

3. We test each release in recent versions of Firefox, Chrome, Safari and IE 8-11.

4. Performance is the as number one priority:
  - always favour native DOM. We no longer use jQuery internally in our code
  - check out our wiki page with [JavaScript & DOM performance tips](https://github.com/warpech/jquery-handsontable/wiki/JavaScript-&-DOM-performance-tips)

5. We write understandable code. A function should not be longer than 30 lines of code. If it is, divide it into smaller parts.

6. We write maintaintable code. Comment every time there something not obvious happens. Use descriptive names for variables and verbs for functions. See [Best of Fluent 2012: Maintainable - JavaScript](https://www.youtube.com/watch?v=nZihjH6_Qns) from minute 17:00.

7. We write testable code: 
 - See video "**[GTAC 2013 Day 2 Keynote: Testable JavaScript - Architecting Your Application for Testability](https://www.youtube.com/watch?v=JjqKQ8ezwKQ)**"
 - Consult "[Guide: Writing Testable Code](http://misko.hevery.com/attachments/Guide-Writing%20Testable%20Code.pdf)" by Miško Hevery (the author of AngularJS). Best quote from the above book: 
    - *Do not create collaborators in your constructor, but pass them in. (Don’t look for things! Ask for things!)*

8. We follow [Airbnb JavaScript style guide](https://github.com/airbnb/javascript). Set up your IDE to follow it.