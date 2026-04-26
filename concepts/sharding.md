# Database Sharding

## 1. What is Sharding?
Sharding is a method of splitting a single, massive database into multiple smaller, more manageable databases. Each of these smaller databases is called a "Shard", and they are usually hosted on separate servers.

Think of it like a library. If you have too many books for one building, you might build three separate libraries: one for books A-H, one for I-P, and one for Q-Z. This is sharding.

**Example:** A popular game has 100 million players, and a single database server cannot hold all the profiles or handle the traffic. By sharding the database across 10 servers, each server only handles 10 million players, keeping the system fast and stable.

## 2. How does Sharding work?
Here is the step-by-step process of how a sharded system handles data:

1. **Define a Shard Key:** You pick a specific piece of data to use as the deciding factor (e.g., the User ID).
2. **Apply Routing Logic:** When a request comes in (like saving a new user), the system looks at the Shard Key and uses a formula to decide where it belongs.
3. **Route the Request:** The system forwards the request to the specific server (Shard) that holds that piece of data.
4. **Store/Retrieve Data:** The data is saved to or read from that specific Shard. The rest of the Shards do nothing.

**Example:** You choose `User_ID` as the Shard Key. When `User 1500` tries to log in, the routing logic calculates that User 1500 belongs on Shard B. It routes the login request directly to Shard B, ignoring Shard A and Shard C completely.

## 3. Common Sharding Strategies
There are different ways to decide which data goes to which Shard:

1. **Range-Based Sharding:** Data is divided by a range of values. For example, User IDs 1 to 10,000 go to Shard 1; IDs 10,001 to 20,000 go to Shard 2.
2. **Hash-Based Sharding:** You pass the Shard Key through a math function (a hash). The result tells you the Shard number. This helps spread data very evenly across all servers.
3. **Directory-Based Sharding:** You create a special lookup table (a directory). The system checks this table to find exactly which Shard holds the data for a specific Shard Key.

**Example:**
- **Range-Based:** Shard 1 holds users born in 1990-1995. Shard 2 holds users born in 1996-2000.
- **Hash-Based:** `hash(User_ID) % 4`. If the result is 3, the data goes to Server 3.
- **Directory-Based:** A routing database maps that `Tenant_Apple` is on Shard 5, and `Tenant_Google` is on Shard 2.

## 4. Why use Sharding?
Sharding is used when a system gets incredibly large:

1. **Massive Storage:** It allows you to store far more data than a single hard drive or server could ever hold.
2. **High Performance:** Because queries are spread out over many servers, the system can handle many more reads and writes at the exact same time.
3. **Higher Availability:** If one Shard goes down, the rest of the Shards (and the users on them) are still completely fine and working.

**Example:** If Shard 2 (which holds 10% of your users) crashes, 90% of your users on other Shards can still log in, buy things, and use the app normally. This is much better than a single database crashing and bringing down the entire app!

## 5. Challenges of Sharding
Sharding is very complex and introduces several problems:

1. **Complex Joins:** It is very difficult and slow to join data together if it lives on two completely different servers.
2. **Uneven Distribution (Hotspots):** If you choose a bad Shard Key (e.g., sorting by Country, and 90% of your users are from the US), one server will do all the work while the others sit empty.
3. **Complicated Setup:** Managing backups, schema changes, and routing logic across multiple databases requires a lot of engineering effort.

**Example (Complex Join):** Finding "All orders made by User X" is fast because they are on one shard. But finding "The top 10 selling products across ALL users" requires querying every single shard separately and combining the results in code, which is slow and complicated.
