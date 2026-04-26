# Data Consistency

## 1. What is Data Consistency?
In a system with multiple databases or servers, Data Consistency means ensuring that all parts of the system agree on what the data is. If a user updates their password, every server in the world should eventually know about the new password.

Think of it like a bank account. If you deposit $100 using an ATM, and then immediately check your balance on your phone, you expect the phone to show the new $100. If the phone shows the old balance, the system is "inconsistent".

**Example:** You book the last seat on a flight. Immediately after, someone else tries to book the exact same seat. If the system is consistent, the second person will be told the seat is taken. If inconsistent, the system might accidentally sell the same seat twice!

## 2. Types of Consistency Models
Different systems need different levels of strictness. Here are the main types:

1. **Strong Consistency:** Once a piece of data is updated, any future read request will ALWAYS see the new data. Everyone sees the exact same truth at the exact same time.
2. **Eventual Consistency:** When data is updated, it takes some time to copy it to all servers. For a short period, some users might see the old data, but *eventually*, all servers will catch up and show the new data.
3. **Read-Your-Own-Writes Consistency:** A middle-ground rule. It guarantees that if *you* update a post, *you* will immediately see the update. Other people might still see the old version for a few seconds.

**Examples:**
- **Strong:** Withdrawing money from an ATM. The balance must be exact instantly.
- **Eventual:** Liking a YouTube video. It doesn't matter if your friend in another country sees 1,000 likes instead of 1,001 likes for a few minutes.
- **Read-Your-Own-Writes:** Changing your Twitter bio. You must see the new bio immediately, but it is acceptable if others see the old bio for a few moments.

## 3. How does Consistency work in Distributed Systems?
Here is a step-by-step look at how consistency is managed across multiple servers:

1. **User Makes an Update:** A user sends new data to the main server (often called the Leader or Master).
2. **Synchronous Replication (Strong Consistency):** The Leader copies the data to all backup servers (Followers). It waits until ALL Followers say "Got it!" before telling the user the update was successful. This is slow but perfectly consistent.
3. **Asynchronous Replication (Eventual Consistency):** The Leader saves the data locally, immediately tells the user "Success!", and then copies the data to the Followers in the background. This is very fast, but Followers might be slightly out of date for a moment.

**Example:** Imagine an author (Leader) giving a speech to 5 translators (Followers). 
- **Synchronous:** The author speaks a sentence and waits for all 5 translators to repeat it before moving to the next sentence.
- **Asynchronous:** The author speaks quickly, and the translators just catch up translating as fast as they can while the author continues speaking.

## 4. The CAP Theorem Trade-off
In distributed systems, the CAP theorem states you can only pick two out of three guarantees when things go wrong:
1. **Consistency:** All nodes see the same data at the same time.
2. **Availability:** Every request receives a response (even if it's old data).
3. **Partition Tolerance:** The system keeps working even if the network breaks and servers can't talk to each other.

*Note: In reality, networks always break (Partition), so you usually have to choose between Strong Consistency and High Availability.*

**Example:** Two servers (A and B) lose connection to each other (Partition). A user updates their password on Server A. Another user tries to read the password from Server B. 
- If you prioritize **Consistency**, Server B will refuse to answer the read request because it knows it might have old data.
- If you prioritize **Availability**, Server B will return the old password, keeping the system up but returning inconsistent data.

## 5. When to use which model?
Choosing the right model depends on what you are building:

1. **Use Strong Consistency for:** Financial transactions, billing systems, or booking a single concert seat. Being accurate is more important than being fast.
2. **Use Eventual Consistency for:** Social media likes, YouTube view counts, or updating a profile picture. Being fast and available is more important than perfect, instant accuracy.
