---
author: 
publication: 
note date: <% tp.date.now("dddd DD MMM YYYY") %>
tags:
---

<%* 
console.log("\nsetting name of the book")
let title = tp.file.title 
let path = `Insights city`
if (title.startsWith("Untitled")) { 
	let existing = true
	let i = 0
	set_title: do {	
		i++;
		title = await tp.system.prompt("book name");
		existing = await tp.file.exists(path + `/book_${title}.md`);
		console.log(`existing title <topic_${title}>: ${existing}`);
		if (existing) {
			console.log(`repeat`);
			continue set_title;
		} 
		break set_title;
	} while(1);
	await tp.file.rename(`book_${title}`); 
	console.log(`new title set as <book_${title}>\n`);
	} 
%>

tags: 

### Summary
---


### Notes
---


### Comments
---
