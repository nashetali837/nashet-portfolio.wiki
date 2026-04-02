Welcome to Nashet's wiki!

# Nashet Ali (cloudifywithnashet)

**Executive Summary:** Nashet Ali is a Senior Software Development Engineer at LTIMindtree in Bangalore【70†L192-L200】. He has 8+ years of experience building cloud-native and AI-enabled systems, with previous roles at TCS and Cognizant【70†L194-L202】. Ali holds a B.Tech (Dr. APJ Abdul Kalam Technical University) and completed Harvard’s CS50 AI with Python certificate【93†L113-L121】. He is active in tech communities as an author (3000+ LinkedIn posts, 18 articles【63†L620-L625】) and speaker (e.g. Summit of Things 2023【56†L472-L476】). His work spans fintech, IoT, ML/AI, and blockchain. *Highlights:* cloud & AI architect, tech speaker, author, open-source maintainer.  

**Professional Bio:** Nashet Ali is a Senior Software Engineer (Lead Technical Architect since Jan 2026【93†L203-L211】) at LTIMindtree, specializing in AI and cloud solutions【93†L139-L147】. He previously served as a Senior SDE and Cloud Solutions Architect at TCS【93†L248-L257】 and as a developer at Cognizant. Ali’s education includes a B.Tech (AKTU) and certificates from IIIT Hyderabad and Harvard (CS50 AI)【93†L113-L121】. He completed internships focused on cloud/IoT research and software development【94†L19-L27】【94†L31-L33】. A prolific writer and speaker, he maintains a tech blog (Medium, Dev.to, Hashnode) and presented at conferences like *Summit of Things 2023*【55†L12-L16】【56†L472-L476】.  

## Key Projects

- **CashPro-OSS (Open-Source Treasury Platform)** – Corporate treasury and liquidity management system【77†L419-L427】. *Purpose:* Provide real-time global cash dashboards and AI-driven forecasting (Google Gemini API). *Audience:* Finance/treasury professionals and developers. *Tech Stack:* React 19 (Vite), Tailwind CSS 4, Recharts, Express.js (Node) backend, Firebase (Firestore), Google Gemini (AI)【77†L433-L441】. *Setup:* Clone repo, `npm install`, copy `.env.example` to `.env` and add `GEMINI_API_KEY`, run `npm run dev`【77†L442-L451】. *Features:* Real-time liquidity dashboards, AI-powered risk analysis, multi-cloud deployment support【77†L419-L427】【77†L462-L470】. *Architecture:* Modern SPA calling Node.js API; data pipeline (Swarm jobs) writes to Firestore; AI calls to Google Gemini.  

  ```mermaid
  flowchart LR
    subgraph User
      U(User Browser)
    end
    subgraph App
      React[React Frontend]
      Node[Express Backend]
      DB[(Firestore DB)]
      AI[Google Gemini API]
    end
    U --> React
    React --> Node
    Node --> AI
    Node --> DB
  ```
 CashPro-OSS architecture (React UI → Node API → Firestore; AI via Google Gemini) 

- **Personal Portfolio Site** – Static web portfolio (HTML/CSS/JS). *Purpose:* Showcase profile and expertise. *Tech:* Plain HTML/CSS/JS. *Content:* Highlights Ali’s focus on cloud, AI, IoT (e.g. “highly enthusiastic about AI, Cloud Engineering, AWS, ML, IoT...”【81†L253-L261】) and “architecting systems” mindset【81†L253-L261】. *Setup:* Static site (no build steps). *Demo:* Live at GitHub Pages (`nashetali837.github.io/nashet-portfolio`).  

- **Taxi Cab Series LLM/GenAI** – Research on solving Taxi Cab mathematical series with large language models【84†L239-L244】. *Purpose:* Apply generative AI to mathematical problem-solving. *Tech:* Likely Python with LLM (e.g. OpenAI GPT). *Features:* Uses LLM to compute Taxi Cab series paths efficiently【84†L241-L244】. *Status:* Academic/demo.  

- **Blood Cancer Detection (LLaVA-Med)** – Biomedical vision-language AI experiment【88†L250-L259】. *Purpose:* Train a vision-and-language assistant for biomedical image QA (LLAVA-Med) using GPT-4 and PubMed data【88†L262-L270】. *Tech:* LLaVA-Med (vision-LM by Microsoft), GPT-4, Python. *Approach:* Fine-tune a large vision-language model on biomedical figure-caption pairs and GPT-4 generated instruction data【88†L262-L270】. *Result:* Outperforms prior state-of-art on several biomedical VQA benchmarks【88†L270-L278】.  

