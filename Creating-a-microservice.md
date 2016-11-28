This tutorial has three parts:

- Creating your first microservice
- Orchestrating SOAP services with LoopBack (TBD)
- Publishing your API to Bluemix (TBD)

## Creating your first microservice

- **[Create a new project](#create-a-new-project)**
<br/>A LoopBack project (or "LoopBack app") is a Node.js application that automatically comes with a REST API.  It consists of models, data sources, and you can extend it further by adding Node.js application logic.  For more information see [LoopBack documentation](http://loopback.io/doc/en/lb2/).
- **[Create a new data source](#create-a-new-data-source)**
<br/>A data source connects a project to a back-end data store through connectors.  A project may have any number of data sources.  
- **[Create a new model](#create-a-new-model)**
<br/>A LoopBack model represents a back-end data structure such as a database table.  
A model is a JavaScript object with both Node and REST APIs.
- **[Add properties to the model](#add-properties-to-the-model)**
<br/>A model has one or more properties that represent data fields or records.
- **[Run the project and try out your API](#run-the-project-and-try-out-your-api)**
<br/>You can run your project right in the API Designer and access it via the Microgateway.

### Create a new project

A LoopBack project (or "LoopBack app") is a Node.js application that automatically comes with a REST API.  It consists of models, data sources, and you can extend it further by adding Node.js application logic.  For more information see [LoopBack documentation](http://loopback.io/doc/en/lb2/).

**NOTE**: You need to have internet access to follow this tutorial.

Click to open the projects pane.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/47661bf6-dcd4-4012-89e3-88e1798a029c/00000535.png)

Click to create a new project.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/49cd1820-9446-4242-b978-8cd3d0f7a1f7/00000537.png)

Choose **Create LoopBack Project**.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/4ac5f21a-da69-4cb0-b3c9-6c3aef98717f/00000518.png)

> Will there be help text for this?

- For **Project Template**, choose **empty-server**.
- Enter a display name for your project: "Getting started" or something else if you prefer.
- Click **Browse** and choose the directory in which to create the new project.
- Click **Add**.

API Designer will create a new LoopBack project for you.  It may take a little while because it's installing all your project's dependencies from npm.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/a65a6a38-cfc6-439f-b5cd-ef4828dff90a/00000519.png)

### Create a new data source

A data source connects your microservice to a back-end data store such as a database, a SOAP service, or REST API.  A project may have any number of data sources.

Click here to display all your data sources.  Of course, if you haven't created any data sources yet, you won't see any!

![](http://content.screencast.com/users/RandMck/folders/Jing/media/e9231d8e-9c73-41e4-9a5c-85810f1d2899/00000538.png)

Click to add a new data source.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/cde360b9-85f9-4e12-8900-2c5a776d88fe/00000520.png)

Type a name for your data source.  Enter "gs-datasource" or use something else if you prefer. The click **New**.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/4c23c299-0278-4846-a71e-01f8efb017ee/00000521.png)

For now, leave all the defaults here.  The "in-memory db" connector stores data in memory for development and testing.  Later, you can change this to MongoDB, MySQL, or [any LoopBack data source connector](http://loopback.io/doc/en/lb2/Connectors-reference.html). 

Click to return to the Data Sources view.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/a03a7cc4-4484-40cc-bfe3-c16376d98fa3/00000539.png)

### Create a new model

A LoopBack model represents a back-end data structure such as a database table.
A model is a JavaScript object with both Node and REST APIs.

Click to display the Models view.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/98208e17-d3e5-4edb-9ccd-eda6006c05b5/00000540.png)

Click to add a new model.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/ba88ffb4-7ef2-4eee-ae44-1b3158cab5fd/00000523.png)

Enter the model name.  Type "CoffeeShop" or a different name if you prefer.  

![](http://content.screencast.com/users/RandMck/folders/Jing/media/63b08253-caa2-402a-a809-33d8edf99762/00000541.png)

Connect the model to the data source you just created, "gs-datasource" or the name you provided.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/d37b1aef-e6f0-4b8c-a2b2-ca6ec20679a4/00000542.png)

### Add properties to the model

A model has one or more properties that represent data fields or records.

Click to add a new property to your model.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/c0c562ac-e653-4d81-8ff3-4a457f9f9719/00000524.png)

For **Property Name**, type "name" and select **Required**, which means it must always have a value.
For **Type**, select **string**.

Click to add another property.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/c0c562ac-e653-4d81-8ff3-4a457f9f9719/00000524.png)

For **Property Name**, type "city".  For **Type**, select **string**. 

![](http://content.screencast.com/users/RandMck/folders/Jing/media/ceebcc3e-7abd-4069-bb9d-e0a403e1a45e/00000525.png)

Be sure to save your changes to the model!

![](http://content.screencast.com/users/RandMck/folders/Jing/media/6e76b578-cb57-416c-a326-02995548d6d5/00000526.png)

Click to return to the Models view.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/ecf0cf9a-ea78-4c69-bbb4-d090eda558b6/00000543.png)

### Run the project and try out your API

You can run your project right in the API Designer and access it via the Micro Gateway.

Click to run the project.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/cec33edf-0a9f-4a06-b727-b6975dfcca0e/00000544.png)

API Designer runs your LoopBack project (application) and the Micro gateway locally.  

> NOTE: Although "app" has a specific meaning in APIC context, the UI does refer to the LoopBack project as an "Application" in the bottom "run controls" bar.

To see the live logs, click here.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/23ebb54b-fdd1-4787-b3fd-5d1247478e42/00000545.png)

Click here to test out your API.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/0deb803e-9235-4833-bf71-594b768ce307/00000546.png)

Click to try out a POST operation that adds a new record (model instance).

![](http://content.screencast.com/users/RandMck/folders/Jing/media/124794d6-4037-490a-a24c-2ca43ffb668e/00000549.png)

Scroll down and click **Generate** to generate some dummy data.

Click **Call Operation** to call the POST operation.  If you see an error message, then click the link to open a new browser window,  accept the certificate, and try again.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/d1fe5977-d80a-4a2b-9919-801bffdacf87/00000553.png)

Click to try out a query/GET operation to retrieve the record you just added.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/3cc0f0dd-2177-4b77-ae92-7198b1f805c1/00000551.png)

Scroll down and click to call the operation.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/17c04db8-a06f-4bb7-9899-a1517fd6855a/00000552.png)

After clicking **Call Operation**, scroll down to see the results.

![](http://content.screencast.com/users/RandMck/folders/Jing/media/a798e019-dba6-401b-812d-4f28d377dee6/00000534.png)