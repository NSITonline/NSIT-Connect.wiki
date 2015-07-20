#Feed

* [ChooseFeedItems.java](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/nsit/app/com/nsitapp/ChooseFeedItems.java)

* [CustomList.java](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/nsit/app/com/nsitapp/CustomList.java)

* [MyFeedList.java](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/nsit/app/com/nsitapp/MyFeedList.java)

* [Description.java](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/nsit/app/com/nsitapp/Decsription.java)

* [FinalFeed.java](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/nsit/app/com/nsitapp/FinalFeed.java)

* [Home.java](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/nsit/app/com/nsitapp/Home.java)

* [ImageActivity.java](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/nsit/app/com/nsitapp/ImageActivity.java)

The Home and MyFeed Module consists of :
* Fetching the posts of corresponding Facebook page using [Facebook Graph API](https://developers.facebook.com/docs/graph-api/using-graph-api/v2.4) 
* Showing detailed description, image, number of likes and created date of the post.
* Show high quality image.

###1. Fetching the posts
The Facebook posts are fetched by creating an Http GET Request to Facebook Graph API in an async task. This gives 10 posts.


```java
    private class DownloadWebPageTask2 extends AsyncTask<String, Void, String> {
        String id;
       ...
        @Override
        protected String doInBackground(String... urls) {

            Log.e("Yo", "Started");
            String URL;
            URL = "https://graph.facebook.com/"+id+"/feed?limit=10&fields=picture,shares,message,object_id,link,created_time,comments.limit(0).summary(true),likes.limit(0).summary(true)&access_token=" + Val.common_access;
            Log.e("this2",URL);
            HttpClient Client = new DefaultHttpClient();
            HttpGet httpget = new HttpGet(URL);
            ResponseHandler<String> responseHandler = new BasicResponseHandler();
            try {
                text2 = Client.execute(httpget, responseHandler);
            } catch (IOException e) {
                e.printStackTrace();
            }

            return null;
        }
       ...
     }

```
The next 10 posts can be obtained by calling the url in "next" field of the JSON response.

###2. Displaying required information

A Http GET request is executed and the response is stored in the variable 'text2'. The response of JSON format is given as something like [this](http://www.jsoneditoronline.org/?id=ef9d39ee83bc56e4a22d1b88837e7eb9).

The JSON string is then parsed to get the required fields and the values are added to the lists.(in postexecute of function of DownloadWebPageTask).
These are then displayed in proper format by the [list view adapters](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/nsit/app/com/nsitapp/CustomList.java)

###3. Displaying high quality image

To fetch high quality image from facebook graph api, the http get request is made to the following url :

    https://graph.facebook.com/_object_id_?fields=images&access_token=_access_token_
which gives json response in [this](http://www.jsoneditoronline.org/?id=4f17779c2504412b431c7ad9079b20d8) format.
The image url of reuired image resolution is then obtained.
The final high quality image is shown in [Image Activity](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/nsit/app/com/nsitapp/ImageActivity.java) using [this](https://github.com/MikeOrtiz/TouchImageView).The widget used to display image is [TouchImageView](https://github.com/Swati4star/NSIT-App-v2/blob/master/app/src/main/java/functions/TouchImageView.java) which provide gestures to zoom and unzoom the image.