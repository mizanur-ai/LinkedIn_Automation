# LinkedIn Post Automation

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)

Give it a title. AI writes a full LinkedIn post in Bangla and publishes it to your profile.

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

## Author

**Mizanur Rahman**, AI automation developer, Dhaka, Bangladesh
[mizanurai.com](https://mizanurai.com) · [LinkedIn](https://www.linkedin.com/in/mizanurai-automation/) · [More projects](https://github.com/mizanur-ai)
