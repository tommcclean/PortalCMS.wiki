# How to get started in Portal CMS

Portal CMS has been designed to be really quick and easy to get started with. You only need to setup a few things on your end as Portal CMS will take care of the rest.

## What will you need?
* Windows Server Hosting or Azure App Hosting or a local development machine running Visual Studio 2015 **to** run the Portal CMS source code.
* SQL Server 2012 or later **to** store the content generated in Portal CMS.

## Get Up and Running
1. Fork the Portal CMS Repository and then download or clone it onto your Machine or Server
2. Open the Web.Config file in the **Portal.CMS.Web** Project and change the Database Credentials to consume your SQL Instance.
4. Run the Website and if your Database Credentials are correctly supplied; Portal CMS will automatically create the Database, Schema and Data Seed to give you a working Website.
5. Register your first User Account in order to give it the Administrator role. You can now use all of the standard functionality in Portal CMS like the Page Builder to build pages right away.

## Optional Extra's
1. Portal CMS uses SendGrid for Email Delivery. You can setup a free SendGrid account which gives you 10,000 emails per month. You can configure your credentials within the Portal CMS Settings screen.