- **Dodong WebApp** – Hyperlocal social e-commerce web/mobile app. *Purpose:* Combine social networking with local commerce. *Tech:* React (Web PWA), Node.js backend, React Native (Mobile). *Status:* Prototype (MIT-licensed, 1 star). *Setup:* Code in zip archives (frontend/backend/mobile). *Architecture (high-level):*  

  ```mermaid
  flowchart LR
    Web[Web Browser] --> Frontend[React Web App]
    Phone[Mobile App] --> FrontendMobile[React Native App]
    Frontend --> API[Node.js API]
    FrontendMobile --> API
    API --> DB[(Database)]
  ```
  *Figure: Dodong architecture (Web & Mobile UIs → Node API → DB).*  

- **Netflix Clone** – Educational Netflix UI clone. *Tech:* React. *Status:* Completed (1 commit). *Purpose:* Learning exercise on building Netflix-like interface.  

- **Cognizant – Future of Work App** – Internal R&D portal (Apache 2.0)【72†L404-L410】. *Purpose:* Engage tech/content for AI R&D (handles “$10B AI content” needs【72†L404-L410】). *Tech:* Web App/PWA. *Status:* Closed (Feb 2023).  

- **Insurers Consortium Blockchain** – Industry blockchain for Indian insurers【72†L445-L451】. *Purpose:* Consortium DLT (Corda on Azure) for secure data sharing among insurers【72†L445-L451】. *Status:* Proof-of-concept (Feb 2023).  

Additional projects include high-frequency trading algorithms, campus recruitment portal, e-learning platform, etc. (see [72], [73] for complete list).

**Open Source Contributions:** Active in tech writing and open-source. Tech blog posts on Dev.to/Medium (e.g., [“BharatGPT” article【58†L52-L60】]). Articles and tutorials on cloud, AI, blockchain (3000+ posts, 18 formal articles on LinkedIn【63†L620-L625】). Wrote about cloud/container security, fintech architecture, etc. Also contributed code (e.g. Hackalist hackathon list fork) and maintains personal repos.

**Certifications & Education:**  
- Harvard University CS50: *Introduction to AI with Python*【93†L113-L121】.  
- Certification in AI (*IIITH Hyderabad*)【93†L113-L121】.  
- B.Tech – Dr. A.P.J. Abdul Kalam Tech. Univ (Lucknow)【93†L113-L121】. 

**Talks & Publications:** 
 
- International speaker (e.g. *Summit of Things 2023* IoT/AI conference【56†L472-L476】).  
- Tech author on LinkedIn (18 articles【63†L620-L625】) and platforms like Dev.to (e.g. “BharatGPT” AI blog【58†L52-L60】).  
- Featured in CIOlook “Visionary Leaders in Cloud” article.  

**Skills & Endorsements:**  
- **Cloud & DevOps:** AWS, Azure, GCP; Docker, Kubernetes, Terraform【93†L175-L182】.  
- **Programming:** Python, JavaScript/TypeScript, Java, C#; Node.js, Angular.  
- **AI/ML:** Machine Learning, LLM/GenAI, NLP, Vision (e.g. LLaVA-Med)【93†L165-L174】.  
- **Blockchain:** Corda, Hyperledger.  
- **Databases:** SQL/NoSQL (Firebase, MongoDB, etc.).  
- **Other:** IoT, 5G, Microservices, Software Architecture, HLD/LLD design【93†L175-L182】【55†L12-L16】.  
- (Active author and speaker indicates communication/training skills.)  

Career Timeline:(mermaid timeline)

```mermaid
timeline
    2018 : B.Tech (APJAKTU)
    2016 : Software Dev Intern (India)
    2017 : R&D Intern (cloud/IoT research)
    2018–2019: Engineer at Cognizant
    2019–2021: Senior SDE at Cognizant
    2021–2022: Cloud Solutions Architect, TCS
    2022–2026: Senior SDE, LTIMindtree
  
```
Career progression (internships, SDE roles, promotions).*

