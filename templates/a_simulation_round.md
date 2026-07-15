---
date: <% tp.date.now("dddd DD.MM.YYYY") %>
---
<%*  
console.log("\nsetting name for a new Topic Overview")
let title = tp.file.title 
if (title.startsWith("generic simulation")) { 
	let existing = true
	let i = 0
	set_title: do {	
		i++;
		title = await tp.system.prompt("keyword");
		existing = await tp.file.exists(path + `/$simulation_{title}.md`);
		console.log(`existing title <simulation_${title}>: ${existing}`);
		if (existing) {
			console.log(`repeat`);
			continue set_title;
		} 
		break set_title;
	} while(1);
	await tp.file.rename(`simulation_${title}`); 
	console.log(`new title set as <simulation_${title}>\n`);
	} 
%>
## introduction
---


## round 1
---

#### Settings


#### Results


#### Comments


## Conclusions
---


