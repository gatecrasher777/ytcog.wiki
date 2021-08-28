Details, details, details...

## Video/Download options

An object with the following properties:

#### Required:

    id:  (11 character string) the video id.

#### Optional:

    cookie:        (string) your current YouTube cookie (optional but recommended).  

    userAgent:     (string) your browser's user agent string (optional - if omitted the library will pick one for you).  

    published:     (number) Optional published timestamp (used internally).   

    path:          (string) path to your download folder - defaults to the current directory.

    filename:      (string) your custom filename, do not include an extension. The default filename format is author_title_videoId_resolution.container.  

    container:     (string) your desired media container: 
                   'any' allows either mp4 (h264 with aac) or webm (vp9 with opus)
                   'mp4' prefers mp4 codecs over webm codecs
                   'webm' prefers webm codecs over mp4 codecs, and 
                   'mkv' uses preferred streams regardless of codecs (default). 
                         note: 'mkv' also allows mkv (vp9 with aac) or mkv (mp4 with opus). 

    videoQuality:  (string) your desired video quality: 'highest', '1080p' (default), '720p', '480p', 'medium', '360p', '240p', '144p', 'lowest', 'none' (audio only).  

    audioQuality:  (string) your desired audio quality: 'high', 'medium' (default), 'low', 'none' (video only).  

    mediaBitrate:  (string) when comparing bitrates of streams of equal resolution/quality choose 'highest' (default) or 'lowest'.  

    videoFormat:   (number) choose a specific video stream (default: -1 uses above options to rank and select video streams).  

    audioFormat:   (number) choose a specific audio stream (default: -1 uses above options to rank and select audio streams).  

    progress:      (function) provide a download progress callback. 

The progress callback, if provided, should accept two arguments, a percentage completion indicator 0-100, and the number of bytes downloaded since the last progress update. For example:
```js
let bytesDownloaded = 0;
await video.download({
    progress: (prog,size)=>{
        bytesDownloaded+=size;
        process.stdout.write(`Progress ${Math.floor(prog)}%\r`);
    } 
});
console.log(`\nTotal bytes downloaded: ${bytesDownloaded}`);
```

## search options

An object with the following properties:

#### Required:  

    query:         (string) your search term.  

#### Optional:  

    period:        (string) the focus period of the search: 'hour', 'day' (default), 'week', 'month', 'year' or 'any'.  

    order:         (string) the order in which YouTube delivers the results:  'relevance' (default), 'age', 'views', 'rating'.  

    duration:      (string) the length of returned videos: any (default), short (<4 mins), long (>20 mins).  

    quantity:      (number) the desired number of results. If available the actual number of results will match or exceed this number (default: 100).    


## Channel options

#### Required:  

    id:            (24 character string commencing with 'UC') the channel id;  

#### Optional:  

    order:         (string) the order in which YouTube delivers the results: 'new' (default), 'old', 'views', 'about' (collects channel metadata).  

    quantity:      (number) the desired number of videos. If available the actual number of results will match or exceed this number. (default: 60)  


## General class methods

To return an object of fetched metadata:  

```js
let info = object.info(exclusions);
```
where exclusions is an array of field names to ignore.  

To update class options before performing another fetch on an existing object:
```js
object.updateOptions(newOptions);
```

## General object properties

    object.status       (string) The result of the last fetch(), continued() or download() operations: Either OK,NOK or ERROR
    object.reason       (string) The reason for status NOK or ERROR.
    object.updated      (number) Timestamp of last fetch.
    object.data         (string) or [(string)] The raw YouTube data fetched.
    object.transferred  (number) Cumulative number of bytes of incoming data (compressed with gzip). 

## Collected metadata and media properties

