### Accessing your Raspberry Pi via SSH Tunnel

[Click here](https://youtu.be/0wn44MbxtZw) for an easy to follow screencast that demonstrates how to do this. Thank you to @ICT Hub for creating and posting this video.

You'll need:
* an Ethernet Cable
* A Raspberry Pi
* A wireless router
* Your wireless router's IP address (usually written on the device)


### Install ruby on your Raspberry Pi

When connected via SSH to your Raspberry Pi, the next step is to make sure you have ruby installed. Ruby's version command (aliased as '-v') should return a version number if ruby is installed on your Raspberry Pi.

```ruby
ruby -v
```

If not, you can install ruby like this:
```bash
sudo apt-get install ruby
```

### Install Bundler on your Raspberry Pi.

If your Raspberry Pi's ruby version is less than 2.3.0, make sure to install a bundler gem that is **less than 2.0**.
```bash
gem install bundler -v '<2.0'
```
Otherwise install bundler as normal
```bash
gem install bundler
```
### Install Thor on your Raspberry Pi.
```bash
gem install thor
```

### You're good to go!
With a version of ruby installed on your Raspberry Pi and these gems installed, you are ready to use Boards to program your Raspberry Pi.