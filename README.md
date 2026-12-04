<h1 align="center">Hi, I'm Evanson Kariuki (Evans)</h1>
<h3 align="center">Fullstack Software Engineer · IoT Systems Specialist · Co-Founder @ <a href="https://britech.co.ke">Brivemarc Technologies</a></h3>

<p align="center">
  <a href="https://ekariuki.britech.co.ke"><img src="https://img.shields.io/badge/Portfolio-ekariuki.britech.co.ke-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="https://britech.co.ke"><img src="https://img.shields.io/badge/Brivemarc-Technologies-111827?style=for-the-badge&logo=rocket&logoColor=white" alt="Brivemarc Technologies"/></a>
  <a href="mailto:ekariuki@britech.co.ke"><img src="https://img.shields.io/badge/Email-ekariuki%40britech.co.ke-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

## <img src="https://api.iconify.design/lucide/user.svg?color=%233fb950" width="22" height="22" alt=""/> About Me

I'm a **Fullstack Software Engineer** based in **Nyeri, Kenya** (available remotely). I build **web, mobile and IoT systems** with React, TypeScript and Node.js, from client websites and POS systems to ESP32 firmware and real-time sensor dashboards.

- **Co-Founder · Fullstack Engineer & IoT Systems Specialist** at **[Brivemarc Technologies](https://britech.co.ke)** (Jan 2025 – Present). We're a Kenyan software company building websites, web apps, mobile apps, POS systems and custom business software.
- **BSc Information Technology** graduate, **University of Embu** (2021 – 2025), Second Class Honours.
- **Certified SERN Stack Software Engineer**, **Teach2Give** Software Engineering Bootcamp (2025).
- **Portfolio:** [ekariuki.britech.co.ke](https://ekariuki.britech.co.ke)

---

## <img src="https://api.iconify.design/lucide/briefcase.svg?color=%233fb950" width="22" height="22" alt=""/> What We Do at Brivemarc Technologies

Web Development · Custom Software · Mobile Apps · SaaS · Database Development · Web Design · IoT Solutions · IT Consulting · Computer Networking

Visit **[britech.co.ke](https://britech.co.ke)**

---

## <img src="https://api.iconify.design/lucide/layers.svg?color=%233fb950" width="22" height="22" alt=""/> Projects

### <img src="https://api.iconify.design/lucide/building-2.svg?color=%233fb950" width="18" height="18" alt=""/> Client Work (Brivemarc Technologies)

| Project | Description | Stack | Link |
| :--- | :--- | :--- | :--- |
| **Orbita: Field-Force SFA** | Pharmaceutical sales-force automation for **J.M Healthcare Ltd**, used by about 40 staff in four roles (medical rep, supervisor, manager, admin). Reps log GPS-stamped doctor and pharmacy visits with photo proof and product discussions. Managers see team coverage dashboards. Admins manage users and territories with server-side permission checks. Also covers weekly planning, quarterly targets, a sample and gift stock ledger, push notifications and offline sync. | Flutter · Riverpod · Node.js · TypeScript · Express · MySQL · Cloudinary | Private (client) |
| **Kayfjar POS** | Offline-first point of sale serving multiple businesses (clubs and liquor stores) in Kenya. A computer in the shop runs the API and database. Tills run as a web app on phones and tablets, keep selling when the network drops and sync queued sales when it's back. Takes M-Pesa and card payments; amounts are stored as whole cents and every change is logged. | Hono · TypeScript · MySQL (Kysely) · React · Tailwind · RTK Query · IndexedDB | Private (client) |
| **Jambo African Safaris** | Safari booking platform for East African tour packages. React + TypeScript frontend with SEO prerendering. Node/Express backend with Stripe payments, Google sign-in, refresh-token login, Redis rate limiting, Cloudinary uploads and email via Resend. | React · TypeScript · Vite · Tailwind · Express · MySQL · Redis · Stripe | [jamboafricansafari.com](https://jamboafricansafari.com) *(relaunching soon)* |
| **Cousins Group App** | Savings and loans app for a family *chama*. Covers contributions, tiered member loans with guarantor and two-person approval, benevolence fund and fines. M-Pesa Daraja (C2B and B2C) integration. Ledger entries are never edited, only added, and every admin action is logged. Members' personal data is hidden from other members. | Flutter · Hono · TypeScript · MySQL · M-Pesa Daraja · Cloudinary | Private (client) |
| **JM Healthcare Website** | Corporate website for a Kenyan healthcare company: services, company profile and contact. | React · Vite · Responsive Design | [jmhealthcareltd.co.ke](https://jmhealthcareltd.co.ke) |
| **Smart Greenhouse: School Living Lab** | Automated greenhouse for a secondary school's agriculture lab. ESP32 sensors stream soil moisture, temperature and humidity to a real-time dashboard, and the pump switches on automatically below the dry threshold. Includes manual watering, emergency stop, sensor calibration, event logs and **secure remote access**. | ESP32 · Firebase Realtime DB · JavaScript | [Screenshots](#smart-greenhouse-dashboard) · access restricted |

### <img src="https://api.iconify.design/lucide/cpu.svg?color=%233fb950" width="18" height="18" alt=""/> IoT & Embedded Systems

| Project | Description | Stack | Link |
| :--- | :--- | :--- | :--- |
| **Qwangu: Voice-Controlled Smart Home** | Turn lights and sockets on or off by speaking to your phone ("turn on the kettle"), at home or remotely. The phone converts speech to text and the server works out the command. ESP32 relay nodes connect out to a TLS-secured MQTT broker, and the app updates over SSE only once the device confirms. Safety rules live in the firmware: relays start OFF on boot and have a maximum on-time. | Flutter · Riverpod · Hono · TypeScript · MySQL · MQTT (Mosquitto) · ESP32 · Tailscale · Docker | Private |
| **CowSense: Livestock Health Wearable** | Research prototype worn on a cow's leg. It logs movement and leg temperature to detect heat (estrus) against each cow's own activity baseline, with early work on detecting health problems. Runs entirely on the farm network, with no cloud. Firmware, backend and app share JSON test fixtures, so a data-format change breaks the tests instead of the system. | ESP32-S3 · MPU6050 · DS18B20 · DS3231 · Node.js · MySQL · Flutter · Docker | Private |
| **Rior: Adaptive Environment Control** | Smart climate control that adjusts fans and heating in real time to occupant profiles (e.g. hospital, server room, child). FreeRTOS control loop on the ESP32 with fan RPM sensing and failsafes. Keeps the room regulated offline, sets up Wi-Fi over BLE, and syncs live to a Flutter dashboard in under 1 s. | ESP32 · C++ / FreeRTOS · Firebase Realtime DB · Flutter · Riverpod · BLE | Private |
| **Edge-Intelligent Energy Management (HEMS)** | Smart-home energy optimisation at the edge using TinyML on ESP32, with real-time automation, analytics and voice control. | ESP32 · TinyML · C++ | [Repo](https://github.com/Vanzzy027/Edge-Intelligent-Energy-Management-System-using-TinyML-IoT) |
| **Smart Lighting System** | Occupancy-triggered lighting automation using PIR sensors and relays, controlled over MQTT. | ESP32 · MQTT · PIR · Relays | — |
| **TerraNurture** | Smart soil-moisture management for automated irrigation. | IoT · JavaScript | [Repo](https://github.com/Vanzzy027/TerraNurture) |

#### Smart Greenhouse Dashboard

<p align="center">
  <img src="assets/greenhouse/desktop.png" alt="Smart Greenhouse dashboard on desktop: soil moisture, irrigation control, system status and learning modules" width="68%"/>
  &nbsp;
  <img src="assets/greenhouse/mobile.png" alt="Smart Greenhouse remote-access dashboard on mobile showing a low soil-moisture alert and automatic irrigation" width="26%"/>
</p>
<p align="center"><sub>Local dashboard (left) and remote-access view (right). The live system is password-protected.</sub></p>

### <img src="https://api.iconify.design/lucide/smartphone.svg?color=%233fb950" width="18" height="18" alt=""/> Mobile Apps

| Project | Description | Stack | Link |
| :--- | :--- | :--- | :--- |
| **Conder Assist** | Field-sales assistant for bank sales reps so nothing gets forgotten: contacts, opportunities, follow-ups with exact-time reminders, and call/WhatsApp from one tap. Data stays on the phone, encrypted with SQLCipher, behind a PIN or fingerprint lock, with encrypted backups. | Flutter · Riverpod · go_router · Drift (SQLCipher) · Android Keystore | Private |
| **Smart Meal Planning App** *(in progress)* | AI-assisted meal planner that generates grocery lists from your weekly plan. | React Native · Expo · Firebase · AI | — |

### <img src="https://api.iconify.design/lucide/app-window.svg?color=%233fb950" width="18" height="18" alt=""/> Web & Software

| Project | Description | Stack | Link |
| :--- | :--- | :--- | :--- |
| **Klassic Tepper: Car-Hire Platform** | Car-hire platform serving multiple rental companies, each with its own branches and fleet. Covers server-priced quotes and bookings, add-ons and late fees, and payments by M-Pesa STK push, Stripe or Paystack. Also has reviews, support tickets, role-based staff dashboards, an audit log and an optional AI booking assistant. My Teach2Give final project; supported 200+ test users. | React 19 · TypeScript · RTK Query · Tailwind/DaisyUI · Hono · Node 22 · SQL Server · Docker | [Live](https://vanskecarrental.netlify.app/) · [Frontend](https://github.com/Vanzzy027/Vanzzy-Travel-Agency-Frontend1) · [API](https://github.com/Vanzzy027/Vanzzy-Travel-Agency-backend) |
| **B-eats: Restaurant Marketplace** | Food-ordering marketplace for Kenya with many restaurants and three user types: customers, restaurant owners and admins. Covers menus and categories, cart and checkout with server-computed totals, M-Pesa (Daraja) payments, order tracking, reviews, Cloudinary images and owner sales stats. A full rebuild of the P4L team project. | Hono · TypeScript · SQL Server · Zod · React · Tailwind v4 · RTK Query · Docker | Private |
| **P4L Restaurant Management System** | Teach2Give team project (3 developers): restaurant ordering system with a customer storefront, cart and dashboards. I built authentication, users, restaurants, email notifications and the API middleware. | React · TypeScript · Vite · Hono · SQL Server | [Frontend](https://github.com/Vanzzy027/P4L-Restaurant-Management-System) |
| **Learning Management System** | Student records, online quizzes and grading for academic institutions. | React · Node.js · MySQL | — |

See full case studies on my **[portfolio](https://ekariuki.britech.co.ke/projects)**.

---

## <img src="https://api.iconify.design/lucide/graduation-cap.svg?color=%233fb950" width="22" height="22" alt=""/> Education & Certifications

| Credential | Institution | Year |
| :--- | :--- | :--- |
| **BSc Information Technology** (Second Class Honours) | University of Embu | 2021 – 2025 |
| **Certified SERN Stack Software Engineer** | Teach2Give | 2025 |
| **Certified Information Systems Solutions Expert (CISSE)** | KASNEB | 2024 |
| **Data Analytics** | Data Breed Africa | Certified |

---

## <img src="https://api.iconify.design/lucide/users.svg?color=%233fb950" width="22" height="22" alt=""/> Leadership & Community

- **IoT & Robotics Organizer**, GDG on Campus University of Embu (2024 – 2025). Ran ESP32, sensor and MQTT workshops and mentored students in embedded systems.
- **Co-founder & Vice Chairperson**, Code & Tech Society: a student-led community focused on coding culture, collaboration and real-world projects.

---

## <img src="https://api.iconify.design/lucide/code-xml.svg?color=%233fb950" width="22" height="22" alt=""/> Tech Stack

**Frontend**<br/>
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Redux](https://img.shields.io/badge/redux_toolkit-%23593d88.svg?style=for-the-badge&logo=redux&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)

**Backend**<br/>
![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![Hono](https://img.shields.io/badge/hono-E36002?style=for-the-badge&logo=hono&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white)

**Mobile**<br/>
![React Native](https://img.shields.io/badge/react_native-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Expo](https://img.shields.io/badge/expo-1C1E24?style=for-the-badge&logo=expo&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-%2302569B.svg?style=for-the-badge&logo=Flutter&logoColor=white)
![Dart](https://img.shields.io/badge/dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white)

**Databases**<br/>
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Firebase](https://img.shields.io/badge/firebase-%23039BE5.svg?style=for-the-badge&logo=firebase)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![Microsoft SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft%20sql%20server&logoColor=white)

**IoT & Embedded**<br/>
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/-Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/-RaspberryPi-C51A4A?style=for-the-badge&logo=Raspberry-Pi)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TinyML%20%2F%20TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)

**Cloud, DevOps & Tools**<br/>
![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=for-the-badge&logo=netlify&logoColor=#00C7B7)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/bash-%234EAA25.svg?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white)

---

## <img src="https://api.iconify.design/lucide/handshake.svg?color=%233fb950" width="22" height="22" alt=""/> Let's Work Together

| | |
| :--- | :--- |
| **Hire / Collaborate** | Websites, web apps, POS & business systems, mobile apps and IoT solutions |
| **Ask me about** | React & TypeScript, Node.js APIs, ESP32/MQTT, TinyML at the edge |
| **Email** | [ekariuki@britech.co.ke](mailto:ekariuki@britech.co.ke) |
| **Phone / WhatsApp** | [+254 112 178 578](https://wa.me/254112178578) |

---

## <img src="https://api.iconify.design/lucide/at-sign.svg?color=%233fb950" width="22" height="22" alt=""/> Socials

[![Portfolio](https://img.shields.io/badge/Portfolio-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ekariuki.britech.co.ke)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/evanson-kariuki-252545350)
[![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vanzzy027)
[![X](https://img.shields.io/badge/X-black.svg?style=for-the-badge&logo=X&logoColor=white)](https://x.com/VansKE027)
[![TikTok](https://img.shields.io/badge/TikTok-%23000000.svg?style=for-the-badge&logo=TikTok&logoColor=white)](https://www.tiktok.com/@vansking254)
[![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?style=for-the-badge&logo=Instagram&logoColor=white)](https://www.instagram.com/vansking254)
[![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?style=for-the-badge&logo=Facebook&logoColor=white)](https://www.facebook.com/evan.kariuki.140)

---

## <img src="https://api.iconify.design/lucide/activity.svg?color=%233fb950" width="22" height="22" alt=""/> GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Vanzzy027&theme=shadow_green&include_all_commits=true&count_private=true" alt="GitHub stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Vanzzy027&theme=shadow_green&layout=compact" alt="Top languages"/>
</p>
<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Vanzzy027&theme=shadow_green" alt="GitHub streak"/>
</p>

---

## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%233fb950" width="22" height="22" alt=""/> Fun Fact

When I'm not coding, you'll find me watching **football**, listening to **music**, or unwinding with a good movie.

<p align="center">
  <img src="https://visitcount.itsvg.in/api?id=Vanzzy027&icon=0&color=0" alt="Visitor count"/>
</p>
