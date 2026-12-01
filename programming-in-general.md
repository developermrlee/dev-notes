# HTTP response headers
An HTTP response is what a server sends back when your browser or app makes a request. Status line (HTTP/1.1 200 OK), Headers (key-value lines with information about the response), and Body (the actual content HTML, JSON, an image, etc.). Headers hold metadata.

# How do security headers work
A security header is an HTTP response header sent by the web server with a page that provides instructions that help the browser process that page more securely.

# In-Memory cache new Map vs Redis
An in-memory `Map` stores cached values inside the running app process. It expires after the configured TTL. It's fast and needs no separate service, but the cached data disappears when the process restarts and isn't shared with other app instances. \
Redis is a separate, network-accessible data store. Multiple app instances can use the same cache, so they can share cached results and invalidations. The tradeoffs are extra infrastructure and network calls; Redis data isn't necessarily permanent-it depends on its configuration.

# Singleton style pattern (Related to uwp-common FeatureService class)
A singleton is a design pattern where code shares one instance of a class instead of creating a new one each time. Here, `getInstance()` lazily creates and caches a `FeatureService`the first time it's called, then returns that same cached object on later calls. 

It's "singleton-style"rather than strictly enforced: the constructor is public, so code can still create additional instance with `new FeatureService(...)`.constructor.