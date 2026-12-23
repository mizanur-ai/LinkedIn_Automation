<p align="center"><img src="banner.png" alt="LinkedIn Post Automation" width="100%"></p>

# LinkedIn Post Automation

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)

Give it a title. AI writes a full LinkedIn post in Bangla and publishes it to your profile.

[বাংলায় পড়ুন](#bangla)

## Who it is for

Professionals and founders who want to post regularly but do not have time to write. You bring the idea, the workflow does the drafting and the publishing.

## How it works

```mermaid
flowchart LR
  A[Form: post title] --> B[AI agent, gpt-4.1-mini]
  B --> C[Publish on LinkedIn]
```

The prompt asks for an opening hook, a short story or lesson, and a soft call to action, with line breaks that read well on a phone.

## Setup

1. In n8n, open **Workflows → Import from File** and choose [`workflow.json`](workflow.json).
2. Add your OpenAI and LinkedIn credentials.
3. Choose your LinkedIn profile in the **Create a post** node.
4. Run the workflow and submit a title.

> The post is published straight away. To read it first, add an approval step before the **Create a post** node.

---

<h2 id="bangla">বাংলায়</h2>

**কী কাজের জন্য:** LinkedIn-এ নিয়মিত লিখলে পরিচিতি বাড়ে, কিন্তু প্রতিদিন লেখার সময় সবার থাকে না। এখানে শুধু বিষয়টা দিলেই হয়, বাকিটা workflow করে।

**কীভাবে কাজ করে:**

1. ফর্মে পোস্টের শিরোনাম লেখো।
2. AI বাংলায় পুরো পোস্ট লেখে: শুরুতে নজর কাড়া লাইন, ছোট গল্প বা শিক্ষা, শেষে পাঠকের জন্য একটা আহ্বান।
3. পোস্টটা সরাসরি তোমার LinkedIn প্রোফাইলে প্রকাশ হয়।

**জেনে রাখো:** পোস্ট সঙ্গে সঙ্গে প্রকাশ হয়। আগে পড়ে নিতে চাইলে মাঝখানে একটা অনুমোদনের ধাপ বসাও।

**চালাতে লাগবে:** n8n, আর OpenAI ও LinkedIn অ্যাকাউন্ট। ধাপগুলো উপরের [Setup](#setup) অংশে আছে।

---

**Mizanur Rahman**, AI automation developer, Dhaka, Bangladesh · [mizanurai.com](https://mizanurai.com) · [LinkedIn](https://www.linkedin.com/in/mizanurai-automation/) · [More projects](https://github.com/mizanur-ai)

If this project helps you, a ⭐ helps others find it. কাজে লাগলে একটা ⭐ দিতে পারো।
