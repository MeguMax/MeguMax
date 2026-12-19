# Artem Serdiuk

**Full-Stack Software Engineer** · Poznań, Poland · Authorized to work in Poland

I build and run software for teams that review documents, manage sales and keep records in sync. I work mainly with TypeScript, Node.js, React and PostgreSQL. At LeafSplit I also train and evaluate classifiers in Python and PyTorch.

[Portfolio](https://megumax.github.io/MeguMax/) · [English CV](https://megumax.github.io/MeguMax/assets/CV-Artem-Serdiuk-EN.pdf) · [LinkedIn](https://www.linkedin.com/in/artem-serdiuk-4a3a15334/) · [Upwork](https://www.upwork.com/freelancers/~014b478981bfacdaf1) · [Email](mailto:artom.serdyuk.600@gmail.com)

## Selected work

### [Agency Assistant](case-studies/integration-platform.md)

I built and operate an Upwork agency’s internal sales platform. It prepares drafts from approved project records, keeps edits during background processing and checks delivery before a submission can be repeated.

A slow review screen was loading the entire application state. Targeted PostgreSQL reads brought the same view from 17.5–19.3 seconds to 1.5 seconds in a production check.

[Architecture and screenshots](case-studies/integration-platform.md) · [Engineering portfolio PDF](https://megumax.github.io/MeguMax/assets/Engineering-Portfolio-EN.pdf)

### [Legal document review](case-studies/legal-workflow.md)

An email can contain documents for several cases. I built a review interface and worker that separate the cases, preserve corrections and detect duplicate document packages across emails.

[TypeScript source](https://github.com/MeguMax/Adam-automatization) · [Regression tests for duplicate packages](https://github.com/MeguMax/Adam-automatization/commit/eab2288ce7e087447b58e705c5ef1e532be70953)

### [PatientNow and GoHighLevel](case-studies/patientnow-ghl.md)

I built synchronization for contacts, appointments and blocked calendar time. Repeated events are checked before processing. A reconciliation job finds missing updates and flags uncertain matches for review.

[Design and verification](case-studies/patientnow-ghl.md) · TypeScript, Fastify, AWS SQS FIFO, DynamoDB, Terraform

### [LeafSplit · Applied machine learning](case-studies/more-work.md)

As Backend Lead on the core team, I implemented training and batch inference in PyTorch. I compared models on the same labeled examples across 29 tasks and packaged a trained classifier that runs offline on a laptop CPU.

## More code and client work

- [Wishlist](https://github.com/MeguMax/wishlist-app) · React, TypeScript, Supabase, shared reservations and live chat.
- [Candidate management dashboard](https://github.com/MeguMax/test-task-for-JotSolutions) · React and Express take-home with optimistic updates and Prisma transactions.
- [Client integrations](case-studies/client-automations.md) · Stripe, Shopify, GoHighLevel and API automation.
- [Client portfolio](case-studies/upwork-client-portfolio.md) · Screenshots and links to the original work.

Open to full-stack, backend and AI product engineering roles in Poznań and remotely.
