---
date: <% tp.date.now("dddd DD.MM.YYYY") %>
topic: 
tags:
---

<%* 
console.log("\nsetting name for a new Topic Overview")
let title = tp.file.title 
let path = `Library`
if (title.startsWith("Untitled")) { 
	let existing = true
	let i = 0
	set_title: do {	
		i++;
		title = await tp.system.prompt("keyword");
		existing = await tp.file.exists(path + `/topic_${title}.md`);
		console.log(`existing title <topic_${title}>: ${existing}`);
		if (existing) {
			console.log(`repeat`);
			continue set_title;
		} 
		break set_title;
	} while(1);
	await tp.file.rename(`topic_${title}`); 
	console.log(`new title set as <topic_${title}>\n`);
	} 
%>


### Main
---




### References
---


