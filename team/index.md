---
title: Team
nav:
  order: 1
  tooltip: People in the lab
---

# {% include icon.html icon="fa-solid fa-users" %}Team

Interested in joining us? See [Contact]({{ "/contact/" | relative_url }}).

{% include section.html %}

{% include list.html data="members" component="portrait" filter="role == 'principal-investigator' && group != 'alum'" %}

{% include list.html data="members" component="portrait" filter="role == 'postdoc' && group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'phd' && group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'staff' && group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'volunteer' && group != 'alum'" %}

{% include section.html %}

## Friends of the lab

{% include list.html data="members" component="portrait" filter="role == 'friend' && group != 'alum'" %}
{% include list.html data="friends" component="portrait" %}

{% include section.html %}

## Alumni

{% include list.html data="members" component="portrait" filter="group == 'alum'" %}
