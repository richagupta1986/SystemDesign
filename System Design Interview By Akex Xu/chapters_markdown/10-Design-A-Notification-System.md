# CHAPTER 10: DESIGN A NOTIFICATION SYSTEM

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

<div class="chapter-note"><strong>Interview lens:</strong> Focus on scalability tradeoffs, bottleneck identification, and realistic design constraints in design a notification system.</div>

A **notification system** has already become a very popular feature for many applications in recent years. A notification alerts a user with important information like breaking news, product updates, events, offerings, etc. It has become an indispensable part of our daily life. In this chapter, you are asked to design a notification system.

A notification is more than just mobile push notification. Three types of notification formats are: mobile push notification, SMS message, and Email. Figure 10-1 shows an example of each of these notifications.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-001.jpg" alt="Chapter 10 figure 1" /></p>

## Step 1 - Understand the problem and establish design scope

 Building a scalable system that sends out millions of notifications a day is not an easy task. It requires a deep understanding of the notification ecosystem. The interview question is purposely designed to be open-ended and ambiguous, and it is your responsibility to ask questions to clarify the requirements.

<div class="qa-box">
<div class="qa-intro">Clarification dialogue:</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> What types of notifications does the system support? Interviewer: Push notification, SMS message, and email.</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> Is it a real-time system? Interviewer: Let us say it is a soft real-time system. We want a user to receive notifications as soon as possible. However, if the system is under a high workload, a slight delay is acceptable.</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> What are the supported devices? Interviewer: iOS devices, android devices, and laptop/desktop.</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> What triggers notifications? Interviewer: Notifications can be triggered by client applications. They can also be scheduled on the server-side.</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> Will users be able to opt-out? Interviewer: Yes, users who choose to opt-out will no longer receive notifications.</div>
<div class="qa-row"><span class="qa-candidate">Candidate:</span> How many notifications are sent out each day? Interviewer: 10 million mobile push notifications, 1 million SMS messages, and 5 million emails. 

## Step 2 - Propose high-level design and get buy-in

 This section shows the high-level design that supports various notification types: iOS push notification, Android push notification, SMS message, and Email. It is structured as follows: • Different types of notifications • Contact info gathering flow • Notification sending/receiving flow Different types of notifications We start by looking at how each notification type works at a high level. iOS push notification</div>
</div>

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-002.jpg" alt="Chapter 10 figure 2" /></p>

We primary need three components to send an iOS push notification:

<div class="flow-box">
<ul class="flow-list">
<li><strong>Provider. A provider builds and sends notification requests to Apple Push Notification Service (APNS). To construct a push notification, the provider provides the following data:</strong> • Device token: This is a unique identifier used for sending push notifications. • Payload: This is a **JSON** dictionary that contains a notification’s payload. Here is an example:</li>
</ul>
</div>

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-003.jpg" alt="Chapter 10 figure 3" /></p>

<div class="flow-box">
<ul class="flow-list">
<li><strong>APNS:</strong> This is a remote service provided by Apple to propagate push notifications to iOS devices. • iOS Device: It is the end client, which receives push notifications. Android push notification Android adopts a similar notification flow. Instead of using APNs, Firebase Cloud Messaging (FCM) is commonly used to send push notifications to android devices.</li>
</ul>
</div>

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-004.jpg" alt="Chapter 10 figure 4" /></p>

SMS message For SMS messages, third party SMS services like Twilio [1], Nexmo [2], and many others are commonly used. Most of them are commercial services.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-005.jpg" alt="Chapter 10 figure 5" /></p>

Email Although companies can set up their own email servers, many of them opt for commercial email services. Sendgrid [3] and Mailchimp [4] are among the most popular email services, which offer a better delivery rate and data analytics.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-006.jpg" alt="Chapter 10 figure 6" /></p>

Figure 10-6 shows the design after including all the third-party services.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-007.jpg" alt="Chapter 10 figure 7" /></p>

Contact info gathering flow To send notifications, we need to gather mobile device tokens, phone numbers, or email addresses. As shown in Figure 10-7, when a user installs our app or signs up for the first time, API servers collect user contact info and store it in the database.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-008.jpg" alt="Chapter 10 figure 8" /></p>

Figure 10-8 shows simplified database tables to store contact info. Email addresses and phone numbers are stored in the user table, whereas device tokens are stored in the device table. A

user can have multiple devices, indicating that a push notification can be sent to all the user devices.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-009.jpg" alt="Chapter 10 figure 9" /></p>

