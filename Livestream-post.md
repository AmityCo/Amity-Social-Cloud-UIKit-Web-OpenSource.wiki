See community interaction as it happens in a livestream post.

Out Web UIKit  provides the livestream recording feature that allows you to record livestreams and broadcast simultaneously in real-time. You can also play historical streams when the livestream ends. 

This section describes the livestream viewing feature in detail. Refer to our [Livestream documentation](https://docs.amity.co/video/web/live-stream) to create a livestream in console.

A livestream post can be viewed in the following feeds:

* Community feed
* User feed
* Global feed 
* Content feed

You will be able to see the livestream post and interact with it as soon as the livestreamer starts streaming.

## Creating a livestream post

Creating a livestream can be done in Console. There are two parts before you can create the livestream post. First, create the livestream. You need to have a third-party software installed such as OBS or any livestreaming tool. Then, create the post.

### Create livestream

1. In Console, go to **Livestream** menu.
1. In **Streaming management** page, click **+** button.
1. In **Create new stream** pop-up, provide the title, description, and thumbnail.
1. Click **OK** to submit.
1. In **Streaming management** list, select the stream that you created.
1. In **Streaming details** page, copy the **Server URL**. Paste it in your livestreaming software and start the livestream.

### Create livestream post

1. In Console, go to **Posts** menu.
1. In **Post Management** page, click  and select Livestream Post in the dropdown selection.
1. In **Create livestream post** pop-up, provide the Target type, Target ID, and Stream ID.
     * Target type - can be Content, Community, or User
     * Target ID - community ID or user ID of the community or User where you want to post the livestream
     * Stream ID - search for the streamId value in the stream's **Raw model** in **Streaming details**
1. Click **OK** to submit.

## Viewing a livestream post

### Live

Other viewers can watch your livestreaming while you are simultaneously recording it. They will see a LIVE indicator on the video. 

Tapping the play button in the livestream post will play the video in a full screen mode.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX0mOAVWkotGme0iRzu%2Fuploads%2FwLS8c4ARj81FNQPmg7ZG%2Fpop-up.png?alt=media&token=fca31823-3793-45ed-8ef0-8c441eb49584)

The **LIVE** indicator on the upper left corner of the video indicates that the video is currently streaming while you are watching it.

### Livestream ended

After ending your livestreaming, the playback video may not be available instantly for viewers to see while it is still in the process of producing the playback video. The viewers will see a message that the playback will be available for watching shortly.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX0mOAVWkotGme0iRzu%2Fuploads%2F52NAOfLhgRBgSH5NHW8r%2Fgeenrating%20playback.png?alt=media&token=9b142ee7-2d7e-4196-9c44-ec1afadac37e)

### Playback

When the playback video is already available for viewing, a **RECORDED** indicator is shown on the video post.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX0mOAVWkotGme0iRzu%2Fuploads%2FQCTOCRTGmfJ7yvmE6XPc%2Fplayback.png?alt=media&token=3425285b-0a2d-49ae-bb97-5811aa9c6c77)

### Idle state

The livestream may be in idle state. This happens when you delete the livestream in console or or other issues that will not enable the livestreaming to start. The viewer will see a message that the  stream is currently unavailable.

![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX0mOAVWkotGme0iRzu%2Fuploads%2Ff977mgBsxlULETMwVLSY%2Fidle.png?alt=media&token=39ae4d52-6e77-457c-9d90-40479772d9d2)

### Read-only mode

A livestream post will have the same privacy and access controls as with the other posts. This means that users without the permission, such as those who are not members of the community, won’t be able to view the livestreaming/playback video in a private community. If the community is public, non-members can view the post as read only so they won't be able to interact with it.
![](https://2150428603-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-MX0mOAVWkotGme0iRzu%2Fuploads%2FX0Fy5QZqzDWnVwmXMU2Q%2Freadonly.png?alt=media&token=8d07a182-6d5a-475e-892e-2ae25f6c5920)

