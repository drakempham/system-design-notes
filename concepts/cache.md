# Caching

## 1. What is Caching?
Caching is the process of storing a copy of frequently used data in a temporary, very fast storage layer (called a Cache). 

Think of it like keeping your most-used tools on your desk instead of in the garage. When you need a tool, you can grab it instantly from your desk without walking all the way to the garage.

**Example:** A news website caching its front page. Since the top headlines are read by millions of people but only change a few times an hour, generating the HTML page once and storing it in a Redis cache prevents the database from doing the exact same work millions of times.

## 2. How does Caching work?
Here is the step-by-step process of how a basic cache system operates:

1. **Receive Request:** The application asks for a piece of data (e.g., a user's profile).
2. **Check the Cache:** The system looks in the fast cache memory first.
3. **Cache Hit:** If the data is found in the cache, it is returned immediately. This is super fast.
4. **Cache Miss:** If the data is NOT found, the system goes to the slower main Database to get it.
5. **Update the Cache:** After fetching from the database, the system saves a copy in the cache so it will be there for the next time.
6. **Return Data:** The data is finally returned to the application.

**Example:** You view your Twitter profile. Twitter checks Redis (Cache). Cache Miss! It goes to MySQL (Database), gets your tweets, saves a copy in Redis, and shows it to you. The next time you (or anyone else) view your profile, it's a Cache Hit from Redis—instant loading.

## 3. Common Caching Strategies
Depending on how you want to read and write data, you can use different strategies:

1. **Cache-Aside (Lazy Loading):** The application checks the cache first. If it's empty, the application reads from the database and updates the cache itself. It only caches what is actually requested.
2. **Write-Through:** Every time you write data to the database, you simultaneously write it to the cache. This ensures the cache is always up-to-date, but it makes writing data slightly slower.
3. **Write-Behind (Write-Back):** You write data ONLY to the cache initially. Later, in the background, the cache saves the data to the main database. This is very fast for writing but risks data loss if the cache crashes before saving.

**Example:** 
- **Cache-Aside:** Loading a user's avatar.
- **Write-Through:** Changing a password (you want it instantly updated everywhere).
- **Write-Behind:** A YouTube view counter. The counter updates fast in the cache, and every 10 seconds, it syncs the final number to the database.

## 4. Cache Eviction Policies
Caches have limited space. When the cache gets full, it needs rules to decide which old data to throw away:

1. **LRU (Least Recently Used):** Throws away the data that hasn't been accessed for the longest time. This is the most common method.
2. **LFU (Least Frequently Used):** Throws away the data that is requested the least number of times overall.
3. **FIFO (First In, First Out):** Throws away the oldest data in the cache, regardless of how often it is used.

**Example:** Your cache holds 100 products. Product A hasn't been viewed in 3 days. Product B was just viewed 5 minutes ago. Under the **LRU** policy, when the cache is full and Product C comes in, Product A will be deleted to make room.

## 5. When should you use Caching?
You should use caching when:
1. You have data that is read very often but rarely changes.
2. Getting the data is slow or expensive (e.g., complex database queries or external API calls).
