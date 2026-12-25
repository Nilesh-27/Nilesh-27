<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./trefoil.png">
  <img width="100%" src="./trefoil.gif" alt="Nilesh Dokuparthi — Java, Cloud, Backend Systems and API Security">
</picture>

I’m **Nilesh**. I build Java backends and explore what happens between an incoming request and a database write. Two questions keep coming up in my projects. Who’s allowed to make this change? What happens if the same request arrives twice?

[LinkedIn](https://linkedin.com/in/nilesh-dokuparthi-8a7910226) · [Email](mailto:dnileshmohan@gmail.com) · [LeetCode](https://leetcode.com/klu_2100031703/) · [HackerRank](https://www.hackerrank.com/h2100031703)

## `~/projects`

### [Nexus](https://github.com/Nilesh-27/nexus) · Order and logistics backend

I’m building Nexus as a modular monolith. Orders and logistics share one deployment, so I can work on the boundaries between them before taking on the cost of running separate services.

**Java 21 · Spring Boot · PostgreSQL**

<details>
<summary><strong>Debug a design problem with me</strong> — the client timed out. Did the order go through?</summary>

A customer submits an order. The database commits the transaction, but the connection drops before the client gets a response. The client retries.

My design for handling that retry would start with an **idempotency key**. The client sends the same key on both attempts. The server stores it alongside the order in one transaction, with a unique constraint scoped to the customer.

| On retry | Expected behavior |
| --- | --- |
| Same key, same order | Return the original order ID |
| Same key, different order | Reject the conflicting request |
| Two identical requests arrive together | Let the database enforce uniqueness and return one order ID |

The test I’d write first sends both requests in parallel and checks that exactly one order exists.

</details>

### [SentinelHR](https://github.com/Nilesh-27/SentinelHR) · Employee management

Follow an HTTPS request from the NGINX reverse proxy to a containerized Spring Boot application.

**Spring Boot · Docker · NGINX**

### [MCIS](https://github.com/Nilesh-27/mcis-security-system) · Access control

Can someone read a document at a higher clearance level? Can they write to a lower one? This project explores both rules through the Bell–LaPadula model.

**Java · Spring Boot · Keycloak**

## `~/on-call` · Can you fix the 502?

**02:17 UTC** · A simulated incident inspired by SentinelHR

You’ve just moved NGINX and Spring Boot into separate Docker Compose services on the same network. The app is healthy, but every request through NGINX fails.

```console
$ curl -s -o /dev/null -w "%{http_code}" https://hr.example.com/employees
502
$ docker compose logs --tail=1 nginx
nginx | connect() failed (111: Connection refused) while connecting to upstream, upstream: "http://127.0.0.1:8080/employees"
$ docker compose logs --tail=1 api
api   | Tomcat started on port 8080 (http)
```

**What would you try first?** Open a choice to see the outcome.

<details>
<summary>A · Give Spring Boot another 30 seconds to respond</summary>

**Still 502.** The connection was refused immediately. A longer timeout helps when the upstream is slow. Here, the first clue is the address NGINX is calling.

</details>

<details>
<summary>B · Change the upstream address to the Compose service name</summary>

**200 OK.** Inside the NGINX container, `127.0.0.1` points back to NGINX’s own container. Docker’s internal DNS resolves `api` to the Spring Boot service.

```diff
- proxy_pass http://127.0.0.1:8080;
+ proxy_pass http://api:8080;
```

After reloading NGINX, verify the same request through the public endpoint. I’d add that check to deployment so a healthy app can’t hide a broken route.

</details>

<details>
<summary>C · Renew the TLS certificate</summary>

**Still 502.** The client already completed the TLS handshake and received an HTTP response. The log points to the next connection, from NGINX to Spring Boot.

</details>

## `~/collaborate`

I’m looking for cloud-native projects where I can work on APIs, deployment, or access control. [Tell me what you’re building →](mailto:dnileshmohan@gmail.com)
