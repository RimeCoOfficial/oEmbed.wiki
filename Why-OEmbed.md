http://oembed.com/

# Flickr
- https://www.flickr.com/services/oembed.json?url=http%3A//flickr.com/photos/bees/2362225867/
- https://www.flickr.com/services/oembed.json?url=http%3A//farm4.staticflickr.com/3040/2362225867_4a87ab8baf_b.jpg
- https://www.flickr.com/services/oembed.json?url=http%3A//flic.kr/p/4AK2sc

**Configuration - URL scheme:**
```
*://*.flickr.com/photos/*
*://*.staticflickr.com/photos/*
*://flic.kr/p/*
```

**Response:**
```json
{
  "type":"photo",
  "title":"Bacon Lollys",
  "author_name":"\u202e\u202d\u202cbees\u202c",
  "author_url":"https:\/\/www.flickr.com\/photos\/bees\/",
  "width":"1024",
  "height":"768",
  "url":"https:\/\/farm4.staticflickr.com\/3040\/2362225867_4a87ab8baf_b.jpg",
  "web_page":"https:\/\/www.flickr.com\/photos\/bees\/2362225867\/",
  "thumbnail_url":"https:\/\/farm4.staticflickr.com\/3040\/2362225867_4a87ab8baf_s.jpg",
  "thumbnail_width":75,
  "thumbnail_height":75,
  "web_page_short_url":"https:\/\/flic.kr\/p\/4AK2sc",
  "license":"All Rights Reserved",
  "license_id":0,
  "html":"<a data-flickr-embed=\"true\" href=\"https:\/\/www.flickr.com\/photos\/bees\/2362225867\/\" title=\"Bacon Lollys by \u202e\u202d\u202cbees\u202c, on Flickr\"><img src=\"https:\/\/farm4.staticflickr.com\/3040\/2362225867_4a87ab8baf_b.jpg\" width=\"1024\" height=\"768\" alt=\"Bacon Lollys\"><\/a><script async src=\"\/\/widgets.flickr.com\/embedr\/embedr.js\" charset=\"utf-8\"><\/script>",
  "version":"1.0",
  "cache_age":3600,
  "provider_name":"Flickr",
  "provider_url":"https:\/\/www.flickr.com\/"
}
```

# YouTube
- http://www.youtube.com/oembed?url=http%3A//youtube.com/watch?v=M3r2XDceM6A
- http://www.youtube.com/oembed?url=http%3A//youtube.com/watch?v=M3r2XDceM6A&t=15s
- http://www.youtube.com/oembed?url=http%3A//youtu.be/M3r2XDceM6A

**Configuration - URL scheme:**
```
[http,https]://*.youtube.com/watch?*
[http,https]://*.youtu.be/*
[http,https]://*.youtube.com/embed/* -- extra implement
```

**Response:**
```json
{
  "type": "video",
  "version": "1.0",
  "height": 270,
  "thumbnail_width": 480,
  "provider_url": "http:\/\/www.youtube.com\/",
  "thumbnail_height": 360,
  "width": 480,
  "provider_name": "YouTube",
  "author_name": "ZackScott",
  "author_url": "http:\/\/www.youtube.com\/user\/ZackScott",
  "html": "\u003ciframe width=\"480\" height=\"270\" src=\"http:\/\/www.youtube.com\/embed\/M3r2XDceM6A?feature=oembed\" frameborder=\"0\" allowfullscreen\u003e\u003c\/iframe\u003e",
  "title": "Amazing Nintendo Facts",
  "thumbnail_url": "http:\/\/i.ytimg.com\/vi\/M3r2XDceM6A\/hqdefault.jpg"
}
```