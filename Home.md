jQuery Formular

วิธีการติดตั้ง
วิธีการติดตั้ง

1.เลือก NuGet Package manager

2.เลือก Manage NuGet Package for Solution

3.ทำการ Search หา jQuery

4.เลือก  jQuery แล้วทำการ Install

![](https://github.com/Matchima/jQueryFormular/blob/master/2.jpg)


## ### 1. jQuery Plugin For Calculation Form or Calculation Table - Calx

* ตัวอย่างการใช้งานเบื้องต้น
Calx is an easy-to-use yet powerful jQuery plugin that allows you to create a calculation form or calculation table for your E-commerce website or sale page. It’s parse provided formula and do calculation based on it, scan the form change and update the result automatically, format plain number into currency format, ordinal number, etc.

jQuery Calx was designed to allow user to easily configure their calculation form or calculation table, you may define as simple as ($A+$B) formula to the complex one such as PMT formula ($I*$P*((1 + $I)^$N)) / (1 - ((1 + $I)^$N)).

* หน้าจอแสดงผลลัพธ์

![](https://github.com/Matchima/jQueryFormular/blob/master/3.png)

* ตัวอย่าง Code

`````<script src="http://code.jquery.com/jquery-latest.min.js"></script>
<script type="text/javascript" src="jquery-calx-1.1.8.min.js"></script>
<form id="calx">
<table>
<tbody>
<tr>
<td>Processor :</td>
<td><select name="proc" id="proc">
<option value="15">1 Core</option>
<option value="22">2 Core</option>
<option value="30">4 Core</option>
</select></td>
</tr>
<tr>
<td>RAM :</td>
<td><select name="ram" id="ram">
<option value="5">1 GB</option>
<option value="8">2 GB</option>
<option value="15">4 GB</option>
<option value="25">8 GB</option>
<option value="30">10 GB</option>
</select></td>
</tr>
<tr>
<td>HDD Space :</td>
<td><select name="hdd" id="hdd">
<option value="5">250 GB</option>
<option value="7">500 GB</option>
<option value="12">750 GB</option>
<option value="15">1 TB</option>
<option value="25">2 TB</option>
</select></td>
</tr>
<tr>
<td>Price per Month :</td>
<td><span id="price" data-format="$ 0,0[.]00" data-formula="$hdd+$proc+$ram"></span> /Month</td>
</tr>
<tr>
<td>Contract :</td>
<td><input type="text" id="contract" data-format="0" style="width: 40px" value="12" />
Month(s)</td>
</tr>
<tr>
<td>Total Price :</td>
<td id="total_price" data-format="$ 0,0[.]00" data-formula="$contract*$price"></td>
</tr>
</tbody>
</table>
</form>
<script type="text/javascript">
$(document).ready(function(){
    $('#calx').calx({});
});
</script>`````


1. Include jQuery javascript library and jQuery Calx plugin on the page

`<script src="http://code.jquery.com/jquery-latest.min.js"></script>`

`<script type="text/javascript" src="jquery-calx-1.1.8.min.js"></script>`

2. Create a calculation form. Using data-* attributes to define the number format and formlula

![](https://github.com/Matchima/jQueryFormular/blob/master/4.png)


3. Just call the plugin and you're done

![](https://github.com/Matchima/jQueryFormular/blob/master/5.png)

Link Download Plugin : [Download](http://www.jqueryscript.net/other/jQuery-Plugin-For-Calculation-Form-Calculation-Table-Calx.html)

LinkDemo :  [Demo](http://www.jqueryscript.net/demo/jQuery-Plugin-For-Calculation-Form-Calculation-Table-Calx/sample/calx_with_select)

## ### 2. jQuery Plugin For Inline Calculation For Input Filed - Dynaprice

* ตัวอย่างการใช้งานเบื้องต้น

Dynaprice is a jQuery plugin that performs a simple inline calculation with live update based on user input. Great for use in your e-commercial website that automatically calculates a cost from a quantity input.

* หน้าจอแสดงผลลัพธ์
![](https://github.com/Matchima/jQueryFormular/blob/master/6.png)

* ตัวอย่าง Code

1. Add jQuery library and the jQuery Dynaprice plugin to your webpage.


2. Create a quantity input and price calculator in the webpage.

3. Active the plugin.

4. Available options with default settings.

 


