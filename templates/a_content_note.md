---
date: <% tp.date.now("dddd DD.MMM.YYYY") %>
author: 
title: 
other: 
format: 
link: 
tags:
---

<%* 
console.log("\nsetting title for new Content/Podcast Note")
let title = tp.file.title 
let path = `Library/content.podcast`
if (title.startsWith("Untitled")) { 
	let existing = true
	let i = 0
	set_title: do {	
		i++;
		title = await tp.system.prompt("keyword");
		existing = await tp.file.exists(path + `/CP_${title}.md`);
		console.log(`existing title <CP_${title}>: ${existing}`);
		if (existing) {
			console.log(`repeat`);
			continue set_title;
		} 
		break set_title;
	} while(1);
	await tp.file.rename(`CP_${title}`); 
	console.log(`new title set as <CP_${title}>\n`);
	} 
%>
tags:

==Summary==
<center>**</center>


## Main
---





