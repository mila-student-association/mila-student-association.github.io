---
lang: en
translation_key: team
---
## We have a great team!
Our team members:

{% assign people = site.data.team %}
{% comment %} Shuffle the team. `sample: 1` returns a single person instead of a list, so skip it then. {% endcomment %}
{% if people.size > 1 %}{% assign people = people | sample: people.size %}{% endif %}
{% for person in people %}
  {% assign side = forloop.index0 | modulo: 2 %}
    {% if side == 1 %}
      {% include team-card.html %}
    {% else %}
      {% include team-card.html %}
    {% endif %}
{% endfor %}

## Become Part of our Team!
If you want to get more actively involved, we are happy to share tasks and responsibilities! 

Currently open positions:
- Moderation committee
- Public Relations committee
- Finance committee
- EDI committee

If you are interested, please reach out to us :)