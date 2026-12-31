---
layout: page
title: About
permalink: /about/
---

{% if site.profile_image and site.profile_image != "" %}
![Photo of Anthony Byrd]({{ site.profile_image | relative_url }}){: style="max-width: 250px;"}
{% endif %}

Welcome to my blog. I use this space to share the projects I’m working on, the ideas I’m exploring, and the topics that capture my interest along the way.

My name is Anthony Byrd, and I’ve worked in Information Technology since 2012. I’m an experienced Systems Administrator and DevOps Engineer with a strong passion for technology and a willingness to take on complex challenges. I work to advance my technical abilities and contribute to stronger, more resilient IT operations.

Throughout my career, I’ve worked with a wide range of organizations, including nonprofits, industrial manufacturers, startups, large multinational companies, and businesses in the insurance industry. That variety has given me the opportunity to learn from different environments and tackle a broad range of technical problems. — Based in Cincinnati, Ohio.

## Current Interests
- PowerShell
- Linux
- Windows Server
- Home Labbing
- Automation
- Azure
- Infrastructue As Code
- AI
- Containerization

I’m also interested in many other areas of technology. I’m glad you stopped by, and I hope you find something useful or interesting as you explore the blog.

{% if site.linkedin_username and site.linkedin_username != "" %}
[Connect with me on LinkedIn](https://www.linkedin.com/in/{{ site.linkedin_username | cgi_escape }})
{% endif %}
