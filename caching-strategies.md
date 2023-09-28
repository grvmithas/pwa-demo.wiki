1. **on demand cache** save to cache on some event handler, like caching an article on button click

`
function onSaveButtonClicked(event) {
  if ('caches' in window) {
    caches.open('user-requested')
      .then(function (cache) {
        cache.add('https://httpbin.org/get');
        cache.add('/src/images/main-image-sm.jpg');
      });
  }
}
`

2. **offline fallback page using caching** if page is offline and the request doesn't match the cached page, we can add a fallback page in the catch block of serviceworker fetch event. Notice catch block of below snippet

`
self.addEventListener("fetch", event => {
    event.respondWith(
        caches.match(event.request).then(cacheRes => {
            if (cacheRes) {
                return cacheRes
            }
            else {
                return fetch(event.request).then(res => {
                    return res
                }).catch(e => {
                    return caches.open(STATIC_CACHE_VERSION).then(cache => cache.match('/offline.html'))
                })
            }
        }).catch(e => fetch(event.request))
    )
});
`

3. **Cache with Network fallback** 

**pro:** network call happens only when resource not found in cache

**con** can result for obsolete resources, shouldnt be used for api calls where data keeps changing frequently.

`
self.addEventListener("fetch", event => {
    event.respondWith(
        caches.match(event.request).then(cacheRes => {
            if (cacheRes) {
                return cacheRes
            }
            else {
                return fetch(event.request).then(res => {
                    const clonedRes = res.clone()
                    caches.open(DYNAMIC_CACHE_VERSION).then(cache => {
                        console.log("inside dynamic cache")
                        // put unlike add, needs us to pass the url and res
                        //  cache.put(event.request.url, clonedRes) // cloning since req can be used only once
                    })
                    return res
                }).catch(e => {
                    return caches.open(STATIC_CACHE_VERSION).then(cache => cache.match('/offline.html'))
                })
            }
        }).catch(e => fetch(event.request))
    )
});
`

4. **Cache only** relies only on cache, doesnt return fallback network, can be used to cache static assets which can always be served from cache
 
`
self.addEventListener("fetch", event => {
    event.respondWith(
        caches.match(event.request))
});
`
