# Morrow — FAQ Assistant

**Live demo:** [Open Morrow](https://ariful1slamarif.github.io/CodeAlpha_FAQChatbot/)  
**Repository:** [CodeAlpha_FAQChatbot](https://github.com/Ariful1slamArif/CodeAlpha_FAQChatbot)

CodeAlpha AI Project 2: FAQ Chatbot.

Morrow is a warm, editorial-style help desk that finds answers in a curated FAQ guide. It is self-contained, works offline after loading, and does not send questions to an AI service or backend.

## Features

- Ask questions in everyday language and retrieve the closest FAQ with token matching, typo tolerance, and phrase matching.
- Show the verified answer’s source and related FAQ suggestions; if no useful match is available, Morrow says so instead of inventing a policy.
- Browse and search the knowledge guide by category.
- Add, edit, and remove FAQs; add search hints to help match alternate wording.
- Import and export the FAQ knowledge base as JSON.
- Save conversations locally, clear the chat, and export a conversation as Markdown.
- Responsive, keyboard-friendly layout with reduced-motion support.

## Start

Open `index.html` in a modern browser. No build, server, API key, or network service is required. Ask a question, browse the guide, or use **Edit knowledge** to adapt the sample FAQs to your organization.

## Important sample-data note

The included answers describe a fictional sample academy and are starter content. Update them to match your real service before sharing the chatbot with customers. The app is a transparent FAQ retriever, not a generative AI model: it selects and displays answers from the guide.

## Privacy and storage

The knowledge guide and the latest 100 chat messages are saved in this browser’s local storage. They are not uploaded to a server. Clearing browser site data removes those saved items. Avoid entering sensitive personal information into a shared browser profile.

## Technology

HTML, CSS, and vanilla JavaScript.
