<div align="center">

# Chapter 6 — Synchronous Communication

**Distributed Web Architecture (AWD)** · ESPRIT School of Engineering · 4th-year Computer Engineering · 2026–2027

[![Module](https://img.shields.io/badge/module-AWD-7E0C6E)](https://github.com/badi3a/AWD-Training)
[![Chapter](https://img.shields.io/badge/chapter-06-A5559A)](#chapter-6--synchronous-communication)
[![Topic](https://img.shields.io/badge/topic-Synchronous%20communication-CB9EC5)](#what-this-chapter-covers)
[![OpenFeign](https://img.shields.io/badge/Spring%20Cloud-OpenFeign-6DB33F?logo=spring&logoColor=white)](#a-synchronous-call-in-a-nutshell)
[![LoadBalancer](https://img.shields.io/badge/Spring%20Cloud-LoadBalancer-6DB33F?logo=spring&logoColor=white)](#jobboard-services-calling-each-other-the-architecture)
[![Eureka](https://img.shields.io/badge/Spring%20Cloud-Netflix%20Eureka-6DB33F?logo=spring&logoColor=white)](#jobboard-services-calling-each-other-the-architecture)
[![Resilience4j](https://img.shields.io/badge/Resilience4j-circuit%20breaker-6DB33F)](#protecting-a-synchronous-call)

</div>

---

## Why this chapter?

In Chapter 4, every JobBoard service registered with **Eureka** and became reachable **by name**.
In Chapter 5, the **API Gateway** became the single entry point for clients.

One problem remains *between* the services. When a candidate applies for a job, **Candidature** must check that the candidate
and the job exist, and that the job is still open. That data does not belong to Candidature: it lives in **Candidat** and **Job**.
Candidature must ask them over the network and **wait for their answer** before it can save anything.

This chapter shows how to make these **synchronous calls** cleanly with **OpenFeign**: a declarative client that calls a service by its
Eureka name, a **client-side load balancer** that picks one instance, and the protections that stop one slow service from bringing the others down.

---

## Learning outcomes

By the end of this chapter, students will be able to:

1. **Distinguish** synchronous and asynchronous communication, and recognise the interactions that need an immediate answer.
2. **Explain** the costs of synchronous calls: added latency, compound availability and temporal coupling.
3. **Compare** the HTTP clients of the Spring ecosystem: RestTemplate, WebClient, RestClient, HTTP Service Clients and OpenFeign.
4. **Declare** an OpenFeign client that calls a service by its Eureka name, with no hard-coded URL.
5. **Describe** the path of a Feign call: proxy, contract, encoder, load-balanced client, HTTP request, decoder.
6. **Configure** client-side load balancing with **Spring Cloud LoadBalancer** and observe it across several instances.
7. **Translate** remote errors into meaningful responses (404, 503, 502) instead of a generic 500.
8. **Protect** a synchronous call with timeouts, retries, a **circuit breaker** and a fallback (Resilience4j).

---

## What this chapter covers

| # | Section | Key ideas |
| --- | --- | --- |
| 1 | Communicating | Synchronous vs asynchronous · request / response · compound availability `A = aⁿ` |
| 2 | OpenFeign | Spring HTTP clients · declarative client `@FeignClient` · what happens behind a call · timeouts and logs |
| 3 | Eureka | From a service name to an address · registry cache · `name` vs `url` |
| 4 | Load balancing | Client-side vs server-side · Spring Cloud LoadBalancer · round robin (default) · other algorithms |
| 5 | Resilience | Cascading failures · Feign errors · timeouts and retries · circuit breaker and fallback |
| 6 | Wrap-up | Good practices, common pitfalls, final quiz |

---

## JobBoard services calling each other: the architecture

```mermaid
flowchart TB
    U["Client<br/>browser · Postman"]
    G["API Gateway<br/>Chapter 5"]
    E["Eureka Server<br/>:8761"]
    CA["Candidature<br/>:8085 · OpenFeign"]
    subgraph Providers
        C1["Candidat<br/>instance 1 · :8081"]
        C2["Candidat<br/>instance 2"]
        J["Job<br/>:8082"]
    end

    U == "POST an application" ==> G
    G == "route" ==> CA
    CA -- "fetch registry (cache)" --> E
    CA == "Feign · CANDIDAT (load balanced)" ==> C1
    CA == "Feign · CANDIDAT (load balanced)" ==> C2
    CA == "Feign · JOB" ==> J
    C1 -- "register + heartbeat" --> E
    C2 -- "register + heartbeat" --> E
    J -- "register + heartbeat" --> E
    CA -- "register + heartbeat" --> E
```

| Service | Technology | Port | Name in Eureka | Role in this chapter |
| --- | --- | --- | --- | --- |
| **Eureka Server** | Spring Boot (Spring Cloud Netflix) | 8761 | — | Registry of the services |
| **Candidature** | Spring Boot · MySQL · OpenFeign | 8085 | `CANDITATURE` | Consumer: calls Candidat and Job before saving an application |
| **Candidat** | Spring Boot · H2 | 8081 (+ other instances) | `CANDIDAT` | Provider, several instances |
| **Job** | Spring Boot · MySQL | 8082 | `JOB` | Provider |

> **Rule of thumb:** Eureka is still a **registry, not a proxy**. Candidature reads the registry, its load balancer picks an instance,
> and Feign calls that instance **directly**. No business request ever goes through Eureka.

---

## A synchronous call in a nutshell

| Step | What happens |
| --- | --- |
| **① Call a method** | The service calls `candidatClient.findById(4)`. It is a Java interface: Spring generated a **proxy** for it at start-up. |
| **② Build the request** | The proxy reads the Spring MVC annotations (`@GetMapping`, `@PathVariable`…) and builds the HTTP request. |
| **③ Select an instance** | The URL still contains a **name** (`http://CANDIDAT/...`). Spring Cloud LoadBalancer picks one instance from the cached Eureka registry. |
| **④ Send and wait** | The request goes to the chosen instance; the caller **waits**, within the configured timeouts. |
| **⑤ Decode** | A `200` response is turned into a Java object (DTO). An error status becomes a `FeignException`, to translate into a clear response. |

---

## Synchronous vs asynchronous

| Style | The caller waits? | Strengths | Limits | In JobBoard |
| --- | --- | --- | --- | --- |
| **Synchronous** (HTTP · OpenFeign) | ✅ Yes | Simple, immediate answer, natural for reads and checks | Latency adds up; if the provider is down, the caller fails too | Check the candidate and the job **before** saving an application |
| **Asynchronous** (messages · broker) | ❌ No | Services decoupled in time; one event, several consumers | Eventual consistency, harder to debug | Confirmation e-mail, interview request **after** the response |

> **Compound availability:** a request that crosses 3 services, each available 99.5 % of the time, succeeds only about **98.5 %** of the time
> (0.995³). Keep synchronous call chains short.

---

## Protecting a synchronous call

| Protection | What it does | With OpenFeign |
| --- | --- | --- |
| **Timeouts** | Bounds the waiting time, frees the thread | `spring.cloud.openfeign.client.config.<name>.connectTimeout` / `readTimeout` |
| **Error translation** | Turns a remote failure into 404, 503 or 502 instead of 500 | `ErrorDecoder` or `@RestControllerAdvice` on `FeignException` |
| **Retry** | Replays a **transient** failure, idempotent requests only | `Retryer` bean (disabled by default: `Retryer.NEVER_RETRY`) |
| **Circuit breaker** | Stops calling a failing service and answers at once | `spring.cloud.openfeign.circuitbreaker.enabled=true` + Resilience4j |
| **Fallback** | Gives a degraded answer or a clear error when the call fails | `@FeignClient(fallback = …)` or `fallbackFactory = …` |

---

## Workshop 6.1 — Synchronous communication with OpenFeign

| Part | Work | Where |
| --- | --- | --- |
| **1** | Prepare **Candidature**: OpenFeign dependency, `@EnableFeignClients`, DTOs as records | In class |
| **2** | Write `CandidatClient` and `JobClient`, apply the business rules (400 · 404 · 409), read the Feign logs | In class |
| **3** | Start **two Candidat instances** and observe client-side load balancing | In class |
| **4** | Set **timeouts** and translate remote errors (404 · 503 · 502) | In teams |
| **5** | Add a **circuit breaker** with Resilience4j and a fallback, then run the six test scenarios | In teams |

Technologies: Java 17 · Spring Boot 3.2.5 · Spring Cloud 2023.0.4 · Spring Cloud OpenFeign · Spring Cloud LoadBalancer · Spring Cloud Netflix Eureka Client · Resilience4j · MySQL · Maven · IntelliJ IDEA.

The detailed brief is available as a PDF: 👉 [Workshop brief — Synchronous communication with OpenFeign](AWD_Atelier6.1_Communication_Synchrone_OpenFeign_FR.pdf)

Deliverables per team:

- Candidature calling Candidat and Job through **OpenFeign**, by their Eureka names, with **no hard-coded URL**;
- the business rules applied: `201` for a valid application, `404` and `409` with clear messages;
- load balancing between two Candidat instances **visible in the logs**;
- timeouts, error translation and a **fallback** tested with Job stopped;
- clean, well-structured code;
- the project pushed to **GitHub**, with the screenshots in the README and the names of the team members.

> **Tip:** start **MySQL** and the **Eureka server** first, then **Candidat** and **Job**, then **Candidature**.
> A service may take up to 30 s to appear in the registry, and Candidature's load balancer keeps its list of instances in cache for 35 s:
> a new or stopped instance is not taken into account immediately.

> **Versions:** stay on **Spring Boot 3.2.5 / Spring Cloud 2023.0.4**. Mixing incompatible Spring Boot and Spring Cloud versions
> leads to start-up errors such as `no suitable HttpMessageConverter found`.

---

## Resources in this branch

| Resource | Description |
| --- | --- |
| `eureka-server/` | Spring Boot Eureka server (port 8761) |
| `api-gateway/` | Spring Cloud Gateway project from Chapter 5 |
| `candidat-service/` | Candidat microservice registered as an Eureka client (provider) |
| `job-service/` | Job microservice registered as an Eureka client (provider) |
| `candidature-service/` | Candidature microservice with `CandidatClient` and `JobClient` (consumer) |
| `AWD_Atelier6.1_Communication_Synchrone_OpenFeign_FR.pdf` | Workshop brief |

Course slides, the interactive course, the workshop brief and the chapter quiz: on the ESPRIT Blackboard space of the module.

---

## Previous and next

- ⬅ [Chapter 5 — API Gateway](https://github.com/badi3a/AWD-Training/tree/Chapter_05)
- 🏠 [Module home page (main branch)](https://github.com/badi3a/AWD-Training)
- ➡ Chapter 7 *(coming soon)*

---

## Main references

- C. Richardson, *Microservices Patterns*, Manning, 2018 · microservices.io: *Remote Procedure Invocation*, *Client-side discovery*, *Circuit Breaker*.
- S. Newman, *Building Microservices*, 2nd ed., O'Reilly, 2021.
- M. T. Nygard, *Release It!*, 2nd ed., Pragmatic Bookshelf, 2018.
- Spring Cloud OpenFeign reference documentation.
- Spring Cloud Commons reference documentation — *Spring Cloud LoadBalancer*.
- Spring Cloud Netflix reference documentation — *Service Discovery: Eureka Clients*.
- Spring Cloud Circuit Breaker and Resilience4j documentation.

---

## Instructor

<table>
  <tr>
    <td width="140" align="center" valign="top">
      <img src="https://avatars.githubusercontent.com/u/12083408?s=240&v=4" alt="Dr. Badia Bouhdid" width="120">
    </td>
    <td valign="top">
      <h3>Dr. Badia Bouhdid</h3>
      <p>
        Lecturer at <b>ESPRIT School of Engineering</b>, in charge of the
        <b>Distributed Web Architecture (AWD)</b> module for 4th-year Computer Engineering students.
      </p>
      <p>
        Teaching focus: software architecture, distributed systems, REST APIs and microservices,
        through problem-based learning and a single running example, <b>JobBoard</b>.
      </p>
      <p>
        <a href="mailto:badiaa.bouhdid@esprit.tn"><img src="https://img.shields.io/badge/Email-badiaa.bouhdid%40esprit.tn-7E0C6E?logo=gmail&logoColor=white" alt="Email"></a>
        <a href="https://www.linkedin.com/in/badiabouhdid"><img src="https://img.shields.io/badge/LinkedIn-badiabouhdid-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
        <a href="https://github.com/badi3a"><img src="https://img.shields.io/badge/GitHub-badi3a-181717?logo=github&logoColor=white" alt="GitHub"></a>
      </p>
    </td>
  </tr>
</table>

<div align="center">
<sub>Enjoy the journey into distributed systems.</sub>
</div>
