# Content Delivery Network (CDN)

## 1. What is a CDN?
A Content Delivery Network (CDN) is a group of geographically distributed servers. Their main job is to store copies of your website's static content (like images, videos, and stylesheets) closer to your users. 

Think of it like a chain of local grocery stores. Instead of driving to a far-away central warehouse every time you need milk, you can just go to the local store near your house. This saves time and effort.

**Example:** Netflix uses a massive CDN. Their main databases might be in the US, but the video files for "Stranger Things" are cached on CDN servers in Vietnam. When a user in Hanoi watches the show, they download it from the server in Vietnam, not the US.

## 2. How does a CDN work?
Here is the step-by-step process of how a CDN delivers content:

1. **User Makes a Request:** A user in Japan tries to load a website hosted on a main server in the US.
2. **DNS Routing:** The system finds the closest CDN server (also called an "Edge Server") to the user in Japan.
3. **Check the Cache:** The Edge Server checks if it already has a saved copy of the requested file (like a picture).
4. **Cache Hit (Found):** If the file is there, the Edge Server immediately sends it to the user. This is very fast!
5. **Cache Miss (Not Found):** If the file is missing, the Edge Server fetches it from the main US server, saves a copy for next time, and then sends it to the user.

**Example:** When you visit `facebook.com`, the HTML text might come from Facebook's main servers, but the heavy images (like `profile.jpg`) are served by Akamai or Facebook's custom Edge servers located just a few miles from your house.

## 3. Why use a CDN?
Using a CDN provides several major benefits:

1. **Faster Load Times (Reduced Latency):** Because the data travels a shorter distance, web pages load much faster for users around the world.
2. **Lower Server Load:** The main server does not have to handle every single request, preventing it from getting overwhelmed.
3. **High Availability:** If one CDN server goes down, another nearby server can take over.
4. **Better Security:** CDNs can absorb large spikes in traffic, protecting your main server from malicious attacks like DDoS (Distributed Denial of Service).

**Example:** During the World Cup final, millions of people request the live stream at the exact same second. Without a CDN, the central server would immediately crash. With a CDN, the traffic is distributed across thousands of edge servers globally.

## 4. When should you use a CDN?
You should use a CDN when you have:
1. Users located far away from your main server.
2. A lot of static files that do not change often (images, CSS files, JavaScript files, videos).
3. High traffic volumes that might overload a single server.
