---
title: "Policy engine for a data space"
date: 2026-12-03
description: "A data space runs jobs for parties that do not fully trust each other. Agreements answer six questions about every access, and a policy engine enforces them."
theme: governance-as-architecture
format: explainer
indicate: false
---

## A job consists of two sides: a description of the job and the data needed to create the result

A data space runs jobs that require data access to participants' data across the network. A job consists of two sides: a description of the job, and the data needed to create the result from the job.

> The **control plane** carries the job description: the information used to decide whether and how a job may run. The **data plane** carries the job instructions: the code that runs against the data.

```mermaid
flowchart TB
  DU[Data User] -- delegates --> R[Researcher]
  R -. writes .-> J
  subgraph J[Job]
    direction TB
    JD[Job description: control plane]
    JI[Job instructions: data plane]
  end
  DP[Data Provider] -- delegates --> DS[Data Steward]
  DS -. writes .-> D
  subgraph D[Data]
    O[Data object]
  end
  J -. write .-> E[Execution environment]
  D -. write .-> E
```

*Figure 1: The Data User writes the job description (control plane) and the job instructions (data plane). The Data Provider writes the data object. Both are pushed to the execution environment.*

The Data User writes the instructions for the job. These may take the form of an observational study on real-world data (federated analysis) or training a machine learning model (federated learning).

## The data follow a common language for analytics and artificial intelligence

The Data Provider harmonizes their data to standard semantic vocabularies, so that the data follow a common meaning, and to a standard structure, so that the data follow a common grammar. Together this makes up a common language. For health data, the Observational Medical Outcomes Partnership Common Data Model is such a common language for analytics and artificial intelligence.

## Either side does not necessarily trust the other

Both the instructions and the data are needed to execute the job. This is where things get complicated, because either side does not necessarily trust the other.

As a Data Provider, I have legal obligations to protect personal data. Moreover, I invested a great deal to gather, clean and store that data. I want it to be used, but not taken.

As a Data User, my job instructions can encode trade secrets and intellectual property. They are part of a product that I may want to bring to market. Sharing them may invalidate a patent or give a competitor insight into my work.

To both parties, sharing instructions can pose a security risk: code or data may be stolen, or used to gain unwanted access. Instructions are a special case of data: code is data too, and it can be stolen or misused in the same way.

> The ideas in this post mainly protect the Data Provider's data. How to protect the Data User's instructions is still an open question.

## Agreements answer six questions about every access

To address this issue, we need several things: agreements, a way to make them binding, and a way to enforce them.

The agreements answer six questions:

1. Who gains access?
2. On whose behalf?
3. To what resources?
4. For which actions?
5. Under what conditions?
6. For how long?

## Agreements are binding through an accession agreement and terms of use

- Agreements are made legally binding through an accession agreement and terms of use. A data space may already have these, but they may need rework.
- These agreements take effect between the participants themselves, and parties can appeal to each other to abide by these rules.

## Enforcing agreements: a rule combines what labels on the data alone cannot

1. **Who gains access?** A Data User requests a verifiable credential. The verifiable credential is added to the Data User's wallet.
2. **On whose behalf?** The Data User (an organization) delegates the access rights to a researcher (an employee). The Data Provider (a hospital) grants access rights to the Data User, and provides this grant as "delegation evidence".

> Attribute-based access control is used to manage access. Attributes originate from the requester (for example: commercial), the action, the resource and the environment (for example: study identifier, date and time). A rule combines these attributes. Labels on the data asset alone cannot combine them.

3. **To what resources?** The resource attribute, for example the intensive care dataset.
4. **For which actions?** The action attribute, for example training a model.
5. **Under what conditions?** Conditions come in two flavors: constraints and obligations. Constraints are checked at the moment of the access request, and cover things like the purpose, the validity period and such. Obligations carry on and apply after access, and often include things such as "no redistribution".
6. **For how long?** The access request is enforced at a gateway. This usually takes the form of an application programming interface. Here the gateway checks a "valid from" and a "valid until" condition, so access holds only for the agreed period.

> A **verifiable credential** is a digitally signed statement about an organization or person, such as "this is a commercial party". A **wallet** is where its holder keeps such credentials. **Delegation evidence** is the Data Provider's signed record of which rights it granted, to whom.

A combination of attributes can be used for granular access control:

| Rule | Description | Subject | Action | Resource | Effect |
|---|---|---|---|---|---|
| 100 | Always allow observational research | Any | Observational study | Intensive care datasets | Allow |
| 200 | Allow non-commercial parties to train models | Non-commercial | Train model | Intensive care dataset | Allow |
| 1 | Deny by default; only allow specific allow rules to override | Any | Any | Any | Deny |

## What this could look like for a data space: a first gate that ensures a minimal set of policies is always adhered to

```mermaid
flowchart LR
  U[Data User] -- request --> P[Data space policy engine] -- request --> D[Data Provider]
```

*Figure 2: The Data User sends a request to the data space's rules engine. Only a request that passes is sent on to the Data Provider.*

The Data User sends a request. The data space does a screen against its own policies. Only requests that pass this first gate can be transmitted to Data Providers. That way, the data space ensures a minimal set of policies that is always adhered to.

## Open questions

These ideas leave the following questions open:

- How do we protect the Data User's job instructions, which can encode trade secrets and intellectual property?
- Does a Data Provider also add its own rules?
- Does the data space's minimal set also run at each Data Provider, besides the first gate? If so, how would the data space know it has not been changed there?
- Which decisions can rules make, and which stay with people, such as ethics approval and the Data Provider's authorization to run a study?
- Who issues the verifiable credential, and on which trust framework?
- How are obligations such as "no redistribution" enforced after access?
- What is the right legal term for participants holding each other to the agreements?
- Do the accession agreement and terms of use need rework?
