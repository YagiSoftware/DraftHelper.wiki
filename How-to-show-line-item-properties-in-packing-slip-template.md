
![CleanShot 2025-01-29 at 16 20 33@2x](https://github.com/user-attachments/assets/e0a14596-5a84-464e-bf84-c5b1ee5835b7)

Code :


```
{% unless line_item.properties == empty %}
<ul style="list-style-type: none; padding: 0;">
  {% for property in line_item.properties %}
    <li><span class="order-list__item-variant">{{ property.first }}: {{ property.last }}</span></li>
  {% endfor %}
</ul>
{% endunless %}
```