In case you want to pull back items from earlier in the feed:

http://priorityonepodcast.com/category/articles/feed/?paged=3

Code from: https://github.com/square/okhttp/wiki/Recipes

http://stackoverflow.com/questions/15775745/android-mediaplayer-stream-online-mp3-file

 private final OkHttpClient client = new OkHttpClient();

  public void run() throws Exception {
    Request request = new Request.Builder()
        .url("http://publicobject.com/helloworld.txt")
        .build();

    Response response = client.newCall(request).execute();
    if (!response.isSuccessful()) throw new IOException("Unexpected code " + response);

    Headers responseHeaders = response.headers();
    for (int i = 0; i < responseHeaders.size(); i++) {
      System.out.println(responseHeaders.name(i) + ": " + responseHeaders.value(i));
    }

    System.out.println(response.body().string());
  }