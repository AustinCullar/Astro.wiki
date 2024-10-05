[ IN PROGRESS ]
# Overview

If Astro is meant to eventually collect and arbitrate YouTube user data for bot identification, it would be prudent to first identify what information is available via the YouTube Data API.

## The data

Admittedly, the data seems sparse at first glance. The data points available are as follows:

| API Field | Attribute | Description |
| --------- | --------- | ----------- |
| `etag`    | N/A       | A hash to identify the state of the following data (for use in caching purposes)
| `id` | Channel ID | The unique ID of the channel (hash) |
| `snippet.title` | Channel title | A title string that can be modified by the channel owner |
| `snippet.description` | Channel description | A description set by the channel owner |
| `snippet.publishedAt` | Channel creation date | Channel creation date |The date on which the channel was created |
| `snippet.customURL` | Custom URL | TODO |
| `snippet.thumnails` | Channel thumbnails | A list of thumbnail links in various resolutions |
| `snippet.country` | Channel country | The country from which the channel operates |


## Example API response for channel info
```
{
  "kind": "youtube#channelListResponse",
  "etag": "ehWG-1ukYNMDqaoVS6nfAA34bAk",
  "items": [
    {
      "kind": "youtube#channel",
      "etag": "BZxu6F7R5fLW2ZrJT1kRASS7iO8",
      "id": "UC8-VPb0BrTumJCcAk5kKD8w",
      "snippet": {
        "title": "Spookdog",
        "description": "Just a silly dog making silly little videos about Old School Runescape :3\n",
        "customUrl": "@spookdog",
        "publishedAt": "2014-10-08T19:03:52Z",
        "thumbnails": {
          "default": {
            "url": "https://yt3.ggpht.com/sBbVI6AwRB9rjKtUGWw55i-ekfNKE5ckAyuP3G5CSu8X8zogVayH6iEyycjhIPMzpI_DNmYA7g=s88-c-k-c0x00ffffff-no-rj",
            "width": 88,
            "height": 88
          },
          "medium": {
            "url": "https://yt3.ggpht.com/sBbVI6AwRB9rjKtUGWw55i-ekfNKE5ckAyuP3G5CSu8X8zogVayH6iEyycjhIPMzpI_DNmYA7g=s240-c-k-c0x00ffffff-no-rj",
            "width": 240,
            "height": 240
          },
          "high": {
            "url": "https://yt3.ggpht.com/sBbVI6AwRB9rjKtUGWw55i-ekfNKE5ckAyuP3G5CSu8X8zogVayH6iEyycjhIPMzpI_DNmYA7g=s800-c-k-c0x00ffffff-no-rj",
            "width": 800,
            "height": 800
          }
        },
        "localized": {
          "title": "Spookdog",
          "description": "Just a silly dog making silly little videos about Old School Runescape :3\n"
        },
        "country": "US"
      },
      "contentDetails": {
        "relatedPlaylists": {
          "likes": "",
          "uploads": "UU8-VPb0BrTumJCcAk5kKD8w"
        }
      },
      "statistics": {
        "viewCount": "2807024",
        "subscriberCount": "20800",
        "hiddenSubscriberCount": false,
        "videoCount": "357"
      }
    }
  ]
}
```