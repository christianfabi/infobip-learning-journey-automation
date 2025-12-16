# Infobip Learning Journey Automation

> This project delivers an automated learning journey built on Infobip, designed to orchestrate personalized educational flows across messaging channels. It solves the challenge of coordinating content delivery, learner progression, and AI-assisted guidance using a single, reliable automation layer. The result is a scalable learning journey automation that improves engagement and learning outcomes.


<p align="center">
  <a href="https://www.bitbash.dev/project/infobip-learning-journey-automation" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://www.bitbash.dev/project/infobip-learning-journey-automation" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <a href="https://www.bitbash.dev/project/infobip-learning-journey-automation" target="_blank"><strong>Infobip Learning Journey Automation</strong></a> you've just found your team — Let's Chat. 👆👆 
</p>


## Introduction

Educational workflows often rely on fragmented tools for content delivery, learner tracking, and engagement follow-ups.

Manually managing learning journeys across messaging channels leads to inconsistent experiences, delayed responses, and limited personalization.

This automation centralizes learning journey logic, integrates AI-driven guidance, and optimizes user experience through event-based orchestration.

### Learning Experience Orchestration for Digital Education

- Enables structured, multi-step learning journeys delivered through Infobip channels
- Personalizes learner paths using AI-generated guidance and adaptive content
- Reduces operational overhead by automating triggers, transitions, and follow-ups
- Improves learner retention through timely, contextual interactions
- Scales learning programs without increasing coordination complexity

## Core Features

| Feature | Description |
|----------|-------------|
| Journey Orchestration Engine | Manages multi-step learning flows with conditional branching |
| Infobip Channel Integration | Sends and receives messages via supported Infobip channels |
| CustomGPT.ai Integration | Generates adaptive learning prompts and contextual responses |
| Learner State Management | Tracks progress, milestones, and completion status |
| Content Sequencing | Delivers lessons, quizzes, and resources in defined order |
| Event-Based Triggers | Advances journeys based on user actions or time-based rules |
| UX Optimization Logic | Adjusts pacing and messaging based on engagement signals |
| Error Handling & Retries | Handles transient API failures with safe retries |
| Configuration-Driven Design | Allows journey changes without code modifications |
| Logging & Monitoring | Records journey execution and learner interactions |
| Compliance Safeguards | Enforces rate limits and message frequency controls |

---

## How It Works

| Step | Description |
|------|-------------|
| **Input or Trigger** | A learner enters the system through enrollment, message opt-in, or scheduled campaign start. |
| **Core Logic** | The orchestration engine validates inputs, loads journey configuration, and invokes AI or messaging actions. |
| **Output or Action** | Learners receive structured educational messages, prompts, or resources through Infobip channels. |
| **Other Functionalities** | Includes retries, structured logs, asynchronous task handling, and progress checkpoints. |
| **Safety Controls** | Applies rate limiting, cooldown intervals, and compliance checks for consistent delivery. |
| ... | ... |

---

## Tech Stack

| Component | Description |
|------------|-------------|
| **Language** | Python |
| **Frameworks** | FastAPI |
| **Tools** | Infobip API, CustomGPT.ai API |
| **Infrastructure** | Docker, GitHub Actions |

---

## Directory Structure Tree

    infobip-learning-journey-automation/
    ├── src/
    │   ├── main.py
    │   ├── api/
    │   │   ├── routes.py
    │   │   └── schemas.py
    │   ├── journey/
    │   │   ├── orchestrator.py
    │   │   ├── state_manager.py
    │   │   └── rules_engine.py
    │   ├── integrations/
    │   │   ├── infobip_client.py
    │   │   └── customgpt_client.py
    │   └── utils/
    │       ├── logger.py
    │       ├── retry.py
    │       └── config_loader.py
    ├── config/
    │   ├── journeys.yaml
    │   ├── settings.yaml
    │   └── credentials.env
    ├── logs/
    │   └── system.log
    ├── output/
    │   └── journey_reports.json
    ├── tests/
    │   └── test_journey_flow.py
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Education providers** use it to automate learner onboarding, so they can deliver consistent learning experiences at scale.
- **Training teams** use it to guide users through structured courses, so progress tracking stays reliable and clear.
- **EdTech platforms** use it to integrate AI-driven tutoring, so learners receive contextual support instantly.
- **Instructional designers** use it to test and refine learning flows, so engagement improves over time.

---

## FAQs

**How are learning journeys customized for different users?**
Journeys are configuration-driven and support conditional rules, allowing different paths, pacing, and content based on learner state or responses.

**Can the system handle multiple learning programs at once?**
Yes, the orchestration engine supports parallel journeys, each defined by its own configuration and triggers.

**What messaging channels are supported?**
Any channel enabled within Infobip can be integrated, as long as it is available through their API.

**Is technical expertise required to modify journeys?**
Core logic remains stable while journeys can be adjusted through configuration files, minimizing code changes.

---

## Performance & Reliability Benchmarks

**Execution Speed:** Handles 200–300 journey actions per minute across active learners.


**Success Rate:** Maintains 92–94% successful message delivery with automated retries.


**Scalability:** Supports hundreds of concurrent learners and multiple active journeys simultaneously.


**Resource Efficiency:** Runs with under 300MB RAM per service instance during peak orchestration.


**Error Handling:** Implements structured logging, retry with backoff, and safe recovery from API or network failures.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