Notification sending/receiving flow We will first present the initial design; then, propose some optimizations.

High-level design

Figure 10-9 shows the design, and each system component is explained below.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-010.jpg" alt="Chapter 10 figure 10" /></p>

Service 1 to N: A service can be a micro-service, a cron job, or a distributed system that triggers notification sending events. For example, a billing service sends emails to remind customers of their due payment or a shopping website tells customers that their packages will be delivered tomorrow via SMS messages.

Notification system: The notification system is the centerpiece of sending/receiving notifications. Starting with something simple, only one notification server is used. It provides APIs for services 1 to N, and builds notification payloads for third party services.

Third-party services: Third party services are responsible for delivering notifications to users. While integrating with third-party services, we need to pay extra attention to extensibility. Good extensibility means a flexible system that can easily plugging or unplugging of a third-party service. Another important consideration is that a third-party service might be unavailable in new markets or in the future. For instance, FCM is unavailable in China. Thus, alternative third-party services such as Jpush, PushY, etc are used there.

iOS, Android, SMS, Email: Users receive notifications on their devices.

Three problems are identified in this design: • **Single point of failure** (**SPOF**): A single notification server means SPOF. • Hard to scale: The notification system handles everything related to push notifications in one server. It is challenging to scale databases, caches, and different notification processing components independently. • Performance bottleneck: Processing and sending notifications can be resource intensive. For example, constructing HTML pages and waiting for responses from third party services could take time. Handling everything in one system can result in the system overload, especially during peak hours.

High-level design (improved) After enumerating challenges in the initial design, we improve the design as listed below: • Move the database and cache out of the notification server. • Add more notification servers and set up automatic **horizontal scaling**. • Introduce message queues to decouple the system components.

Figure 10-10 shows the improved high-level design.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-011.jpg" alt="Chapter 10 figure 11" /></p>

The best way to go through the above diagram is from left to right:

Service 1 to N: They represent different services that send notifications via APIs provided by notification servers.

Notification servers: They provide the following functionalities: • Provide APIs for services to send notifications. Those APIs are only accessible internally or by verified clients to prevent spams. • Carry out basic validations to verify emails, phone numbers, etc. • Query the database or cache to fetch data needed to render a notification. • Put notification data to message queues for parallel processing.

Here is an example of the API to send an email:

POST https://api.example.com/v/sms/send Request body

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-012.jpg" alt="Chapter 10 figure 12" /></p>

Cache: User info, device info, notification templates are cached.

DB: It stores data about user, notification, settings, etc.

Message queues: They remove dependencies between components. Message queues serve as buffers when high volumes of notifications are to be sent out. Each notification type is assigned with a distinct **message queue** so an outage in one third-party service will not affect other notification types.

**Workers**: Workers are a list of servers that pull notification events from message queues and send them to the corresponding third-party services.

Third-party services: Already explained in the initial design.

iOS, Android, SMS, Email: Already explained in the initial design.

Next, let us examine how every component works together to send a notification: 1. A service calls APIs provided by notification servers to send notifications. 2. Notification servers fetch metadata such as user info, device token, and notification setting from the cache or database. 3. A notification event is sent to the corresponding queue for processing. For instance, an iOS push notification event is sent to the iOS PN queue. 4. Workers pull notification events from message queues. 5. Workers send notifications to third party services. 6. Third-party services send notifications to user devices.

## Step 3 - Design deep dive

 In the high-level design, we discussed different types of notifications, contact info gathering flow, and notification sending/receiving flow. We will explore the following in deep dive: • Reliability. • Additional component and considerations: notification template, notification settings, rate limiting, retry mechanism, security in push notifications, monitor queued notifications and event tracking. • Updated design.

Reliability We must answer a few important reliability questions when designing a notification system in distributed environments.

How to prevent data loss? One of the most important requirements in a notification system is that it cannot lose data. Notifications can usually be delayed or re-ordered, but never lost. To satisfy this requirement, the notification system persists notification data in a database and implements a retry mechanism. The notification log database is included for data persistence, as shown in Figure 10-11.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-013.jpg" alt="Chapter 10 figure 13" /></p>

Will recipients receive a notification exactly once? The short answer is no. Although notification is delivered exactly once most of the time, the distributed nature could result in duplicate notifications. To reduce the duplication occurrence, we introduce a dedupe mechanism and handle each failure case carefully. Here is a simple dedupe logic:

When a notification event first arrives, we check if it is seen before by checking the event ID. If it is seen before, it is discarded. Otherwise, we will send out the notification. For interested readers to explore why we cannot have exactly once delivery, refer to the reference material [5].

