This feature allows you to setup different cut-off time (ie. the time which an order containing that product can no longer be cancelled).

## 1. Enable cutoff time in the app
First, You need to enable the cut off time override in **Cancellable app** > **Fulfillment** page

![fulfillment](https://user-images.githubusercontent.com/3954625/139464802-7b675553-65df-4c9e-8252-4e7353599c7b.png)

![enable cut off time](https://user-images.githubusercontent.com/3954625/139464812-a82b344d-4ae1-47b8-b33a-895ae500e4d5.png)

  
  
## 2. Create metafields
Next, you need to create a **metafield definiton for product**, you will need to use one metafield to set the cut off time for the product.

Go to your store Settings, select **Metafields**.
![metafields settings](https://user-images.githubusercontent.com/3954625/139433494-8ef2cd85-27a3-4410-9a96-fe66c02f779f.png)

Select "**Products**"  , and click **Add definition**.

![products metafield](https://user-images.githubusercontent.com/3954625/139433515-64bb3a3a-9bae-47a5-a0c7-0f28f8c6f2f7.png)

In the defintion, fill in details as below (you can copy paste) : 

Name: Cancellation Cutoff Time

Namespace and key: **cancellable.cutoff_time**
  

For content type, select "**Date and time**"


![metafield definition](https://user-images.githubusercontent.com/3954625/139433517-eaa5afca-2b08-4738-b8b4-a3ff0c5dc3c0.png)


