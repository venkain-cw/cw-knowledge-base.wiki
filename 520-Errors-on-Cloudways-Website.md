**Problem:**

The Developers and Marketing individuals seem to end up with 520 http error while accessing the Cloudways website.
Actually this 520 is coming from Cloudflare and not from origin server.
The web server ends up answering:

"Web server is returning unknown error"
 ![Error ScreenShot](https://i.imgur.com/nMgFejE.png)

**Analysis:**

As per [Cloudflare Documentation](https://support.cloudflare.com/hc/en-us/articles/115003011431-Troubleshooting-Cloudflare-5XX-errors#520error), following are some reasons for this:
- Origin web server application crashes
- Cloudflare IPs not allowed at your origin
- Headers exceeding 16 KB (typically due to too many cookies)
- An empty response from the origin web server that lacks an HTTP status code or response body
- Missing response headers or origin web server not returning proper HTTP error responses

As it was limited to only some people who hit the site frequently, mostly the devs/marketing people who work with wp-admin, we analyzed 
that this happens due session timeout, and the state cookies seems to pile up and not getting deleted even though the cookies have a timeout. At least the problem is related to cookies getting piled up and not deleted when a new state cookie is created.

**Resolution:**

The issue got disappeared when they were asked to clear their browser cookies for cloudways.com so that they get rid of old cache and dead cookies in their browser. Also to be on safe side we also increased the nginx cookie size from 4k to 8k.