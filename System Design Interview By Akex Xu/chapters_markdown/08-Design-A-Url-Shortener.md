# CHAPTER 8: DESIGN A URL SHORTENER

<style>
.chapter-shell {
background: linear-gradient(180deg, #f8fbff 0%, #ffffff 100%);
border: 1px solid #dbeafe;
border-radius: 12px;
padding: 16px 18px;
margin: 14px 0;
max-width: 920px;
}
.chapter-shell p,
.chapter-shell li {
line-height: 1.72;
}
.chapter-shell h2,
.chapter-shell h3 {
scroll-margin-top: 18px;
}
.chapter-shell p[align="center"] img {
border: 1px solid #e5e7eb;
border-radius: 10px;
padding: 4px;
background: #ffffff;
box-shadow: 0 1px 2px rgba(15, 23, 42, 0.06);
}
.chapter-note {
background: #eef6ff;
border-left: 4px solid #2563eb;
padding: 10px 12px;
border-radius: 8px;
margin: 12px 0;
}
.step-card {
background: #f9fafb;
border: 1px solid #e5e7eb;
border-radius: 10px;
padding: 8px 12px;
margin: 8px 0 12px;
}
.api-box {
background: #0b1020;
color: #f8fafc;
border-radius: 10px;
padding: 10px 12px;
margin: 8px 0 10px;
font-family: Consolas, "Courier New", monospace;
white-space: pre-wrap;
}
.pill-pros {
display: inline-block;
background: #dcfce7;
color: #166534;
padding: 2px 10px;
border-radius: 999px;
font-weight: 700;
}
.pill-cons {
display: inline-block;
background: #fee2e2;
color: #991b1b;
padding: 2px 10px;
border-radius: 999px;
font-weight: 700;
}
.qa-box {
background: linear-gradient(135deg, #fff8e8 0%, #fff1f2 100%);
border: 1px solid #fbcfe8;
border-radius: 12px;
padding: 12px 14px;
margin: 10px 0 14px;
}
.qa-intro {
color: #7c2d12;
font-weight: 600;
margin-bottom: 8px;
}
.qa-row {
margin: 8px 0;
line-height: 1.55;
}
.qa-candidate {
color: #1d4ed8;
font-weight: 700;
}
.qa-interviewer {
color: #9f1239;
font-weight: 700;
}
.flow-box {
background: #f8fafc;
border: 1px solid #d1d5db;
border-radius: 12px;
padding: 10px 14px;
margin: 10px 0 14px;
}
.flow-list {
margin: 0;
padding-left: 20px;
}
.flow-list.flow-list-number {
padding-left: 22px;
}
.flow-list li {
margin: 8px 0;
line-height: 1.6;
}
.flow-list li strong {
color: #0f766e;
}
.hl {
background: #fef08a;
color: #1f2937;
padding: 0 4px;
border-radius: 4px;
font-weight: 700;
}
.hl-soft {
background: #dbeafe;
color: #0f172a;
padding: 0 4px;
border-radius: 4px;
}
</style>

<div class="chapter-shell">

<div class="chapter-note"><strong>Interview lens:</strong> Focus on scalability tradeoffs, bottleneck identification, and realistic design constraints in design a url shortener.</div>

In this chapter, we will tackle an interesting and classic system design interview question: designing a URL shortening service like tinyurl.

## Step 1 - Understand the problem and establish design scope

 System design interview questions are intentionally left open-ended. To design a well-crafted system, it is critical to ask clarification questions.

<div class="qa-box">
<div class="qa-intro">Clarification dialogue:</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> Can you give an example of how a **URL shortener** work? Interviewer: Assume URL https://www.systeminterview.com/q=chatsystem&c=loggedin&v=v3&l=long is the original URL. Your service creates an alias with shorter length: https://tinyurl.com/ y7keocwj. If you click the alias, it redirects you to the original URL.</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> What is the traffic volume? Interviewer: 100 million URLs are generated per day.</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> How long is the shortened URL? Interviewer: As short as possible.</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> What characters are allowed in the shortened URL? Interviewer: Shortened URL can be a combination of numbers (0-9) and characters (a-z, A Z).</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> Can shortened URLs be deleted or updated? Interviewer: For simplicity, let us assume shortened URLs cannot be deleted or updated. Here are the basic use cases: 1.URL shortening: given a long URL => return a much shorter URL 2.URL redirecting: given a shorter URL => redirect to the original URL 3.High availability, **scalability**, and fault tolerance considerations Back of the envelope estimation • Write operation: 100 million URLs are generated per day. • Write operation per second: 100 million / 24 /3600 = 1160 • Read operation: Assuming ratio of read operation to write operation is 10:1, read operation per second: 1160 * 10 = 11,600 • Assuming the URL shortener service will run for 10 years, this means we must support 100 million * 365 * 10 = 365 billion records. • Assume average URL length is 100. • Storage requirement over 10 years: 365 billion * 100 bytes * 10 years = 365 TB It is important for you to walk through the assumptions and calculations with your interviewer so that both of you are on the same page. 

## Step 2 - Propose high-level design and get buy-in

 In this section, we discuss the API endpoints, URL redirecting, and URL shortening flows. API Endpoints API endpoints facilitate the communication between clients and servers. We will design the APIs REST-style. If you are unfamiliar with restful API, you can consult external materials, such as the one in the reference material [1]. A URL shortener primary needs two API endpoints. 1.URL shortening. To create a new short URL, a client sends a POST request, which contains one parameter: the original long URL. The API looks like this: POST api/v1/data/shorten • request parameter: {longUrl: longURLString} • return shortURL 2.URL redirecting. To redirect a short URL to the corresponding long URL, a client sends a GET request. The API looks like this: GET api/v1/shortUrl • Return longURL for **HTTP** redirection URL redirecting Figure 8-1 shows what happens when you enter a tinyurl onto the browser. Once the server receives a tinyurl request, it changes the short URL to the long URL with 301 redirect.</div>
</div>

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-001.jpg" alt="Chapter 8 figure 1" /></p>

The detailed communication between clients and servers is shown in Figure 8-2.

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-002.jpg" alt="Chapter 8 figure 2" /></p>

One thing worth discussing here is 301 redirect vs 302 redirect.

301 redirect. A 301 redirect shows that the requested URL is “permanently” moved to the long URL. Since it is permanently redirected, the browser caches the response, and subsequent requests for the same URL will not be sent to the URL shortening service. Instead, requests are redirected to the long URL server directly.

302 redirect. A 302 redirect means that the URL is “temporarily” moved to the long URL, meaning that subsequent requests for the same URL will be sent to the URL shortening service first. Then, they are redirected to the long URL server.

Each redirection method has its pros and cons. If the priority is to reduce the server load, using 301 redirect makes sense as only the first request of the same URL is sent to URL shortening servers. However, if analytics is important, 302 redirect is a better choice as it can track click rate and source of the click more easily.

The most intuitive way to implement URL redirecting is to use hash tables. Assuming the hash table stores <shortURL, longURL> pairs, URL redirecting can be implemented by the following: • Get longURL: longURL = hashTable.get(shortURL) • Once you get the longURL, perform the URL redirect.

URL shortening Let us assume the short URL looks like this: www.tinyurl.com/{hashValue}. To support the URL shortening use case, we must find a hash function  fx  that maps a long URL to the hashValue, as shown in Figure 8-3.

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-003.jpg" alt="Chapter 8 figure 3" /></p>

The hash function must satisfy the following requirements: • Each longURL must be hashed to one hashValue. • Each hashValue can be mapped back to the longURL.

Detailed design for the hash function is discussed in deep dive.

## Step 3 - Design deep dive

 Up until now, we have discussed the high-level design of URL shortening and URL redirecting. In this section, we dive deep into the following: data model, hash function, URL shortening and URL redirecting.

Data model In the high-level design, everything is stored in a hash table. This is a good starting point; however, this approach is not feasible for real-world systems as memory resources are limited and expensive. A better option is to store <shortURL, longURL> mapping in a **relational database**. Figure 8-4 shows a simple database table design. The simplified version of the table contains 3 columns: id, shortURL, longURL.

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-004.jpg" alt="Chapter 8 figure 4" /></p>

Hash function Hash function is used to hash a long URL to a short URL, also known as hashValue.

Hash value length The hashValue consists of characters from [0-9, a-z, A-Z], containing 10 + 26 + 26 = 62 possible characters. To figure out the length of hashValue, find the smallest n such that 62^n ≥ 365 billion. The system must support up to 365 billion URLs based on the back of the envelope estimation. Table 8-1 shows the length of hashValue and the corresponding maximal number of URLs it can support.

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-005.jpg" alt="Chapter 8 figure 5" /></p>

When n = 7, 62 ^ n = ~3.5 trillion, 3.5 trillion is more than enough to hold 365 billion URLs, so the length of hashValue is 7.

We will explore two types of hash functions for a URL shortener. The first one is “hash + collision resolution”, and the second one is “base 62 conversion.” Let us look at them one by one.

Hash + collision resolution To shorten a long URL, we should implement a hash function that hashes a long URL to a 7 character string. A straightforward solution is to use well-known hash functions like CRC32, MD5, or SHA-1. The following table compares the hash results after applying different hash functions on this URL: https://en.wikipedia.org/wiki/Systems_design.

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-006.jpg" alt="Chapter 8 figure 6" /></p>

As shown in Table 8-2, even the shortest hash value (from CRC32) is too long (more than 7 characters). How can we make it shorter?

The first approach is to collect the first 7 characters of a hash value; however, this method can lead to hash collisions. To resolve hash collisions, we can recursively append a new predefined string until no more collision is discovered. This process is explained in Figure 8

<div class="flow-box">
<ol class="flow-list flow-list-number">
<li></li>
</ol>
</div>

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-007.jpg" alt="Chapter 8 figure 7" /></p>

This method can eliminate collision; however, it is expensive to query the database to check if a shortURL exists for every request. A technique called bloom filters [2] can improve performance. A bloom filter is a space-efficient probabilistic technique to test if an element is a member of a set. Refer to the reference material [2] for more details.

Base 62 conversion Base conversion is another approach commonly used for URL shorteners. Base conversion helps to convert the same number between its different number representation systems. Base 62 conversion is used as there are 62 possible characters for hashValue. Let us use an example to explain how the conversion works: convert 1115710 to base 62 representation

(1115710 represents 11157 in a base 10 system).

<div class="flow-box">
<ul class="flow-list">
<li><strong>From its name, base 62 is a way of using 62 characters for encoding. The mappings are:</strong> 0-0, ..., 9-9, 10-a, 11-b, ..., 35-z, 36-A, ..., 61-Z, where ‘a’ stands for 10, ‘Z’ stands for 61, etc.</li>
<li>1115710 = 2 x 622 + 55 x 621 + 59 x 620 = [2, 55, 59] -> [2, T, X] in base 62 representation. Figure 8-6 shows the conversation process.</li>
</ul>
</div>

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-008.jpg" alt="Chapter 8 figure 8" /></p>

<div class="flow-box">
<ul class="flow-list">
<li><strong>Thus, the short URL is https:</strong> //tinyurl.com /2TX Comparison of the two approaches Table 8-3 shows the differences of the two approaches.</li>
</ul>
</div>

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-009.jpg" alt="Chapter 8 figure 9" /></p>

URL shortening deep dive As one of the core pieces of the system, we want the URL shortening flow to be logically simple and functional. Base 62 conversion is used in our design. We build the following diagram (Figure 8-7) to demonstrate the flow.

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-010.jpg" alt="Chapter 8 figure 10" /></p>

<div class="flow-box">
<ol class="flow-list flow-list-number">
<li>longURL is the input. 2. The system checks if the longURL is in the database. 3. If it is, it means the longURL was converted to shortURL before. In this case, fetch the shortURL from the database and return it to the client. 4. If not, the longURL is new. A new unique ID (primary key) Is generated by the **unique ID generator**. 5. Convert the ID to shortURL with base 62 conversion. 6. Create a new database row with the ID, shortURL, and longURL. To make the flow easier to understand, let us look at a concrete example.</li>
</ol>
</div>

<div class="flow-box">
<ul class="flow-list">
<li><strong>Assuming the input longURL is:</strong> https://en.wikipedia.org/wiki/Systems_design • Unique ID generator returns ID: 2009215674938. • Convert the ID to shortURL using the base 62 conversion. ID (2009215674938) is converted to “zn9edcu”. • Save ID, shortURL, and longURL to the database as shown in Table 8-4.</li>
</ul>
</div>

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-011.jpg" alt="Chapter 8 figure 11" /></p>

The distributed unique ID generator is worth mentioning. Its primary function is to generate globally unique IDs, which are used for creating shortURLs. In a highly distributed

environment, implementing a unique ID generator is challenging. Luckily, we have already discussed a few solutions in “Chapter 7: Design A Unique ID Generator in Distributed Systems”. You can refer back to it to refresh your memory.

URL redirecting deep dive Figure 8-8 shows the detailed design of the URL redirecting. As there are more reads than writes, <shortURL, longURL> mapping is stored in a cache to improve performance.

<p align="center"><img src="inline_images/chapter-08/chapter-08-img-012.jpg" alt="Chapter 8 figure 12" /></p>

The flow of URL redirecting is summarized as follows: 1. A user clicks a short URL link: https://tinyurl.com/zn9edcu 2. The **load balancer** forwards the request to **web servers**. 3. If a shortURL is already in the cache, return the longURL directly. 4. If a shortURL is not in the cache, fetch the longURL from the database. If it is not in the database, it is likely a user entered an invalid shortURL. 5. The longURL is returned to the user.

## Step 4 - Wrap up

 In this chapter, we talked about the API design, data model, hash function, URL shortening, and URL redirecting.

If there is extra time at the end of the interview, here are a few additional talking points. • **Rate limiter**: A potential security problem we could face is that malicious users send an overwhelmingly large number of URL shortening requests. Rate limiter helps to filter out requests based on **IP address** or other filtering rules. If you want to refresh your memory about rate limiting, refer to “Chapter 4: Design a rate limiter”. • Web server scaling: Since the **web tier** is stateless, it is easy to scale the web tier by adding or removing web servers. • **Database scaling**: **Database replication** and **sharding** are common techniques. • Analytics: Data is increasingly important for business success. Integrating an analytics solution to the URL shortener could help to answer important questions like how many people click on a link? When do they click the link? etc. • Availability, consistency, and reliability. These concepts are at the core of any large system’s success. We discussed them in detail in Chapter 1, please refresh your memory on these topics.

Congratulations on getting this far! Now give yourself a pat on the back. Good job!

## Reference materials

[1] A RESTful Tutorial: https://www.restapitutorial.com/index.html [2] Bloom filter: https://en.wikipedia.org/wiki/Bloom_filter

</div>
