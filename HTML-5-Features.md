http://www.codeproject.com/Articles/702051/important-HTML-Interview-questions-with-answe#Introduction

### If I do not put <! DOCTYPE html> will HTML 5 work?
No, browser will not be able to identify that it’s a HTML document and HTML 5 tags will not function properly.

### Which browsers support HTML 5?
Almost all browsers i.e. Safari, Chrome, Firefox, Opera, Internet Explorer support HTML 5.


How is the page structure of HTML 5 different from HTML 4 or previous HTML?
A typical web page has headers, footers, navigation, central area and side bars. Now if we want to represent the same in HTML 4 with proper names to the HTML section we would probably use a DIV tag.
But in HTML 5 they have made it more clear by creating element names for those sections which makes your HTML more readable.





Below are more details of the HTML 5 elements which form the page structure.

<header>: Represents header data of HTML.
<footer>: Footer section of the page.
<nav>: Navigation elements in the page.
<article>: Self-contained content.
<section>: Used inside article to define sections or group content in to sections.
<aside>: Represent side bar contents of a page.
What is datalist in HTML 5?
Datalist element in HTML 5 helps to provide autocomplete feature in a textbox as shown below.


![css box](/Users/ramkumarseshadri/Downloads/cssbox.jpg)

Below is the HTML code for DataList feature:-

Hide   Copy Code
<input list="Country">
<datalist id="Country">
<option value="India">
<option value="Italy">
<option value="Iran">
<option value="Israel">
<option value="Indonesia">
</datalist> 