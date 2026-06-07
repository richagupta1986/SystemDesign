# CHAPTER 11: DESIGN A NEWS FEED SYSTEM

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

<div class="chapter-note"><strong>Interview lens:</strong> focus on tradeoffs in <span class="hl">fanout strategy</span>, <span class="hl">cache design</span>, and <span class="hl">read/write path scaling</span>.</div>

In this chapter, you are asked to design a news feed system. What is news feed? According to
the Facebook help page, “News feed is the constantly updating list of stories in the middle of
your home page. News Feed includes status updates, photos, videos, links, app activity, and
likes from people, pages, and groups that you follow on Facebook” [1](#ref-1). This is a popular
interview question. Similar questions commonly asked are: design Facebook news feed,
Instagram feed, Twitter timeline, etc.

<p align="center"><img src="inline_images/chapter-11/chapter-11-img-001.jpg" alt="Chapter 11 image 1" /></p>

## Step 1 - Understand the problem and establish design scope
<div class="step-card"><strong>Goal:</strong> Clarify product scope, traffic assumptions, and ordering model before diving into architecture.</div>
<div class="qa-box">
<div class="qa-intro">The first set of clarification questions are to understand what the interviewer has in mind when she asks you to design a news feed system. At the very least, you should figure out what features to support. Here is an example of candidate-interviewer interaction:</div>

<div class="qa-row"><span class="qa-candidate">Candidate:</span> Is this a mobile app? Or a web app? Or both?<br />
<span class="qa-interviewer">Interviewer:</span> Both</div>

<div class="qa-row"><span class="qa-candidate">Candidate:</span> What are the important features?<br />
<span class="qa-interviewer">Interviewer:</span> A user can publish a post and see her friends’ posts on the news feed page.</div>

<div class="qa-row"><span class="qa-candidate">Candidate:</span> Is the news feed sorted by reverse chronological order or any particular order such as topic scores? For instance, posts from your close friends have higher scores.<br />
<span class="qa-interviewer">Interviewer:</span> To keep things simple, let us assume the feed is sorted by reverse chronological order.</div>

<div class="qa-row"><span class="qa-candidate">Candidate:</span> How many friends can a user have?<br />
<span class="qa-interviewer">Interviewer:</span> 5000</div>

<div class="qa-row"><span class="qa-candidate">Candidate:</span> What is the traffic volume?<br />
<span class="qa-interviewer">Interviewer:</span> 10 million DAU</div>

<div class="qa-row"><span class="qa-candidate">Candidate:</span> Can feed contain images, videos, or just text?<br />
<span class="qa-interviewer">Interviewer:</span> It can contain media files, including both images and videos.</div>
</div>

Now you have gathered the requirements, we focus on designing the system.

<div class="chapter-note"><strong>Quick revision:</strong> lock these constraints first: <span class="hl">reverse chronological feed</span>, <span class="hl">10M DAU</span>, <span class="hl">media support</span>, and <span class="hl">up to 5000 friends</span>.</div>

## Step 2 - Propose high-level design and get buy-in
<div class="step-card"><strong>Goal:</strong> Present end-to-end write/read flows and align with interviewer on major components.</div>
The design is divided into two flows: feed publishing and news feed building.

- <span class="hl">Feed publishing</span>: when a user publishes a post, corresponding data is written into cache and database. A post is populated to her friends’ news feed.
- <span class="hl">Newsfeed building</span>: for simplicity, let us assume the news feed is built by aggregating friends’ posts in reverse chronological order.

### Newsfeed APIs
The news feed APIs are the primary ways for clients to communicate with servers. Those
APIs are HTTP based that allow clients to perform actions, which include posting a status,
retrieving news feed, adding friends, etc. We discuss two most important APIs: feed
publishing API and news feed retrieval API.

### Feed publishing API
To publish a post, a HTTP POST request will be sent to the server. The API is shown below:

<div class="api-box">POST /v1/me/feed</div>

**Params:**

- **content:** content is the text of the post.
- **auth_token:** used to authenticate API requests.

### Newsfeed retrieval API
The API to retrieve news feed is shown below:

<div class="api-box">GET /v1/me/feed</div>

**Params:**

- **auth_token:** used to authenticate API requests.

### Feed publishing
Figure 11-2 shows the high-level design of the feed publishing flow.

<p align="center"><img src="inline_images/chapter-11/chapter-11-img-002.jpg" alt="Chapter 11 image 2" /></p>

<div class="flow-box">
<ul class="flow-list">
<li><strong>User:</strong> a user can view news feeds on a browser or mobile app. A user makes a post with content “Hello” through API: /v1/me/feed?content=Hello&auth_token={auth_token}</li>
<li><strong>Load balancer:</strong> distribute traffic to web servers.</li>
<li><strong>Web servers:</strong> web servers redirect traffic to different internal services.</li>
<li><strong>Post service:</strong> persist post in the database and cache.</li>
<li><strong>Fanout service:</strong> push new content to friends’ news feed. Newsfeed data is stored in the cache for fast retrieval.</li>
<li><strong>Notification service:</strong> inform friends that new content is available and send out push notifications.</li>
</ul>
</div>

### Newsfeed building
In this section, we discuss how news feed is built behind the scenes. Figure 11-3 shows the
high-level design:

<p align="center"><img src="inline_images/chapter-11/chapter-11-img-003.jpg" alt="Chapter 11 image 3" /></p>

<div class="flow-box">
<ul class="flow-list">
<li><strong>User:</strong> a user sends a request to retrieve her news feed. The request looks like this: / v1/me/feed.</li>
<li><strong>Load balancer:</strong> load balancer redirects traffic to web servers.</li>
<li><strong>Web servers:</strong> web servers route requests to newsfeed service.</li>
<li><strong>Newsfeed service:</strong> news feed service fetches news feed from the cache.</li>
<li><strong>Newsfeed cache:</strong> store news feed IDs needed to render the news feed.</li>
</ul>
</div>

## Step 3 - Design deep dive
<div class="step-card"><strong>Goal:</strong> Explain why the chosen architecture works and what tradeoffs it makes under scale.</div>
The high-level design briefly covered two flows: feed publishing and news feed building.
Here, we discuss those topics in more depth.

### Feed publishing deep dive
Figure 11-4 outlines the detailed design for feed publishing. We have discussed most of
components in high-level design, and we will focus on two components: web servers and
fanout service.

<p align="center"><img src="inline_images/chapter-11/chapter-11-img-004.jpg" alt="Chapter 11 image 4" /></p>

### Web servers
Besides communicating with clients, web servers enforce authentication and rate-limiting.

Only users signed in with valid auth_token are allowed to make posts. The system limits the
number of posts a user can make within a certain period, vital to prevent spam and abusive
content.

### Fanout service
Fanout is the process of delivering a post to all friends. Two types of fanout models are:
fanout on write (also called push model) and fanout on read (also called pull model). Both
models have pros and cons. We explain their workflows and explore the best approach to
support our system.

<span class="hl">Fanout on write</span>. With this approach, news feed is pre-computed during write time. A new
post is delivered to friends’ cache immediately after it is published.

<span class="pill-pros">Pros</span>

- The news feed is generated in real-time and can be pushed to friends immediately.
- Fetching news feed is fast because the news feed is pre-computed during write time.

<span class="pill-cons">Cons</span>

- If a user has many friends, fetching the friend list and generating news feeds for all of them are slow and time consuming. It is called hotkey problem.
- For inactive users or those rarely log in, pre-computing news feeds waste computing resources.

<span class="hl">Fanout on read</span>. The news feed is generated during read time. This is an on-demand model.
Recent posts are pulled when a user loads her home page.

<span class="pill-pros">Pros</span>

- For inactive users or those who rarely log in, fanout on read works better because it will not waste computing resources on them.
- Data is not pushed to friends so there is no hotkey problem.

<span class="pill-cons">Cons</span>

- Fetching the news feed is slow as the news feed is not pre-computed.

We adopt a <span class="hl">hybrid approach</span> to get benefits of both approaches and avoid pitfalls in them.
Since fetching the news feed fast is crucial, we use a push model for the majority of users.
For celebrities or users who have many friends/followers, we let followers pull news content
on-demand to avoid system overload. <span class="hl-soft">Consistent hashing</span> is a useful technique to mitigate the
<span class="hl-soft">hotkey problem</span> as it helps to distribute requests/data more evenly.

Let us take a close look at the fanout service as shown in Figure 11-5.

<p align="center"><img src="inline_images/chapter-11/chapter-11-img-005.jpg" alt="Chapter 11 image 5" /></p>

The fanout service works as follows:
<div class="flow-box">
<ol class="flow-list flow-list-number">
<li>Fetch friend IDs from the graph database. Graph databases are suited for managing
friend relationship and friend recommendations. Interested readers wishing to learn more
about this concept should refer to the reference material [2](#ref-2).</li>
<li>Get friends info from the user cache. The system then filters out friends based on user
settings. For example, if you mute someone, her posts will not show up on your news feed
even though you are still friends. Another reason why posts may not show is that a user
could selectively share information with specific friends or hide it from other people.</li>
<li>Send friends list and new post ID to the message queue.</li>
<li>Fanout workers fetch data from the message queue and store news feed data in the news
feed cache. You can think of the news feed cache as a <post_id, user_id> mapping table.
Whenever a new post is made, it will be appended to the news feed table as shown in
Figure 11-6. The memory consumption can become very large if we store the entire user
and post objects in the cache. Thus, only IDs are stored. To keep the memory size small,
we set a configurable limit. The chance of a user scrolling through thousands of posts in
news feed is slim. Most users are only interested in the latest content, so the cache miss
rate is low.</li>
<li>Store <post_id, user_id > in <span class="hl">news feed cache</span>. Figure 11-6 shows an example of what
the news feed looks like in cache.</li>
</ol>
</div>

<p align="center"><img src="inline_images/chapter-11/chapter-11-img-006.jpg" alt="Chapter 11 image 6" /></p>

### Newsfeed retrieval deep dive
Figure 11-7 illustrates the detailed design for news feed retrieval.

<p align="center"><img src="inline_images/chapter-11/chapter-11-img-007.jpg" alt="Chapter 11 image 7" /></p>

As shown in Figure 11-7, media content (images, videos, etc.) are stored in CDN for fast
retrieval. Let us look at how a client retrieves news feed.

<div class="flow-box">
<ol class="flow-list flow-list-number">
<li>A user sends a request to retrieve her news feed. The request looks like this: /v1/me/feed</li>
<li>The load balancer redistributes requests to web servers.</li>
<li>Web servers call the news feed service to fetch news feeds.</li>
<li>News feed service gets a list post IDs from the news feed cache.</li>
<li>A user’s news feed is more than just a list of feed IDs. It contains username, profile
picture, post content, post image, etc. Thus, the news feed service fetches the complete
user and post objects from caches (user cache and post cache) to construct the fully
hydrated news feed.</li>
<li>The fully hydrated news feed is returned in JSON format back to the client for
rendering.</li>
</ol>
</div>

### Cache architecture
Cache is extremely important for a news feed system. We divide the cache tier into <span class="hl">5 layers</span>
as shown in Figure 11-8.

<p align="center"><img src="inline_images/chapter-11/chapter-11-img-008.jpg" alt="Chapter 11 image 8" /></p>

<div class="flow-box">
<ul class="flow-list">
<li><strong><span class="hl-soft">News Feed</span>:</strong> stores IDs of news feeds.</li>
<li><strong><span class="hl-soft">Content</span>:</strong> stores post data. Popular content is stored in hot cache.</li>
<li><strong><span class="hl-soft">Social Graph</span>:</strong> stores user relationship data.</li>
<li><strong><span class="hl-soft">Action</span>:</strong> stores whether a user liked/replied/took other actions on a post.</li>
<li><strong><span class="hl-soft">Counters</span>:</strong> stores counts for like, reply, follower, following, etc.</li>
</ul>
</div>

## Step 4 - Wrap up
<div class="step-card"><strong>Goal:</strong> Summarize architecture decisions and show awareness of scalability tradeoffs.</div>
In this chapter, we designed a news feed system. Our design contains two flows: feed
publishing and news feed retrieval.

Like any system design interview questions, there is no perfect way to design a system. Every
company has its unique constraints, and you must design a system to fit those constraints.
Understanding the tradeoffs of your design and technology choices are important. If there are
a few minutes left, you can talk about scalability issues. To avoid duplicated discussion, only
high-level talking points are listed below.

<span class="hl">Scaling the database</span>:

<div class="flow-box">
<ul class="flow-list">
<li><span class="hl-soft">Vertical scaling vs Horizontal scaling</span></li>
<li><span class="hl-soft">SQL vs NoSQL</span></li>
<li><span class="hl-soft">Master-slave replication</span></li>
<li><span class="hl-soft">Read replicas</span></li>
<li><span class="hl-soft">Consistency models</span></li>
<li><span class="hl-soft">Database sharding</span></li>
</ul>
</div>

<span class="hl">Other talking points</span>:

<div class="flow-box">
<ul class="flow-list">
<li>Keep web tier stateless</li>
<li>Cache data as much as you can</li>
<li>Support multiple data centers</li>
<li>Loosely couple components with message queues</li>
<li>Monitor key metrics. For instance, QPS during peak hours and latency while users refreshing their news feed are interesting to monitor.</li>
</ul>
</div>

Congratulations on getting this far! Now give yourself a pat on the back. Good job!

## Reference materials

<a id="ref-1"></a>[1] [How News Feed Works](https://www.facebook.com/help/327131014036297/)

<a id="ref-2"></a>[2] [Friend of Friend recommendations Neo4j and SQL Sever](http://geekswithblogs.net/brendonpage/archive/2015/10/26/friend-of-friend-recommendations-with-neo4j.aspx)

</div>
