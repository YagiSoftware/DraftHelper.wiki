This feature allows you to setup different cut-off time (ie. the time which an order containing that product can no longer be cancelled).

## 1. Enable cutoff time in the app
First, You need to enable the cut off time override in **Cancellable app** > **Fulfillment** page, and click "Save".

![fulfillment](https://user-images.githubusercontent.com/3954625/139464802-7b675553-65df-4c9e-8252-4e7353599c7b.png)

![enable cut off time](https://user-images.githubusercontent.com/3954625/139464812-a82b344d-4ae1-47b8-b33a-895ae500e4d5.png)

  
  
## 2. Create metafields
Next, you need to create a **metafield definiton for product**, you will need to use one metafield to set the cut off time for the product.

Go to your store Settings, select **Custom Data** > **Metafields**, then select either "Products" (if the cut off time is same across all variant in product), or "Variants" (if the cut off time is different for each variant in product)

![metafields settings](https://private-user-images.githubusercontent.com/3954625/291310404-b8818693-36fe-45c4-88f2-9be64d7e613c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTEiLCJleHAiOjE3MDI5MDk2MDMsIm5iZiI6MTcwMjkwOTMwMywicGF0aCI6Ii8zOTU0NjI1LzI5MTMxMDQwNC1iODgxODY5My0zNmZlLTQ1YzQtODhmMi05YmU2NGQ3ZTYxM2MucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQUlXTkpZQVg0Q1NWRUg1M0ElMkYyMDIzMTIxOCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyMzEyMThUMTQyMTQzWiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MTUwMzg4M2JjNmYxZDY0YWYyZmUwNGNhMmZiZmVlN2E2MmQ4ZDU3ZmIxOTY2ZWY0ZTE2MTAwNmRjYTFiOTY0MyZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.r-4FoK9XlnBTVNAI1iDxJRqzSsCMaxS-gHowxVhBha8)

Select "**Products** / **Variants**"  , and click **Add definition**.

![products metafield](https://user-images.githubusercontent.com/3954625/139433515-64bb3a3a-9bae-47a5-a0c7-0f28f8c6f2f7.png)

In the defintion, fill in details as below (you can copy paste) : 

Name: Cancellation Cutoff Time

Namespace and key: **cancellable.cutoff_time**
  

For content type, select "**Date and time**"


![metafield definition](https://user-images.githubusercontent.com/3954625/139433517-eaa5afca-2b08-4738-b8b4-a3ff0c5dc3c0.png)

Click "Save", and you should see a definition created as shown below : 

![definition output](https://user-images.githubusercontent.com/3954625/139433519-4e35fc1a-1a37-46db-9bac-dc171f7691f3.png)

## 3. Set cutoff time on product / variant

In your Shopify Admin, go to your product detail page (All products > select your product, or variant),then scroll to bottom until you see "**Metafields**", then click on the "cutoff time" metafield area.

![product metafields](https://user-images.githubusercontent.com/3954625/139433522-6b5e0836-cdeb-4934-9a73-2fc5ef5dde10.png)

Select the cutoff date / time you want for the product, as in after this time, the order containing this product cannot be cancelled.

![set product cutoff time](https://user-images.githubusercontent.com/3954625/139433525-b8b51786-9cca-4181-b217-163cd82ba0aa.png)

Then click "Save" , and repeat this process to other products that you want to set cutoff time for.
