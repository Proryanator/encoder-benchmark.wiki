### Disclaimers

- It is possible that when you go to apply these settings in OBS Studio, or Sunshine's game stream hosting software,
  that the encoder/ffmpeg version being used there may perform different, i.e. most likely worse than this benchmarking
  tool. With that in mind, the author has personal success with applying suggested encoder settings to sunshine and
  seeing a 1 to 1 performance. However your results may vary.

- This tool only tells you whether your host system can encode the video at the given parameters; it does not tell you
  whether the client you intend to stream <b>TO</b> can decode at the same speed. You may find that your client device
  cannot decode the incoming video as fast as it's sent. The Moonlight streaming app has a nice statistics overlay that
  can help you identify if your client is the bottleneck.

- You may find that what works on your machine, does not work on another with similar hardware. This is expected, and is
  why you should run the tool on your machine to get specific results to your setup.

- Your encoder performance in real-life might vary if you play different game genres, or if you have overlays in your
  OBS studio setup.
  It is difficult/impossible to cover all possible inputs when benchmarking video encoding, however this tool does try
  it's best
  to get you 90% of the way there.