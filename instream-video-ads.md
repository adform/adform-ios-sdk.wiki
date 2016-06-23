# Instream video ads implementation

Adform Advertising SDK can also be used to show instream videos ads.
There are two ways of playing instream video ads with our SDK: 
1. Use SDK player to show content video and ads;
2. Use external (standard iOS or third party) video player to show content video and use the SDK player only to show ads;

## 1. Using SDK player

To implement instream video ads using only SDK player you have to follow these steps:

  1. You must create a `AFVideoPlayerController` and pass the content URL to it. This player will be used to play content video and ads.
```objc
	NSURL *contentVideoURL = [NSURL URLWithString:@"http://www.url.to.your.video.content"];
	self.videoPlayer = [[AFVideoPlayerController alloc] initWithURL:contentVideoURL];
	self.videoPlayer.view.frame = CGRectMake(0, 20, 320, 200);
	[self.view addSubview:self.videoPlayer.view];
```

  2. Set master tags provided by Adform. You may set up up to three master tags one for each ad type: pre-roll, mid-roll and post-roll.
Pre-roll ads are showed before content video, mid-roll ads are displayed during content playback and post-roll ads are shown 
after the content video.
```objc
	self.videoPlayer.preRollMId = kPreRollMasterTagId;
	self.videoPlayer.midRollMId = kMidRollMasterTagId;
	self.videoPlayer.postRollMId = kPostRollMasterTagId;
```

  3. Start the playback.
```objc
	 [self.videoPlayer play];
```

## 2. Using external video player

If you wish to use one of the standard iOS, a third-party or even your own video player you can do so.
To use instream video ads with external video player you need to:

  1. FIrst of all create a video player of you choice. We are going to use AVPlayerViewController for the example.
```objc
	NSURL *contentVideoURL = [NSURL URLWithString:@"http://www.url.to.your.video.content"];
	self.contentVideoPlayer = [AVPlayerViewController new];
	self.contentVideoPlayer.player = [[AVPlayer alloc] initWithURL:contentVideoURL];
```

  2. Then you need to create an instance of the adapter that will be used to connect external player with SDK player.
This adapter is a simple class that implements AFContentPlayback protocol.
Adform Advertising SDK already contains the adapters for standard iOS video players (AVPlayerViewController and MPMoviePlayerController),
so if you are using these players you jsut need to create an instance of AFMPMoviePlayerContentPlayback or AFAVPlayerViewControllerPlayback.
In the example we are going to use AFAVPlayerViewControllerPlayback. If you are using a third-party video player you will need to implement
this adapter yourself, instructions how to do it can be found [here](instream-video-ads#how-to-create-adapter-for-third-party-video-player).
```objc
	AFAVPlayerViewControllerPlayback *playback = [[AFAVPlayerViewControllerPlayback alloc] initWithMoviePlayer:self.contentVideoPlayer];
```

  3. Now it is time to create the AFVideoPlayerController that will be used to display ads on top of external video player.
```objc
	self.adsVideoPlayer = [[AFVideoPlayerController alloc] initWithContainer:self.contentVideoPlayer.view andContentPlayback:playback];
```

  4.  We also need to set master tag ids for ads.
```objc
	self.adsVideoPlayer.preRollMId = kPreRollMasterTagId;
	self.adsVideoPlayer.midRollMId = kMidRollMasterTagId;
	self.adsVideoPlayer.postRollMId = kPostRollMasterTagId;
```

  5. Present AVPlayerViewController and play its content. Thats it.
```objc
	[self presentViewController:self.contentVideoPlayer animated:true completion:nil];
```

### How to create adapter for third-party video player?

To play video ads `AFVideoPlayerController` needs to access the third party video player. To do so `AFContentPlayback` protocol is used used.
This protocol describes interaction between `AFVideoPlayerController` and your video player. To create a custom content playback class you need to:

1. Provide these properties:
  * duration - the duration of content video;
  * currentTime - current time of the video playback, this property must be KVO.
  * mute - identifies if content video player is muted. If your video player cannot be muted, just return false from this property.
  * fullscreen - identifies if video player is playing content in fullscreen mode.
2. Implement these methods:
  * setFullscreen:animated: - enables or disables full screen mode of the content video player.
  * play - starts or resumes content video playback.
  * pause - pauses content video playback.
3. Also, content playback object must post notifications when content playback starts and finishes. 
You need to use these notification names kAFContentPlaybackStartedNotificaiton, kAFContentPlaybackFinishedNotificaiton.

## Ad types

Adform Advertising SDK can show three types of instream video ads: pre-roll, mid-roll and post-roll.

### Pre-roll ads

Pre-roll ads are displayed before the content video. To use this type of ads you need to set pre-roll master tag id on  `AFVideoPlayerController`.
These ads are played only once when user starts the playback of content video, if user replays the video the ad will not be shown again.

```objc
	self.adsVideoPlayer.preRollMId = kPreRollMasterTagId;
```

### Post-roll ads

Post-roll ads are displayed after the content video has finished playing. To use this type of ads you need to set post-roll master tag id on `AFVideoPlayerController`.
These ads are played only once when the content video has finished playing, if user replays the video the ad will not be shown again.

```objc
	self.adsVideoPlayer.postRollMId = kPostRollMasterTagId;
```

### Mid-roll ads

Mid-roll ads are shown in the middle of content video at breakpoints. To use this type of ads you need to set mid-roll master tag id on `AFVideoPlayerController`. Mid-roll ads may be shown multiple times during single video.

```objc
	self.adsVideoPlayer.midRollMId = kMidRollMasterTagId;
```

Breakpoints at which to show ads may be defined in several ways in Adform UI. You can 
display ads at fixed times and time intervals, at time in percentage relative to content duration or at cue points. 
Cue points must be defined not only on UI side but on the SDK player too. Each cue point must have a time offset when an ad should be shown
and an identifier. The identifier is used to connect cue points defined in Adform UI to cue points set to video player.
Example bellow shows you how to set cue points to `AFVideoPlayerController`:

```objc
	AFCuePoint *cuePoint = [[AFCuePoint alloc] initWithTime:30 identifier:1];
	[self.adsVideoPlayer registerCuePoints:@[cuePoint]];
```