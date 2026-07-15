---
date: <% tp.date.now("dddd DD.MMM.YYYY") %>
location: 
heading: 
tags:
---
<%
await tp.file.move("/~Library/thoughts/thought_" + tp.date.now("DD-MM-YYYY"))
%>


## Main
---

