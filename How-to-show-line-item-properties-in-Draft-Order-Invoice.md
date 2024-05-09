To edit the template to include line item properties, go to your **store admin** > **Settings** > **Notifications** > **Draft Order Invoice**.
 

![settings, notification, customer](https://github.com/YagiSoftware/DraftHelper/assets/3954625/261dc016-c715-4dfd-9058-efef2a6809bf)
![draft order invoice](https://github.com/YagiSoftware/DraftHelper/assets/3954625/9b947204-10fc-4c47-aebd-5f8eb9656305)


Add the code shown below in the template (above the mentioned location), then scroll up and click "Save" on the top right corner.

The edited invoice template will look like this :   
![invoice template with line item properties](https://fluffypublic.s3.amazonaws.com/drafthelper/invoice_demo.png)
  
  
**Email subject** :
```
Invoice {{name}}
```

**The line item snippet** :
```
{% unless line.properties == empty %}
<ul style="list-style-type: none; padding: 0;">
  {% for property in line.properties %}
  <li><span class="order-list__item-variant">{{ property.first }}: {{ property.last }}</span></li>
  {% endfor %}
</ul>
{% endunless %}
```

![paste instruction](https://user-images.githubusercontent.com/3954625/284393319-9355efb4-b7ad-4ea5-895c-ab1d707aa050.png)

