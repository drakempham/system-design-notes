# Consistent Hashing

## 1. What is Consistent Hashing?
Consistent hashing is a special technique used in distributed systems to distribute data (like cache keys) evenly across multiple servers. 

Think of it like a circular roulette wheel. Instead of assigning data to a specific bucket based on a rigid formula, both the servers and the data are placed somewhere on the edge of this wheel. Data simply belongs to the first server it encounters when spinning the wheel clockwise.

**Example:** Imagine you have 3 Cache Servers (S0, S1, S2) placed on a circle like numbers on a clock face (S0 at 12, S1 at 4, S2 at 8). If a data key named "profile_pic" lands at 2 o'clock, we move clockwise and assign it to Server S1 (at 4 o'clock).

## 2. The Rehashing Problem (Why we need it)
Normally, systems use a simple formula like `serverIndex = hash(key) % N` (where N is the number of servers) to decide where to store data.
1. **The Problem:** If a server is added or removed, `N` changes.
2. **The Result:** The formula produces completely different results for almost ALL keys.
3. **The Impact:** A massive "storm" of data moving around, causing cache misses and server overloads. Consistent hashing fixes this.

**Example:** You have 4 servers (`N=4`). Key 15 goes to `15 % 4 = 3` (Server 3). If one server crashes, `N` becomes 3. Now Key 15 goes to `15 % 3 = 0` (Server 0). Almost every key gets a new server!

## 3. How does Consistent Hashing work?
Here is the step-by-step process of how data is distributed:

1. **The Hash Ring:** Imagine a hash function's output range (e.g., 0 to 2^160 - 1) as a circle, connecting the end back to the beginning. This is the Hash Ring.
2. **Hash the Servers:** We take the IP address or name of each server and run it through the hash function to place them onto the ring. *(Note: In the basic approach, this random placement does NOT guarantee servers are spaced evenly apart).*
3. **Hash the Keys:** We take the data keys (e.g., a user's ID) and run them through the *same* hash function to place them onto the ring.
4. **Server Lookup (Going Clockwise):** To find out which server holds a specific key, start at the key's position on the ring and move **clockwise** until you hit a server. That server stores the data.

**Example:** We hash `Server_A` and it lands at position 10,000. We hash `Server_B` and it lands at 20,000. We hash the key `User_1` and it lands at 15,000. Moving clockwise from 15,000, the first server we hit is `Server_B` at 20,000. So `Server_B` stores `User_1`.

## 4. Adding or Removing a Server
The biggest advantage of consistent hashing is how gracefully it handles changes:

1. **Adding a Server:** If a new server is added to the ring, you only need to move the keys that fall between the new server and the server immediately before it (anticlockwise). All other keys stay exactly where they are.
2. **Removing a Server:** If a server crashes or is removed, only the keys that belonged to it are moved to the next available server (clockwise). The rest of the system is unaffected.

**Example (Removing):** We have Servers S0, S1, S2. Keys between S0 and S1 belong to S1. If S1 crashes, the keys that belonged to S1 will simply move clockwise to the next server, S2. All keys belonging to S0 and S2 are untouched!

## 5. Virtual Nodes (Solving Uneven Distribution)
The basic hash ring has two problems: partitions between servers might be vastly different sizes, and data might clump together.

1. **What is a Virtual Node?:** Instead of placing `Server A` on the ring just once, we place multiple "Virtual Nodes" for it (e.g., `Server A_1`, `Server A_2`, `Server A_3`) scattered randomly around the ring.
2. **How it helps:** By breaking one physical server into many virtual nodes, the partitions become much smaller and more evenly distributed. 
3. **The Result:** Data load is balanced fairly across all servers. If a server is removed, its load is evenly picked up by all the other servers, instead of dumping everything onto just one neighbor.

**Example:** Instead of placing Server A once, we place `A_1`, `A_2`, `A_3`, `A_4`, `A_5` around the ring. We do the same for Server B and C. Now the ring is populated with 15 mixed nodes. This guarantees that Server A, B, and C will each handle roughly 33% of the data.


Notes Important: There are two things advantage of using is automatic scaling (add or remove servers) and heteorogeneity (server with high capacity has total virtual nodes higher)

## 6. Real-World Applications
Consistent Hashing is widely used in modern distributed systems:

1. **Distributed Caching (Preventing "Cache Storms")**
   - **Memcached:** Uses consistent hashing to decide which server in a cluster stores a specific key-value pair.
   - **Redis Cluster:** While it uses a "Hash Slots" mechanism (16384 slots), the underlying philosophy is a variation of consistent hashing to move data smoothly between nodes.

2. **NoSQL Distributed Databases (Handling Petabytes of Data)**
   - **Apache Cassandra:** Uses a "Ring Architecture." Each node is assigned a range of hash values (tokens). When writing data, Cassandra hashes the Partition Key to determine the correct node.
   - **Amazon DynamoDB:** A pioneer in applying consistent hashing (described in Amazon's famous 2007 whitepaper) to allow seamless, automatic scaling.
   - **Riak:** A distributed Key-Value store based heavily on Dynamo's architecture.

3. **Load Balancers (Sticky Sessions)**
   - **HAProxy & Nginx:** They offer hash-based load balancing (hashing the user's IP or URL). If a backend server crashes, only the users connected to that specific server are reassigned, while others maintain their existing sessions.
   - **Google Maglev:** Google's internal network load balancer uses a custom consistent hashing algorithm to process millions of packets per second with ultra-low latency.

4. **Content Delivery Networks (CDN)**
   - **Akamai & Cloudflare:** Use consistent hashing to distribute content (images, videos) across Edge Cache servers. If an edge server overloads or fails, requests are simply routed to the next closest server on the hash ring instead of fetching everything again from the Origin Server.


---

N = The number of replicas

W = A write quorum of size W. For a write operation to be considered as successful, write operation must be acknowledged from W replicas.

R = A read quorum of size R. For a read operation to be considered as successful, read operation must wait for responses from at least R replicas.

If R = 1 and W = N, the system is optimized for a fast read.

If W = 1 and R = N, the system is optimized for fast write.

If W + R > N, strong consistency is guaranteed (Usually N = 3, W = R = 2).

If W + R <= N, strong consistency is not guaranteed.

Depending on the requirement, we can tune the values of W, R, N to achieve the desired level of consistency.