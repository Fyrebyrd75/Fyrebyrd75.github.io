---
layout: page
title: About
permalink: /about/
---

{% if site.profile_image and site.profile_image != "" %}
<img src="{{ site.profile_image | relative_url | escape }}" alt="Photo of Anthony Byrd" style="max-width: 250px;">
{% endif %}

Welcome! I'm Anthony Byrd. This is my personal and technical blog.

{% if site.linkedin_username and site.linkedin_username != "" %}
[Connect with me on LinkedIn](https://www.linkedin.com/in/{{ site.linkedin_username | cgi_escape }})
{% endif %}