### Session

    session.context     (object) Information YouTube collects about you. Required by all innertube requests.
    session.key         (string) The innertube api key. Required by all innertube requests. 
    session.sts         (string) Signature timestamp of the current player. 
    session.id_token    (string) An identifier not currently used by ytcog but can be used for direct watch html requests as a 'x-youtube-identity-token' header.
    session_token       (string) A YouTube session identifier not currently used by ytcog but which is used in some direct post requests.
    session.playerUrl   (string) Url of the current player associated with the session. 
    session.loggedIn    (boolean) Boolean of whether you are considered to be logged in or out of YouTube. It is recommended to be logged in.

### Search

    search.videos       (array) Video class objects fetched by fetch() and continued() methods.
    search.quantity     (number) The number of video results collected
    search.page         (number) The maximum page number of collected data.

### Channel

    channel.videos      ([Video]) Array of video objects fetched by fetch() and continued() methods.
    channel.views       (number) Number of channel views
    channel.subscribers (number) Number of subscribers
    channel.joined      (number) Timestamp of when the channel began
    channel.profiled    (number) Timestamp of last profile (order:'about') fetch
    channel.latest      (number) Timestamp of latest video published collected.
    channel.author      (string) Displayed name of channel
    channel.description (string) Description of channel
    channel.thumbnail   (string) Thumbnail url of the channel logo/avatar
    channel.country     (string) Country of origin of the channel
    channel.tags        ([strings]) Array of tags to identify the channel contents
    channel.quantity    (number) The number of video results collected
    channel.page        (number) The maximum page number of collected data. 

### Video

    video.channel       (string) The video's channel id
    video.duration      (number) The duration of the video in seconds.
    video.expiry        (number) The lifespan in seconds of the video streams collected
    video.views         (number) The number of views received by the video
    video.rating        (number) The rating of the video (1 to 5 or -1 if no ratings given)
    video.published     (number) Timestamp of published time (if known or 0)
    video.downloaded    (number) Timestamp of when you completed downloading the video (or 0).
    video.canEmbed      (boolean) The video can be watched embedded on 3rd party html page.
    video.isLive        (boolean) The video is a live event.
    video.title         (string) The title of the video.
    video.category      (string) The YouTube category of the video (ie sport, games, people & blogs etc.)
    video.description   (string) The description of the video.
    video.author        (string) The display name of the video author.
    video.channelThumb  (string) Thumbnail url of the channel logo
    video.country       (string) Country of origin of the channel
    video.fn            (string) The filepath of the downloaded video (or an empty string)
    video.keywords      ([string]) An array of keywords to identify the video contents
    video.storyBoards   ([object]) A user friendly extraction of the storyboard images 
    video.videoStreams  ([object]) A user friendly extraction of the video streams with urls deciphered/encoded ready for download.
    video.audioStreams  ([object]) A user friendly extraction of the audio streams with urls deciphered/encoded ready for download.
    video.formats       ([object]) An array of the original json streams
    video.cancelled     (boolean) Whether the current download has been cancelled.
    video.streamInfo    (object) A convenient object that gives index numbers and concise stream information for easy stream selection.
    video.hasMedia      (boolean) Whether media streams are available.
    video.timeToExpiry  (number) The number of seconds left before the media streams expire.

NB Timestamps are milliseconds since the Epoch (00:00:00 GMT on 1 Jan 1970)

## Player methods

Session, Search, Channel and Video objects all use the Player object to make valid https requests. Principally, this is via the following methods:

```js
session.player.adapt(stream);
``` 
If the stream has a signatureCipher field, it will be deciphered into a valid url. Additionally if the stream.url contains an "n" parameter it will be encoded to ensure fast downloading (without it downloading/streaming can be randomly slow < 75Kb/s). 

```js
session.player.decipherFn(sig);
```
Deciphers the ciphered signature.

```js
session.player.ncodeFn(n);
```
Encodes the stream url's n parameter.

```js
session.idhashFn(id);
```
Creates the SAPISIDHASH strings required for logged-in innertube requests, where id is the SAPISID cookie.

Note the above three functions are created at runtime from YouTube supplied javascript and can differ from session to session.
