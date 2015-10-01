# Frequently Asked Questions

## I can retrieve catalogs and playlists, but nothing will play!
This can happen if you either use https and a self-signed certificate or some kind of weird proxy.

For playback, the foobar2000 internal HTTP client will be used (because streaming is a foobar core feature).
This client will refuse to accept self-signed or invalid certificates - so streaming will not work.

There are 2 workarounds for that:
- Install your root CA certificate to the trusted CAs in windows
- Use foobar2000 1.3.9 beta 3 or higher

Installing the CA in windows will not be described here. Use [Google](http://www.google.com) if you want to try that.
Anyway, this solution also didn't work for me (but for others afaik).

If you use foobar2000 1.3.9 beta 3 or higher, you can add URLs to a whitelist where invalid certificates will be accepted by foobar.
You can add URLs in File -> Preferences -> Advanced -> Networking -> "Suppress HTTPS certifcate checks for domain".

If it is still not working, be sure that the proxy usage is correctly configured for foobar2000 (check File -> Preferences -> Networking).

Sometimes foobar2000 still refuses to play (especially when using a proxy). If this happens, you out of luck.
This problem is somewhere in foobar2000 itself, I cannot fix it, sorry :disappointed: 

