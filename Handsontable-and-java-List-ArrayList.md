Hello everyone,

I'm almost new in jQuery and I'm very new in Handsontable.


This is my problem:

In a JSP page I have a list of Objects and I'd like to load this list in a Excel-like table using Handsontable.


I have seen how "http://www.jqueryscript.net/demo/Excel-like-Data-Grid-Editor-For-jQuery-handsontable/" page is done and I see

<div id="example"></div>

    <script>
      var data = [
        ["", "Maserati", "Mazda", "Mercedes", "Mini", "Mitsubishi"],
        ["2009", 0, 2941, 4303, 354, 5814],
        ["2010", 5, 2905, 2867, 412, 5284],
        ["2011", 4, 2517, 4822, 552, 6127],
        ["2012", 2, 2422, 5399, 776, 4151]
      ];

      $('#example').handsontable({
        data: data,
        minRows: 5,
        minCols: 6,
        minSpareRows: 1,
        autoWrapRow: true,
        colHeaders: true,
        contextMenu: true
      });

      $('.ver').html($('#example').data('handsontable').version);
    </script>


How can I have the same result if I have a List/ArrayList in java?

I hope I have been clear to explain it.
However, ask me if you need more information.

Thanks, Mauro
