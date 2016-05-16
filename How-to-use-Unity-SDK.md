## 1\. Clone Source Code here

[`https://github.com/CloudBreadProject/CloudBread-Unity-SDK`](https://github.com/CloudBreadProject/CloudBread-Unity-SDK)

## 2\. Import **CloudBread Unity SDK**

Import **CloudBread-Unity-SDK-master – Asset – CloudBread** floder ![Unity CloudBread SDK](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image057.png)

![Unity editor](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image059.png)
As you can see, **CloudBread** menu is appeared

## 3\. Import PostMan files

- CloudBread – CB-PostMan Click!
- [PostMan Collection(2016-03-26 ver.)](https://raw.githubusercontent.com/wiki/CloudBreadProject/CloudBread/20160326-CloudBread.json.postman_collection) Download
- Import PostMan files (`.json.postman_collection`) in your Unity Project ![Unity CloudBread Postman Editor](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image061.png)

## 4\. Generate API, you want to use

Search APIs, you want to use, and **Generate Client File** button Click

## 5\. Change CloudBread Address demo server into your Server

**CloudBread – Resources – CB.Settings** Click

![Unity CloudBread settings](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image063.png)

Here, you can change settings about server address and encrypt keys

## 6\. Call APIs when you want to use

fill data needed when you request Post, Like Next.

```c#
var postData = new CloudBread.CloudBread.PostCBSelGameEvents {
    memberID = "aaa"
};
CloudBread.CloudBread.RequestCBSelGameEvents (postData, callback);
```

You can receive Response data as Callback.

```c#
public void callback(CloudBread.CloudBread.ReceiveCBSelGameEvents[] callbackData)
{
    print (callbackData.ToString ());
}
```
