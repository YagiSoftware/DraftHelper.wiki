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

Paste in this location 
![location to paste](https://private-user-images.githubusercontent.com/3954625/304663118-ce7c8b06-2af6-44d3-9260-6d7d075e7382.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDc4OTgwODAsIm5iZiI6MTcwNzg5Nzc4MCwicGF0aCI6Ii8zOTU0NjI1LzMwNDY2MzExOC1jZTdjOGIwNi0yYWY2LTQ0ZDMtOTI2MC02ZDdkMDc1ZTczODIucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDIxNCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDAyMTRUMDgwMzAwWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9Yzk1Mzk0ZDQ5MWJhOWM0Yjg0MzRmYTQ3YTUyOTgxMmE2NmJiZmU4ZjZhMzU1NzdkYzYyMjBmMmFlNzAzMjQ2YyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.A_LV4vz7S92OHbfISrkEksj7c2sPuQKz05u4zNZay08)