<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:1E3A8A&height=220&section=header&text=Jake%20Thomas%20Mathew&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=Full-Stack%20%7C%20AI%2FML%20Engineer&descAlignY=55&descSize=18" width="100%"/>

<a href="https://github.com/jake-thomas1">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=0EA5E9&center=true&vCenter=true&repeat=true&width=1000&height=80&lines=Pramana+%7C+Explainable+AI+for+Documents;Full-Stack+Developer+%7C+AI%2FML+Engineer;2nd+of+5%2C500%2B+Teams+%40+Canara+Bank+HackAIthon;CSE+Undergraduate+%40+NIT+Surat" alt="Typing SVG" />
</a>

<br/>

[![Email](https://img.shields.io/badge/Email-mathewjake733%40gmail.com-1E3A8A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mathewjake733@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-jake--thomas1-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jake-thomas1)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jake-thomas-3b53a1321/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-FF3B26?style=for-the-badge&logo=vercel&logoColor=white)](https://jake-thomas-portfolio.vercel.app)
![Profile Views](https://komarev.com/ghpvc/?username=jake-thomas1&style=for-the-badge&color=1E3A8A&label=PROFILE+VIEWS)

</div>

---

### About Me

I'm a Computer Science undergraduate at **Sardar Vallabhbhai National Institute of Technology (NIT Surat)**. I build full-stack and AI systems that can show their evidence: answers that cite the page, loan files checked for forgery, and payment code tested against a gateway that misbehaves.

- **Building** [ChaosPay](https://github.com/jake-thomas1/chaospay), a payment gateway that fails on purpose
- **Leading** the technical team at [Nexus](https://www.nexus-svnit.in/), the CSE departmental cell, and coordinating **CDC** for the CSE department
- **Exploring** tool-calling agents, hybrid retrieval, and event-driven backends
- **Open to** software, backend and AI internships

---

### Recognitions and Achievements

| | Recognition | Event | Project |
|:---:|:---|:---|:---|
| 🥈 | **2nd place of 5,500+ teams**, ₹3 lakh prize | Canara Bank HackAIthon | TerraShield |
| 🥈 | **Runner-up** | Google Winter of Code | Rabuste |
| 🥈 | **Runner-up** | WebWonders Web Development Competition | Crossfit |
| 🥇 | **School topper, Computer Science** (97%) | Class 12, CBSE Board | |
| | **Invited speaker** | ACM "Hour of AI" | AI fundamentals session |
| | **Selected, internal round** | Smart India Hackathon | |

---

### Leadership and Campus Involvement

| Role | What I do |
|:---|:---|
| **Technical Lead and Core Committee Member**<br>Nexus, CSE Department | Manage the entire department website used by CSE and AI students, plan its improvements, lead the technical team and mentor junior developers |
| **CDC Coordinator**<br>CSE Department, SVNIT Surat | Coordinator for the Computer Science and Engineering department |
| **Team Lead**<br>Mindbend 2026, NIT Surat | Led a team organizing a techno-managerial festival with 1,000+ participants |
| **Executive Member**<br>ACM Student Chapter, SVNIT | Technical events, coding initiatives and workshops |
| **Organizer**<br>E-Cell Startup Event | Teams, speakers, scheduling and logistics |
| **Member**<br>Sports Council | Inter-college tournaments and campus sporting events |

---

### Featured Project

<table>
<tr>
<td width="100%" valign="top">

#### Pramana
*Document assistant with cited answers*

Ask a question about a dense PDF, such as a board report or financial deck, and get an answer that points to the page and passage it came from.

- **12 of 12** multi-step questions correct with its tool-calling agent, against 8 of 12 for standard RAG
- **Hybrid retrieval**: BM25, keyword and FAISS vector search, combined with Reciprocal Rank Fusion
- Reads tables, charts and scanned pages with **Mistral OCR** and **vision-language models**
- Grades evidence before answering, and rechecks figures its sources do not support
- Runs as an **MCP server**, ships in **Docker**, and is covered by **80+ automated tests**

`Python` `FastAPI` `Next.js` `FAISS` `LangGraph` `MCP` `Gemini` `NVIDIA NIM` `Mistral OCR` `Docker`

[![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jake-thomas1/Pramana)

</td>
</tr>
</table>

### More Projects

<table>
<tr>
<td width="50%" valign="top">

#### TerraShield
*AI property loan fraud detection*<br>
**2nd of 5,500+ teams, Canara Bank HackAIthon**

Flags forged property and loan documents, built for a bank where data never leaves the building.

- Four layers of checks: document, collateral, financial and cross-document
- Forgery detection with **error level analysis**, OCR, and **YOLO + SuperGlue** signature matching
- Runs its language model locally with **Qwen2.5 on Ollama**

`FastAPI` `PyTorch` `OpenCV` `spaCy` `Ollama` `Next.js`

[![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jake-thomas1/TerraSheild)

</td>
<td width="50%" valign="top">

#### ChaosPay
*Payment gateway that fails on purpose*

A self-hosted fake gateway that finds double-charge and lost-payment bugs before customers do.

- Puts a shop through **nine failure scenarios**: lost responses, duplicate, late and forged webhooks
- Compares its orders with a **double-entry ledger** and lists every mismatch
- **Idempotent** API, signed webhooks and JUnit reports for CI

`Python` `FastAPI` `PostgreSQL` `Docker` `Pytest` `Hypothesis`

[![See the demo](https://img.shields.io/badge/See_the_demo-1E3A8A?style=for-the-badge)](https://jake-thomas-portfolio.vercel.app/#chaos) [![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jake-thomas1/chaospay)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Nexus
*CSE and AI department platform, NIT Surat*<br>
**Tech Lead**

The student community website: events, alumni network, study resources, interview experiences and a coding leaderboard.

- Designed the backend of the **resources hub**, used by **800+ active users**
- Cut average API latency by **120 ms** with query tuning and caching
- Lead a team of four and set its code review standards

`React` `Node.js` `MongoDB` `Redis` `GitHub Actions`

[![Live Site](https://img.shields.io/badge/Live_Site-1E3A8A?style=for-the-badge)](https://www.nexus-svnit.in/) [![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nexus-SVNIT/Nexus)

</td>
<td width="50%" valign="top">

#### Clear Air Window
*Air quality planner for outdoor practice*<br>
**Team Lead, AWS Winter Hacks 2026**

Finds the safest time and ground to play in Delhi's smog, and says how far to trust the answer.

- Fuses live monitors with forecasts, for **38% less error** than the baseline forecast
- **Event-driven serverless** backend on Lambda, EventBridge and DynamoDB
- Shares one TypeScript estimator between browser and backend

`TypeScript` `React` `AWS Lambda` `DynamoDB` `EventBridge`

[![Live App](https://img.shields.io/badge/Live_App-1E3A8A?style=for-the-badge)](https://main.d2xja52nvbwulp.amplifyapp.com) [![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jake-thomas1/WinterHacks)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Rabuste
*Café ordering, workshops and art marketplace*<br>
**Runner-up, Google Winter of Code**

A full-stack café platform, built by a team of four.

- Built the cart and **Razorpay checkout**, with payment signatures verified on the server
- Built admin sign-in, the dashboard and order management
- Gemini-powered AI barista and live notifications over Socket.io

`TypeScript` `React` `Node.js` `MongoDB` `Socket.io`

[![Live App](https://img.shields.io/badge/Live_App-1E3A8A?style=for-the-badge)](https://rabuste-omegon.vercel.app/) [![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jake-thomas1/Rabuste)

</td>
<td width="50%" valign="top">

#### Crossfit
*Sports hub and store*<br>
**Runner-up, WebWonders**

One platform for fans, clubs and leagues, from match news to merchandise.

- Role-based access with **JWT authentication**
- Cart and checkout with **Razorpay** and server-side verification
- MongoDB indexing that brought load time under **800 ms**

`Node.js` `Express.js` `MongoDB` `Razorpay`

[![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jake-thomas1/Crossfit)

</td>
</tr>
</table>

---

### Tech Stack

**Languages**

![C++](https://img.shields.io/badge/C%2B%2B-0F172A?style=for-the-badge&logo=cplusplus&logoColor=659AD2)
![C](https://img.shields.io/badge/C-0F172A?style=for-the-badge&logo=c&logoColor=A8B9CC)
![Python](https://img.shields.io/badge/Python-0F172A?style=for-the-badge&logo=python&logoColor=FFD43B)
![TypeScript](https://img.shields.io/badge/TypeScript-0F172A?style=for-the-badge&logo=typescript&logoColor=3178C6)
![JavaScript](https://img.shields.io/badge/JavaScript-0F172A?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![SQL](https://img.shields.io/badge/SQL-0F172A?style=for-the-badge&logo=mysql&logoColor=4479A1)

**Frontend**

![React](https://img.shields.io/badge/React-0F172A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-0F172A?style=for-the-badge&logo=nextdotjs&logoColor=FFFFFF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4)
![Vite](https://img.shields.io/badge/Vite-0F172A?style=for-the-badge&logo=vite&logoColor=8B7CFF)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0F172A?style=for-the-badge&logo=framer&logoColor=FFFFFF)
![Shadcn UI](https://img.shields.io/badge/Shadcn_UI-0F172A?style=for-the-badge&logo=shadcnui&logoColor=FFFFFF)
![React Query](https://img.shields.io/badge/React_Query-0F172A?style=for-the-badge&logo=reactquery&logoColor=FF4154)
![HTML5](https://img.shields.io/badge/HTML5-0F172A?style=for-the-badge&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/CSS3-0F172A?style=for-the-badge)

**Backend and databases**

![Node.js](https://img.shields.io/badge/Node.js-0F172A?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E)
![Express.js](https://img.shields.io/badge/Express.js-0F172A?style=for-the-badge&logo=express&logoColor=FFFFFF)
![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=for-the-badge&logo=fastapi&logoColor=009688)
![Socket.io](https://img.shields.io/badge/Socket.io-0F172A?style=for-the-badge&logo=socketdotio&logoColor=FFFFFF)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0F172A?style=for-the-badge&logo=postgresql&logoColor=6A9FD8)
![MongoDB](https://img.shields.io/badge/MongoDB-0F172A?style=for-the-badge&logo=mongodb&logoColor=47A248)
![MySQL](https://img.shields.io/badge/MySQL-0F172A?style=for-the-badge&logo=mysql&logoColor=4479A1)
![Redis](https://img.shields.io/badge/Redis-0F172A?style=for-the-badge&logo=redis&logoColor=FF4438)
![Prisma](https://img.shields.io/badge/Prisma-0F172A?style=for-the-badge&logo=prisma&logoColor=FFFFFF)
![Firebase](https://img.shields.io/badge/Firebase-0F172A?style=for-the-badge&logo=firebase&logoColor=FFCA28)
![JWT](https://img.shields.io/badge/JWT-0F172A?style=for-the-badge&logo=jsonwebtokens&logoColor=FFFFFF)
![Razorpay](https://img.shields.io/badge/Razorpay-0F172A?style=for-the-badge&logo=razorpay&logoColor=3395FF)

**AI and ML**

![PyTorch](https://img.shields.io/badge/PyTorch-0F172A?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-0F172A?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0F172A?style=for-the-badge&logo=scikitlearn&logoColor=F7931E)
![LangGraph](https://img.shields.io/badge/LangGraph-0F172A?style=for-the-badge&logo=langgraph&logoColor=FFFFFF)
![MCP](https://img.shields.io/badge/MCP-0F172A?style=for-the-badge&logo=modelcontextprotocol&logoColor=FFFFFF)
![FAISS](https://img.shields.io/badge/FAISS-0F172A?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-0F172A?style=for-the-badge&logo=opencv&logoColor=7B6CF6)
![YOLO](https://img.shields.io/badge/YOLO-0F172A?style=for-the-badge&logo=ultralytics&logoColor=FFFFFF)
![spaCy](https://img.shields.io/badge/spaCy-0F172A?style=for-the-badge&logo=spacy&logoColor=09A3D5)
![Tesseract OCR](https://img.shields.io/badge/Tesseract_OCR-0F172A?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini-0F172A?style=for-the-badge&logo=googlegemini&logoColor=8E75B2)
![NVIDIA NIM](https://img.shields.io/badge/NVIDIA_NIM-0F172A?style=for-the-badge&logo=nvidia&logoColor=76B900)
![Mistral AI](https://img.shields.io/badge/Mistral_AI-0F172A?style=for-the-badge&logo=mistralai&logoColor=FA520F)
![Qwen](https://img.shields.io/badge/Qwen-0F172A?style=for-the-badge&logo=qwen&logoColor=8B7CFF)
![Ollama](https://img.shields.io/badge/Ollama-0F172A?style=for-the-badge&logo=ollama&logoColor=FFFFFF)

**Cloud, testing and tools**

![Docker](https://img.shields.io/badge/Docker-0F172A?style=for-the-badge&logo=docker&logoColor=2496ED)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0F172A?style=for-the-badge&logo=githubactions&logoColor=2088FF)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-0F172A?style=for-the-badge)
![DynamoDB](https://img.shields.io/badge/DynamoDB-0F172A?style=for-the-badge)
![EventBridge](https://img.shields.io/badge/EventBridge-0F172A?style=for-the-badge)
![Vercel](https://img.shields.io/badge/Vercel-0F172A?style=for-the-badge&logo=vercel&logoColor=FFFFFF)
![Pytest](https://img.shields.io/badge/Pytest-0F172A?style=for-the-badge&logo=pytest&logoColor=0A9EDC)
![Vitest](https://img.shields.io/badge/Vitest-0F172A?style=for-the-badge&logo=vitest&logoColor=A3D65C)
![Git](https://img.shields.io/badge/Git-0F172A?style=for-the-badge&logo=git&logoColor=F05032)
![Postman](https://img.shields.io/badge/Postman-0F172A?style=for-the-badge&logo=postman&logoColor=FF6C37)
![Figma](https://img.shields.io/badge/Figma-0F172A?style=for-the-badge&logo=figma&logoColor=F24E1E)
![Cloudinary](https://img.shields.io/badge/Cloudinary-0F172A?style=for-the-badge&logo=cloudinary&logoColor=6C7BFF)

---

<div align="center">

### Let's Connect

Open to internships, hackathon teams, and collaborative builds in AI/ML and full-stack engineering.

[![Email](https://img.shields.io/badge/Email_Me-1E3A8A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mathewjake733@gmail.com)
[![GitHub](https://img.shields.io/badge/Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jake-thomas1)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E3A8A,100:0F172A&height=120&section=footer" width="100%"/>

</div>
