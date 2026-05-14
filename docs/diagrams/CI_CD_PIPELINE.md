# CI/CD Pipeline

```mermaid
flowchart LR
    dev["Commit / Pull Request"]
    checkout["Checkout"]
    java["Setup Java 21"]
    backend["Backend: ./mvnw test"]
    node["Setup Node 22"]
    corepack["Corepack + pnpm 10.22.0"]
    install["pnpm install --frozen-lockfile"]
    lint["pnpm lint"]
    build["pnpm build"]
    test["pnpm test"]
    result["Resultado CI"]

    dev --> checkout
    checkout --> java --> backend --> result
    checkout --> node --> corepack --> install --> lint --> build --> test --> result
```
