# STEM Exam Builder: MCP server

[STEM Exam Builder](https://stemexambuilder.com) builds IGCSE papers from past-paper questions, 2010 to 2025: topic
tests, full mocks and homework, for Cambridge IGCSE Mathematics (0580), Additional Mathematics (0606), Biology (0610),
Chemistry (0620) and Physics (0625).

This repository holds the server's entry in the official MCP Registry (`server.json`, published as
`com.stemexambuilder/exam-builder`). The server is a hosted service; its source code is not public.

## Connect

| | |
|---|---|
| Address | `https://stemexambuilder.com/mcp` |
| Kind | A remote MCP server: it runs on our server, nothing to install. |
| Sign-in | OAuth: you sign in to STEM Exam Builder on our page and click Allow. |
| Works with | Claude (a custom connector) and ChatGPT (developer mode). |
| Plans | Every plan: Light, Plus and Pro. |

How to connect, step by step: https://stemexambuilder.com/ai-connector. More about the server:
https://stemexambuilder.com/igcse-mcp-server.

## Tools

| Tool | Kind | What it does |
|---|---|---|
| `list_topics` | Read only | A subject's chapters and topics with question counts, or the topics that match your words. |
| `plan_paper` | Read only | Works out a topic test or a full mock from past-paper questions: questions, marks, topics and time. It saves nothing. |
| `save_draft` | Saves | Saves a planned paper as a draft in your account and gives its link. Up to 30 drafts a day; each draft is kept for a week. |
| `list_my_papers` | Read only | Your saved papers and open drafts, newest first, and a dated list of the papers you have used. |

## Support

support@stemexambuilder.com

---

Cambridge IGCSE is a registered trademark of Cambridge University Press & Assessment. STEM Exam Builder is an independent
resource, not affiliated with or endorsed by Cambridge.
