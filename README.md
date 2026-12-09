<h1 align="left">Nicat Hüseynəliyev</h1>

**Java backend engineer** building secure, scalable APIs and multi-tenant SaaS systems with Spring Boot.  
Baku, Azerbaijan · IT graduate, 2026

[![Portfolio](https://img.shields.io/badge/Portfolio-nicathsynlyv.com-0EA5E9?style=flat-square&logo=googlechrome&logoColor=white)](https://nicathsynlyv.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nijathuseynaliyev-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nijathuseynaliyev)
[![Email](https://img.shields.io/badge/Email-huseynaliyevnijat@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:huseynaliyevnijat@gmail.com)

---

### What I do

I design the part of the product users never see but always depend on: authentication, order flows, data consistency, and the infrastructure that keeps it all running. My focus is **Java 21 + Spring Boot** on top of **PostgreSQL** and **Redis**, shipped in **Docker** with **CI/CD**.

### Reference architecture

```mermaid
flowchart LR
    C[Web / Mobile Client] -->|HTTPS + JWT| A[Spring Boot API]
    A --> S[Service Layer]
    S --> R[(PostgreSQL)]
    S --> K[(Redis cache and rate limits)]
    A -.->|OAuth2| P[Identity Providers]
    subgraph Docker Compose
        A
        S
        R
        K
    end
    G[GitHub Actions] -->|build, test, push| H[Docker Hub]
```

### Engineering standards

| | |
|---|---|
| **Architecture** | Controller → Service → Repository → Entity, strict DTO mapping, constructor injection |
| **Security** | Stateless JWT, HTTP-only refresh-cookie rotation, OAuth2 social login, IP-based rate limiting |
| **Quality** | JUnit 5, MockMvc and Testcontainers: tests run against real PostgreSQL, not mocks |
| **Delivery** | Multi-service Docker Compose setups, images on Docker Hub, GitHub Actions pipelines |

### Selected work

**Restaurant QR** · multi-tenant QR menu and real-time ordering platform  
`Java 21` `Spring Boot` `PostgreSQL` `Redis` `Docker`  
[Repository →](https://github.com/nicathsynlyv)

**Excermol** · Spring Boot backend core system with automated tests and an admin dashboard  
`Spring Boot` `Spring Security` `JUnit 5`  
[Repository →](https://github.com/nicathsynlyv)

### Stack

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java,spring,postgres,redis,docker,githubactions,git,maven,postman,idea&theme=dark&perline=10">
    <img alt="Tech stack" src="https://skillicons.dev/icons?i=java,spring,postgres,redis,docker,githubactions,git,maven,postman,idea&theme=light&perline=10">
  </picture>
</p>

<sub>Also comfortable with React and TypeScript for frontend work.</sub>

### Currently

Deepening **microservices architecture**, **system design** and **high-concurrency Java**.

### GitHub

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=nicathsynlyv&show_icons=true&theme=tokyonight&hide_border=true&count_private=true">
    <img height="150" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=nicathsynlyv&show_icons=true&theme=default&hide_border=true&count_private=true">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=nicathsynlyv&layout=compact&theme=tokyonight&hide_border=true&langs_count=6">
    <img height="150" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=nicathsynlyv&layout=compact&theme=default&hide_border=true&langs_count=6">
  </picture>
</p>

---

**Open to Java / backend roles and interesting collaborations.** The fastest way to reach me is [email](mailto:huseynaliyevnijat@gmail.com).