Additional components and considerations We have discussed how to collect user contact info, send, and receive a notification. A notification system is a lot more than that. Here we discuss additional components including template reusing, notification settings, event tracking, system monitoring, rate limiting, etc.

Notification template

A large notification system sends out millions of notifications per day, and many of these notifications follow a similar format. Notification templates are introduced to avoid building every notification from scratch. A notification template is a preformatted notification to create your unique notification by customizing parameters, styling, tracking links, etc. Here is an example template of push notifications.

BODY: You dreamed of it. We dared it. [ITEM NAME] is back — only until [DATE]. CTA: Order Now. Or, Save My [ITEM NAME]

The benefits of using notification templates include maintaining a consistent format, reducing the margin error, and saving time.

Notification setting Users generally receive way too many notifications daily and they can easily feel overwhelmed. Thus, many websites and apps give users fine-grained control over notification settings. This information is stored in the notification setting table, with the following fields:

user_id   bigInt channel  varchar    # push notification, email or SMS opt_in   boolean    # opt-in to receive notification

Before any notification is sent to a user, we first check if a user is opted-in to receive this type of notification.

Rate limiting To avoid overwhelming users with too many notifications, we can limit the number of notifications a user can receive. This is important because receivers could turn off notifications completely if we send too often.

Retry mechanism When a third-party service fails to send a notification, the notification will be added to the message queue for retrying. If the problem persists, an alert will be sent out to developers.

Security in push notifications For iOS or Android apps, appKey and appSecret are used to secure push notification APIs [6]. Only authenticated or verified clients are allowed to send push notifications using our APIs. Interested users should refer to the reference material [6].

Monitor queued notifications A key metric to monitor is the total number of queued notifications. If the number is large, the notification events are not processed fast enough by workers. To avoid delay in the notification delivery, more workers are needed. Figure 10-12 (credit to [7]) shows an example of queued messages to be processed.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-014.jpg" alt="Chapter 10 figure 14" /></p>

Figure 10-12

Events tracking Notification metrics, such as open rate, click rate, and engagement are important in understanding customer behaviors. Analytics service implements events tracking. Integration between the notification system and the analytics service is usually required. Figure 10-13 shows an example of events that might be tracked for analytics purposes.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-015.jpg" alt="Chapter 10 figure 15" /></p>

Updated design Putting everything together, Figure 10-14 shows the updated notification system design.

<p align="center"><img src="inline_images/chapter-10/chapter-10-img-016.jpg" alt="Chapter 10 figure 16" /></p>

In this design, many new components are added in comparison with the previous design. • The notification servers are equipped with two more critical features: authentication and rate-limiting. • We also add a retry mechanism to handle notification failures. If the system fails to send notifications, they are put back in the messaging queue and the workers will retry for a predefined number of times. • Furthermore, notification templates provide a consistent and efficient notification creation process. • Finally, monitoring and tracking systems are added for system health checks and future improvements.

## Step 4 - Wrap up

 Notifications are indispensable because they keep us posted with important information. It could be a push notification about your favorite movie on Netflix, an email about discounts on new products, or a message about your online shopping payment confirmation.

In this chapter, we described the design of a scalable notification system that supports multiple notification formats: push notification, SMS message, and email. We adopted message queues to decouple system components.

Besides the high-level design, we dug deep into more components and optimizations. • Reliability: We proposed a robust retry mechanism to minimize the failure rate. • Security: AppKey/appSecret pair is used to ensure only verified clients can send notifications. • Tracking and monitoring: These are implemented in any stage of a notification flow to capture important stats. • Respect user settings: Users may opt-out of receiving notifications. Our system checks user settings first before sending notifications. • Rate limiting: Users will appreciate a frequency capping on the number of notifications they receive.

Congratulations on getting this far! Now give yourself a pat on the back. Good job!

## Reference materials

[1] Twilio SMS:  https://www.twilio.com/sms [2] Nexmo SMS: https://www.nexmo.com/products/sms [3] Sendgrid: https://sendgrid.com/ [4] Mailchimp: https://mailchimp.com/ [5] You Cannot Have Exactly-Once Delivery: https://bravenewgeek.com/you-cannot-have exactly-once-delivery/ [6] Security in Push Notifications: https://cloud.ibm.com/docs/services/mobilepush? topic=mobile-pushnotification-security-in-push-notifications [7] RadditMQ: https://bit.ly/2sotIa6

</div>
