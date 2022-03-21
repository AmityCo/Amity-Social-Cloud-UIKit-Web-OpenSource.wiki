![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX0mOAVWkotGme0iRzu%2Fuploads%2FUKVGquua4L4CuIqeN7pg%2Fwhole.png?alt=media&token=ae5e521a-af74-4426-b70a-aeae45c1564f)

# Using as a whole feature with the default settings
This is the quickest way to start using the Community feature. All the default logic and navigations have already been defined.

### Usage
First, you need to get your api key and authToken from the authorization server. Then, to render the whole social kit:

```js
import { AmityUiKitProvider, AmityUiKitSocial } from '@amityco/ui-kit';

function MyApp() {
  return (
    <AmityUiKitProvider
      apiKey={...}
      authToken={...}
      userId="myUserId"
      displayName="myUserName"
    >
      <AmityUiKitSocial />
    </AmityUiKitProvider>
  );
}
```
### To render the user feed only:
```js
import { PostTargetType } from '@amityco/js-sdk'
import { AmityUiKitProvider, AmityUiKitFeed } from '@amityco/ui-kit';

function UserFeedPage({ user, isMe }) {
  return (
    <AmityUiKitProvider
  	apiKey={...}
  	authToken={...}
  	userId="myUserId"
  	displayName="myUserName"
    >
  	<AmityUiKitFeed
        targetType={isMe ? PostTargetType.MyFeed : PostTargetType.UserFeed}
        targetId={user.userId}
        showPostCreator={isMe}
      />
    </AmityUiKitProvider>
  );
}
```

# Our Components

### Component customization limitation

Amity UIKit provides already built UI elements on a single page. You can change the appearance such as color and typography in the [global settings](https://docs.amity.co/uikit/web/using-themes). However, the UIKit does not allow you to replace these small components with other views. In addition,  you cannot modify the view hierarchy inside the page.

### Community

* [Community home page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Community-home-page)
     * [Search communities](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Search-communities)
     * [Newsfeed](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Newsfeed)
          * [Global feed](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Newsfeed)
     * [Explore](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Explore)
          * [Recommended communities](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Recommended-communities)
          * [Top trending](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Top-trending-communities)
          * [Categories](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Categories)
* [My community](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/My-Community)
* [Community list by category page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Community-list-by-category-page)
* [Community creation page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Community-creation-page)
* [Community settings](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Community-settings)
     * [Edit Profile page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Edit-Profile-page)
     * [Members](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Members)
     * [Permissions](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Permissions)
* [Community Profile page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Community-Profile-page)
     * [Community feed](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Community-feed)
     * [Media gallery](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Media-gallery)
     * [Community members page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Community-members-page)
          * [Transfer Moderator Role](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Transfer-Moderator-Role)

### Post
* [Post creation](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Post-Creation)
     * [Livestream post](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Livestream-post)
* [Post Edit](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Post-Edit)
* [Post rendering](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Post-rendering)
* [Like button](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Like-button)

### Comment
* [Comments](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Comments)
* [Like button](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Like-button)

### User
* [User profile](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/User-profile)
     * [User feed](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/User-feed)
     * [Media Gallery](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/User-Media-Gallery)
* [User profile edit page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/User-profile-edit-page)
     * [Profile Settings page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Profile-Settings-page)

### Follow/Unfollow
* [Following / Follower user list page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Following---Follower-user-list-page)
* [Follow request page](https://github.com/EkoCommunications/AmityUiKitWeb-OpenSource/wiki/Follow-request-page)