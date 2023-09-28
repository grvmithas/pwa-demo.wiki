1. **on demand cache** save to cache on some event handler, like caching an article on button click

```javascript
function onSaveButtonClicked(event) {
  if ('caches' in window) {
    caches.open('user-requested')
      .then(function (cache) {
        cache.add('https://httpbin.org/get');
        cache.add('/src/images/main-image-sm.jpg');
      });
  }
}
```

2. **offline fallback page using caching** if page is offline and the request doesn't match the cached page, we can add a fallback page in the catch block of serviceworker fetch event. Notice catch block of below snippet

```javascript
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
```

3. **Cache with Network fallback** 

**pro:** network call happens only when resource not found in cache

**con** can result for obsolete resources, shouldnt be used for api calls where data keeps changing frequently.

```javascript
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
```

4. **Cache only** relies only on cache, doesnt return fallback network, can be used to cache static assets which can always be served from cache
 
```javascript
self.addEventListener("fetch", event => {
    event.respondWith(
        caches.match(event.request))
});
```



*************************************************************


Caching strategies in service workers are techniques used to control how web resources are cached and retrieved when a web application is offline or when optimizing performance. These strategies help improve the user experience by reducing the need to fetch resources from the network, thereby speeding up page loading times. There are several common caching strategies used in service workers, each with its own use case:

1. **Cache First Strategy**:
   - **Use Case**: This strategy is suitable for static assets that rarely change, such as CSS files, JavaScript libraries, and images. Once these resources are cached, the service worker serves them directly from the cache, reducing the need to make network requests.
   - **Implementation**:
     ```javascript
     self.addEventListener('fetch', event => {
         event.respondWith(
             caches.match(event.request).then(response => {
                 return response || fetch(event.request);
             })
         );
     });
     ```

2. **Network First Strategy**:
   - **Use Case**: Use this strategy for resources that need to be up-to-date and where fresh data is critical, such as API requests or news articles. It attempts to fetch the resource from the network first and falls back to the cache if the network request fails.
   - **Implementation**:
     ```javascript
     self.addEventListener('fetch', event => {
         event.respondWith(
             fetch(event.request)
                 .then(response => {
                     // Cache the fresh response for later use
                     const clonedResponse = response.clone();
                     caches.open(CACHE_NAME).then(cache => {
                         cache.put(event.request, clonedResponse);
                     });
                     return response;
                 })
                 .catch(() => {
                     // If network request fails, serve from cache
                     return caches.match(event.request);
                 })
         );
     });
     ```

3. **Cache Only Strategy**:
   - **Use Case**: Use this strategy for resources that are not expected to change during the lifetime of the service worker. It serves resources directly from the cache and does not make any network requests.
   - **Implementation**:
     ```javascript
     self.addEventListener('fetch', event => {
         event.respondWith(caches.match(event.request));
     });
     ```

4. **Network Only Strategy**:
   - **Use Case**: This strategy is used when real-time data is required, and there's no need to cache resources. It bypasses the cache entirely and always fetches resources from the network.
   - **Implementation**:
     ```javascript
     self.addEventListener('fetch', event => {
         event.respondWith(fetch(event.request));
     });
     ```

5. **Stale-While-Revalidate Strategy**:
   - **Use Case**: This strategy is suitable for resources that can be served from cache immediately while a network request is made in the background to update the cache with fresh data. It balances performance with up-to-dateness.
   - **Implementation**:
     ```javascript
     self.addEventListener('fetch', event => {
         event.respondWith(
             caches.open(CACHE_NAME).then(cache => {
                 return cache.match(event.request).then(cachedResponse => {
                     const fetchPromise = fetch(event.request).then(networkResponse => {
                         // Update the cache with the fresh response
                         cache.put(event.request, networkResponse.clone());
                         return networkResponse;
                     });
                     return cachedResponse || fetchPromise;
                 });
             })
         );
     });
     ```

6. **Cache, then Network Strategy**:
   - **Use Case**: Use this strategy for scenarios where you want to serve the cached resource while simultaneously updating it with the latest data from the network. This is often used for background synchronization.
   - **Implementation**:
     ```javascript
     self.addEventListener('fetch', event => {
         event.respondWith(
             caches.open(CACHE_NAME).then(cache => {
                 return cache.match(event.request).then(cachedResponse => {
                     const networkFetch = fetch(event.request).then(networkResponse => {
                         // Update the cache with the latest data from the network
                         cache.put(event.request, networkResponse.clone());
                         return networkResponse;
                     });

                     // Serve the cached response immediately
                     return cachedResponse || networkFetch;
                 });
             })
         );
     });
     ```

These caching strategies can be combined and customized to suit your specific use case, providing you with control over how your web application handles resource caching and network requests to optimize performance and offline functionality.
