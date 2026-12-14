<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=190&color=0:171717,55:2b1b12,100:ff7a1a&text=DARSHAN%20VADOLIYA&fontColor=fff&fontSize=42&fontAlignY=42&desc=BACKEND%20DEVELOPER%20%7C%20SYSTEM%20BUILDER&descAlignY=67&descSize=15&animation=fadeIn" width="100%" alt="Darshan Vadoliya — Backend Developer" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=900&color=FF8A3D&center=true&vCenter=true&width=700&lines=Designing+reliable+backend+systems;Building+APIs+that+solve+real+problems;Node.js+%7C+TypeScript+%7C+MongoDB+%7C+Docker;Turning+ideas+into+working+software" alt="Animated introduction" />

<br/>

[![GitHub followers](https://img.shields.io/github/followers/Darshanv83?label=Followers&style=for-the-badge&color=ff7a1a&labelColor=171717)](https://github.com/Darshanv83?tab=followers)
[![Profile views](https://komarev.com/ghpvc/?username=Darshanv83&style=for-the-badge&color=ff7a1a&label=PROFILE+VIEWS)](https://github.com/Darshanv83)

<br/>

**I build backend systems with clean architecture, thoughtful APIs, and dependable data flows.**

[About](#-about-me) · [Tech Stack](#-technology-stack) · [Projects](#-featured-projects) · [Architecture](#-backend-architecture) · [Stats](#-github-dashboard) · [Contact](#-connect)

</div>

---

## `01` / About me

<table>
  <tr>
    <td width="58%" valign="top">
      <h3>Hey, I'm Darshan 👋</h3>
      <p>
        I'm a <b>Backend Developer</b> from India who enjoys designing
        reliable APIs, building practical applications, and turning
        complex problems into clean solutions.
      </p>
      <p>
        My main focus is backend engineering with Node.js, TypeScript,
        and MongoDB. I care about readable code, thoughtful architecture,
        and building software that is easy to maintain.
      </p>
    </td>
    <td width="42%" valign="top">
      <h3>⚡ At a glance</h3>
      <p>📍 <b>Location:</b> India</p>
      <p>💻 <b>Role:</b> Backend Developer</p>
      <p>🧩 <b>Focus:</b> APIs & system architecture</p>
      <p>🌱 <b>Learning:</b> System Design</p>
      <p>🎯 <b>Goal:</b> Build useful, dependable software</p>
    </td>
  </tr>
</table>

### What I work with

<div align="left">
  <img src="https://img.shields.io/badge/Node.js-171717?style=flat-square&logo=nodedotjs&logoColor=83CD29" alt="Node.js" />
  <img src="https://img.shields.io/badge/TypeScript-171717?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Express.js-171717?style=flat-square&logo=express&logoColor=FFFFFF" alt="Express.js" />
  <img src="https://img.shields.io/badge/MongoDB-171717?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Docker-171717?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
</div>

- 🚀 Building backend applications and REST APIs.
- 🧠 Exploring database design, authentication, and system architecture.
- 🛠️ Improving code quality through clean structure and reusable services.
- 📚 Learning continuously and applying new ideas in real projects.

> **My engineering principle:** Keep it simple. Make it reliable. Improve it continuously.


## `02` / Technology stack

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-171717?style=for-the-badge&logo=nodedotjs&logoColor=83CD29)
![TypeScript](https://img.shields.io/badge/TypeScript-171717?style=for-the-badge&logo=typescript&logoColor=3178C6)
![Express.js](https://img.shields.io/badge/Express.js-171717?style=for-the-badge&logo=express&logoColor=FFFFFF)
![MongoDB](https://img.shields.io/badge/MongoDB-171717?style=for-the-badge&logo=mongodb&logoColor=47A248)
![Mongoose](https://img.shields.io/badge/Mongoose-171717?style=for-the-badge&logo=mongoose&logoColor=880000)
![Docker](https://img.shields.io/badge/Docker-171717?style=for-the-badge&logo=docker&logoColor=2496ED)
![Git](https://img.shields.io/badge/Git-171717?style=for-the-badge&logo=git&logoColor=F05032)
![Postman](https://img.shields.io/badge/Postman-171717?style=for-the-badge&logo=postman&logoColor=FF6C37)

</div>

## `03` / Featured projects

> Update these repository URLs if your actual repository names are different. Keep only projects that are public and ready to showcase.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Inventory Management API</h3>
      <p>Backend foundation for managing products, stock, and inventory workflows.</p>
      <p><b>Stack:</b> Node.js · TypeScript · MongoDB · Mongoose · JWT</p>
      <a href="https://github.com/Darshanv83/inventory-management-api">View repository →</a>
    </td>
    <td width="50%" valign="top">
      <h3>AI Interview Preparation</h3>
      <p>An application concept for helping candidates prepare for interviews with AI-assisted workflows.</p>
      <p><b>Stack:</b> Backend APIs · TypeScript · AI integration</p>
      <a href="https://github.com/Darshanv83/ai-interview-preparation">View repository →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Office Attendance System</h3>
      <p>Attendance and workforce workflow management with a dedicated backend and web interface.</p>
      <p><b>Stack:</b> Node.js · React · TypeScript · REST APIs</p>
      <a href="https://github.com/Darshanv83/office-attendance-system">View repository →</a>
    </td>
    <td width="50%" valign="top">
      <h3>PG Management System</h3>
      <p>A property management application concept for organizing residents, rooms, payments, and operations.</p>
      <p><b>Stack:</b> React · Node.js · MongoDB · API design</p>
      <a href="https://github.com/Darshanv83/pg-management-system">View repository →</a>
    </td>
  </tr>
</table>

## `04` / Backend architecture

A typical request lifecycle I aim for: validate at the edge, keep business rules in services, isolate persistence, and return consistent responses.

```mermaid
flowchart TD
    A[Client / Frontend] --> B[API Gateway / Express Router]
    B --> C[Middleware]
    C --> D[Validation & Authentication]
    D --> E[Controller]
    E --> F[Service Layer]
    F --> G[Repository / Data Access]
    G --> H[(MongoDB)]
    F --> I[External Services]
    F --> J[Logger & Error Handler]
    J --> K[Standard API Response]
    H --> K
    I --> K
```

**Architecture priorities**

- Clear separation between routes, controllers, services, and data access.
- Request validation and centralized error handling.
- Secure authentication, authorization, and configuration management.
- Consistent API responses, useful logs, and testable business logic.
- Database indexes and query patterns designed around real access needs.

## `05` / GitHub dashboard

<div align="center">

<a href="https://github.com/Darshanv83">
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=Darshanv83&show_icons=true&hide_border=true&bg_color=171717&title_color=ff8a3d&icon_color=ff8a3d&text_color=e8e8e8&rank_icon=github" alt="GitHub statistics" />
</a>
<a href="https://github.com/Darshanv83">
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Darshanv83&layout=compact&hide_border=true&bg_color=171717&title_color=ff8a3d&text_color=e8e8e8" alt="Most used languages" />
</a>

<br/>

<a href="https://github.com/Darshanv83">
  <img width="70%" src="https://streak-stats.demolab.com?user=Darshanv83&hide_border=true&background=171717&ring=ff8a3d&fire=ff8a3d&currStreakLabel=ff8a3d&sideLabels=e8e8e8&currStreakNum=e8e8e8&sideNums=e8e8e8&dates=999999" alt="GitHub contribution streak" />
</a>

<br/>

<a href="https://github.com/Darshanv83">
  <img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=Darshanv83&bg_color=171717&color=e8e8e8&line=ff8a3d&point=ffffff&area=true&hide_border=true" alt="GitHub activity graph" />
</a>

</div>

## `06` / Contribution Universe

<div align="center">

<img src="https://raw.githubusercontent.com/Darshanv83/Darshanv83/main/profile-3d-contrib/profile-night-rainbow.svg" width="100%" alt="Darshan's 3D GitHub contributions" />

</div>

## `07` / Current terminal

<div align="center">

<table width="100%" border="0" cellpadding="0" cellspacing="0"> <tr> <td bgcolor="#161b22">

<table width="100%" cellpadding="10" cellspacing="0"> <tr> <td> <sub>🔴 &nbsp; 🟡 &nbsp; 🟢 &nbsp; darshan@backend — ~/engineering</sub> </td> <td align="right"> <sub>TERMINAL v1.0</sub> </td> </tr> </table>

</td> </tr> <tr> <td bgcolor="#0d1117">

<pre> <span>┌──(darshan㉿backend)-[~/engineering]</span> <span>└─$</span> <b>whoami</b>      <span>Darshan Vadoliya</span>     <span>Backend Developer | India</span>   <span>┌──(darshan㉿backend)-[~/engineering]</span> <span>└─$</span> <b>cat focus.txt</b>      <span>01.</span> Backend Engineering     <span>02.</span> REST API Development     <span>03.</span> Database Architecture     <span>04.</span> System Design   <span>┌──(darshan㉿backend)-[~/engineering]</span> <span>└─$</span> <b>stack --core</b>      <span>NODE.JS</span>       ●     <span>TYPESCRIPT</span>    ●     <span>MONGODB</span>       ●     <span>DOCKER</span>        ●   <span>┌──(darshan㉿backend)-[~/engineering]</span> <span>└─$</span> <b>system.status</b>      <span>[ ONLINE ]</span> Learning continuously.     <span>[ ACTIVE ]</span> Building consistently.     <span>[ NEXT   ]</span> Better systems. Better solutions.   <span>└─$</span> <span>_</span> </pre>

</td> </tr> <tr> <td bgcolor="#161b22" align="right"> <sub>● SYSTEM ONLINE &nbsp; | &nbsp; BUILT WITH CURIOSITY</sub> </td> </tr> </table>

</div>

## `08` / Let's connect

<div align="center">

<br/>

<sub>HAVE A PROJECT IN MIND?</sub>

<h2>Let's build something<br/>meaningful together.</h2>

<p> I enjoy connecting with developers, exploring ideas, <br/> and building software that solves real problems. </p>

<br/>

<a href="https://github.com/Darshanv83"> <img src="https://img.shields.io/badge/GITHUB-171717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/> </a> &nbsp; <a href="https://www.linkedin.com/in/YOUR_LINKEDIN_USERNAME/"> <img src="https://img.shields.io/badge/LINKEDIN-171717?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn"/> </a> &nbsp; <a href="mailto:YOUR_EMAIL@example.com"> <img src="https://img.shields.io/badge/EMAIL-171717?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email"/> </a>

<br/> <br/>

<table width="100%" border="0" cellpadding="18" cellspacing="0"> <tr> <td align="center" bgcolor="#171717">

<sub>LET'S TURN IDEAS INTO REALITY</sub>

<h3>Good systems are not accidental.</h3>

<sub>They are designed, tested, and improved.</sub>

<br/>
<br/>

<img src="https://img.shields.io/badge/ENGINEERED_WITH-LOVE_&_LOGIC-ff7a1a?style=flat-square&labelColor=171717" alt="Engineered with love and logic"/>

</td>
</tr>
</table>

<br/>

<sub>© 2026 DARSHAN VADOLIYA   ·   BACKEND DEVELOPER</sub>

<br/>

<sub>BUILDING THE BACKEND. THINKING BEYOND THE CODE.</sub>

</div>