**Notable Achievements:**  
- Led major cloud and AI architecture projects.  
- Contributions to fintech and healthcare tech (publications on LinkedIn).  
- (No patents or awards found in available sources.)  

**Contact & Social:**  
- LinkedIn: [in/cloudifywithnashet](https://www.linkedin.com/in/cloudifywithnashet)  
- X/Twitter: [@NashetKing](https://twitter.com/NashetKing)  
- YouTube: [Cloudify_with_Nashet](https://www.youtube.com/@Cloudify_with_Nashet)  
- Instagram: [@nashetali](https://www.instagram.com/nashetali)  

**Badges & Visuals (Markdown snippets):**  
```
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nashet%20Ali-blue?logo=LinkedIn)](https://www.linkedin.com/in/cloudifywithnashet/) 
[![X/Twitter](https://img.shields.io/twitter/follow/NashetKing?color=%231DA1F2&label=@NashetKing&style=flat-square&logo=Twitter)](https://twitter.com/NashetKing) 
[![YouTube](https://img.shields.io/badge/YouTube-Cloudify_red?logo=YouTube)](https://www.youtube.com/@Cloudify_with_Nashet) 
[![Instagram](https://img.shields.io/badge/Instagram-%40nashetali-purple?logo=Instagram)](https://www.instagram.com/nashetali)
```
*Hero image concept:* A banner with cloud/AI motifs and Nashet’s profile (e.g. conference talk collage).  

**Project Summary Table:**  

| Project                                | Repo (link)                                  | Tech / Stack                                  | Status       

| CashPro-OSS                            | [GitHub][CashRepo]                           | React, Express, Firebase, Google Gemini (AI)【77†L433-L441】 | Active (OSS) | High      | Enterprise treasury platform |
| Portfolio Website                      | [GitHub][PortRepo]                           | HTML/CSS/JS                                   | Live         | Low       | Personal branding            |
| TaxiCabSeries (LLM/GenAI)              | [GitHub][TaxiRepo]                           | Python, LLM/GenAI【84†L241-L244】             | Prototype    | Medium    | LLM research demo            |
| BloodCancer Detection (LLaVA-Med)      | [GitHub][BloodRepo]                          | Vision-LM (LLaVA-Med), GPT-4                 | Archive      | High      | Biomed image QA AI           |
| Dodong WebApp                          | [GitHub][DodongRepo]                         | React (Web/Mobile), Node.js                  | Prototype    | Medium    | Social e-commerce POC        |
| Netflix-Clone (Learning)               | [GitHub][NetflixRepo]                        | React                                       | Completed    | Low       | UI clone demo                |
| Future of Work App (Cognizant)         | [GitHub][FutureRepo]                         | Web PWA, Node.js                             | Archived     | Medium    | Internal R&D platform        |
| Insurers Consortium Blockchain         | [GitHub][InsurersRepo]                       | Corda (Blockchain), Azure                    | Archived     | High      | Enterprise blockchain POC    |

[CashRepo]: https://github.com/nashetali837/CashPro-OSS  
[PortRepo]: https://github.com/nashetali837/nashet-portfolio  
[TaxiRepo]: https://github.com/nashetali837/TaxiCabSeriesComputation_LLM_GenAI  
[BloodRepo]: https://github.com/nashetali837/BloodCancer_Detection_Efficiency  
[DodongRepo]: https://github.com/nashetali837/Dodong-WebApp  
[NetflixRepo]: https://github.com/nashetali837/Netflix-Clone-Cloudify-with-Nashet  
[FutureRepo]: https://github.com/nashetali837/Cognizant-Center-for-Future-of-Work-App  
[InsurersRepo]: https://github.com/nashetali837/Indian-Insurers-Consortium-Blockchain-Platform-  

Bio:Nashet Ali is a cloud and AI architect (Lead Technical Architect at LTIMindtree) with 8+ years of experience. He has built enterprise solutions in fintech, healthcare, and e-commerce, and holds a B.Tech and AI certification from Harvard. An avid tech blogger and speaker, he shares insights on AI, cloud, and emerging tech, and contributes to open-source projects (e.g. a treasury management platform).  

Sources:LinkedIn/GitHub profile and repos【70†L192-L200】【77†L419-L427】【81†L253-L261】【84†L241-L244】【88†L250-L259】; published talks and articles【56†L472-L476】【58†L52-L60】. (Internship details and demo URLs are unspecified.)

