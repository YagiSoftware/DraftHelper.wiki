Paste this snippet in the Order Confirmation email template


```
<tr>
  <td>
    {% unless attributes == empty %}
      <ul style="list-style-type: none; padding: 0;">
      {% for attribute in attributes %}
        <li><span class="order-list__item-variant">{{ attribute.first }}: {{ attribute.last }}</span></li>
      {% endfor %}
      </ul>
    {% endunless %}
  </td>
</tr>

```