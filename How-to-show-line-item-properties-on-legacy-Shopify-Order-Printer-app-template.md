Liquid code to insert


```liquid
         <td>{{ line_item.title }}
            {% unless line_item.properties == empty %}
            <table>
              <tbody>
              
              {% for property in line_item.properties %}
              {% assign property_first_char = property.first | slice: 0 %}
              {% if property.last != blank and property_first_char != '_' %}
              <tr>
                <td style="vertical-align: top;"><span class="subduedText">{{ property.first }}:</span></td>
                <td><span class="subduedText">{{ property.last | newline_to_br }} </span></td>
              </tr>
              {% endif %}
              {% endfor %}
              
              </tbody>
            </table>
            {% endunless %}
```