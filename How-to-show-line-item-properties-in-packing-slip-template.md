Code :

```
{% unless line_item.line_item.properties == empty %}
<ul style="list-style-type: none; padding: 0;">
  {% for property in line_item.line_item.properties %}
    <li><span class="order-list__item-variant">{{ property.first }}: {{ property.last }}</span></li>
  {% endfor %}
</ul>
{% endunless %}
```