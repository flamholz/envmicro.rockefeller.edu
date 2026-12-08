---
title: Team
nav:
  order: 1
  tooltip: People in the lab
---

# {% include icon.html icon="fa-solid fa-users" %}Team

<div class="photo-frame">
{%
  include figure.html
  image="images/photos/nylittle-2026-retreat-group.jpg"
  link="https://photos.app.goo.gl/ToQLJfMvV656hQDCA"
  alt="Group photo from the NYLittle retreat 2026 with the McRose and Gowda labs"
  caption="NYLittle retreat 2026 with the [McRose](https://mcroselab.com/) and [Gowda](https://www.gowdalab.org/) labs, Rockefeller Field Center, Millbrook NY"
%}
</div>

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
