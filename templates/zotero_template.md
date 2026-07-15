---
title: "{{title}}"
authors: "{{authors}}"
date: '{{date | format("YYYY")}}'
tags:
---
### Abstract
---
{% if abstractNote %}
*{{abstractNote}}*
{% endif %}
## Main
---
{% for annotation in annotations %}{% if 'Yellow' in annotation.colorCategory %}{% if annotation.annotatedText %}
{{annotation.annotatedText}}{% if annotation.comment %} || {{annotation.comment}}{% endif %}
{% endif %}{% endif %}{% endfor %}

