# Fragments First
### Your words matter. Even the broken ones.

**A trauma-informed, AI-assisted medical documentation platform that transforms fragmented patient narratives into structured medical histories while preserving uncertainty, privacy and patient autonomy.**

[Live Application](https://fragments-first.vercel.app) · [Video Demonstration](https://www.youtube.com/watch?v=0QvGvXB5W50) · [GitHub Repository](https://github.com/Reva-Shukla/FragmentsFirst)

**Challenge:** Prompt Wars × Hoollow  
**Chosen Vertical:** Societal Benefit  
**Domain:** Healthcare Technology · Artificial Intelligence

---

## 1. Problem Statement

Medical documentation often assumes that patients can remember events clearly, arrange them chronologically and communicate their experiences in a structured way.

This assumption can create difficulties for people experiencing distress, uncertainty, fragmented memories or communication barriers.

Important details may be omitted simply because a patient cannot recall exactly when something happened or how to explain it.

Fragments First addresses this communication gap through an AI-assisted documentation workflow that adapts to the patient's account rather than forcing the patient to adapt to rigid documentation formats.

Our guiding principle is simple:

**A fragmented story is still worth documenting.**

## 2. Target Persona

Our primary persona is a patient who:

- Has difficulty recalling medical experiences chronologically.
- May remember symptoms or events in fragments.
- Is uncertain about dates, sequences or specific details.
- Needs time and flexibility to communicate personal experiences.
- Wants control over how their information is reviewed and shared.

Our secondary persona is a healthcare professional who needs structured, patient-approved information while retaining access to the original account for context.

## 3. How Our Assistant Works

Fragments First follows a five-stage workflow:

**Express → Clarify → Reconstruct → Review → Share**

### Stage 1: Express

Patients describe their experiences in their own words.

The platform supports written and voice-assisted documentation, allowing users to communicate without having to produce a perfectly organized medical history.

### Stage 2: Clarify

The clarification workflow helps gather additional context through guided questions.

It accommodates incomplete information and does not require patients to invent dates, details or chronological sequences they cannot remember.

### Stage 3: Reconstruct

Google Gemini assists in organizing fragmented narratives into structured medical histories.

The reconstruction process is designed to retain the source information and distinguish known details from uncertainty.

The original patient narrative remains preserved.

### Stage 4: Review

Patients can compare their original narrative with the AI-assisted reconstruction.

They retain control over whether to approve a particular reconstruction version.

### Stage 5: Share

Approved information can be accessed by assigned healthcare professionals only when the required authorization and active patient consent conditions are satisfied.

Reconstruction approval and permission to share are separate decisions.

---

## 4. Context-Aware Assistant Logic

The assistant is designed around the information provided by the patient rather than assuming every account is complete.

| Patient context | Intended system behaviour |
|---|---|
| Complete information | Organize the available details into a structured narrative. |
| Missing dates | Preserve the uncertainty rather than inventing dates. |
| Fragmented chronology | Retain known relationships without forcing an unsupported timeline. |
| Incomplete descriptions | Use guided clarification to gather additional context. |
| Uncertain details | Preserve uncertainty instead of presenting assumptions as facts. |
| Patient edits | Keep the original account available for comparison. |
| Reconstruction not approved | Do not treat it as an approved version for professional sharing. |
| Consent revoked | Block subsequent protected access requiring that consent. |

The assistant supports documentation and organization. It does not independently diagnose conditions, recommend treatments or replace professional judgment.

---

## 5. Core Features

### Patient Workspace

- Guided medical history intake.
- Private narratives and drafts.
- Written and voice-assisted documentation.
- Gemini-powered narrative reconstruction.
- Original and reconstructed narrative comparison.
- Supporting medical records.
- Reconstruction-specific approval.
- Consent management and access revocation.

### Professional Workspace

- Assigned patient records.
- Patient-approved medical histories.
- Structured narrative review.
- Documentation and reporting.
- Audit trails and accountability.

### Privacy and Security

- JWT-based authentication.
- Role-based authorization.
- Professional assignment verification.
- Active and unexpired consent validation.
- Reconstruction-specific patient approval.
- Consent receipts and audit events.
- Access revocation.
- Isolated public demonstration sessions.

---

## 6. System Architecture

The application uses a modular full-stack architecture.

```mermaid
flowchart TD
    A[Patient Portal] --> F[React Frontend]
    B[Professional Portal] --> F
    F --> C[FastAPI Backend]
    C --> D[Authentication and Authorization]
    C --> E[Consent and Approval Validation]
    C --> G[AI Processing Layer]
    G --> H[Google Gemini]
    C --> I[SQLAlchemy]
    I --> J[(PostgreSQL)]
    C --> K[Audit Logging]
```

The frontend handles user interaction, while the backend enforces authentication, authorization, consent and approval requirements.

Patient approval applies to a specific reconstruction version. Professional access additionally requires assignment and active, unexpired consent.

---

## 7. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, JavaScript, Vite, HTML, CSS |
| Backend | Python, FastAPI, REST APIs |
| AI integration | Google Gemini |
| Database | PostgreSQL, Neon |
| ORM | SQLAlchemy |
| Database migrations | Alembic |
| Authentication | JWT |
| Backend testing | Pytest |
| Frontend deployment | Vercel |
| Backend deployment | Render |

---

## 8. Testing and Evaluation

We distinguish software functionality from AI reconstruction quality and clinical effectiveness.

### Software Testing

Backend regression tests cover application behavior, authentication, authorization, consent enforcement and demo-session isolation.

Frontend linting and production builds are used to check application integrity.

```bash
npm run lint
npm run build
```

Backend tests can be executed using:

```bash
python -m pytest backend/tests
```

Run the backend test suite in an appropriate disposable test environment because tests may recreate local test databases and synthetic files.

### AI Reconstruction Evaluation

Live Gemini-powered reconstruction has undergone functional testing.

We identify the following metrics for evaluating reconstruction quality:

| Metric | What it measures |
|---|---|
| Factual consistency | Whether reconstructed claims are supported by the original narrative. |
| Information completeness | Whether relevant source information is retained. |
| Unsupported additions | Claims introduced without support from the source. |
| Uncertainty preservation | Whether uncertain details remain explicitly uncertain. |
| Chronological accuracy | Whether known temporal relationships are preserved. |

We do not claim quantitative clinical accuracy or formal clinical validation without documented evaluation results.

---

## 9. Security, Privacy and Responsible AI

Patient narratives can contain highly sensitive information. Privacy and patient control are therefore central design requirements.

Our implementation includes:

- Authentication and role-based access controls.
- Professional assignment verification.
- Consent validation on protected access.
- Version-specific patient approval.
- Access revocation.
- Audit logging.
- Isolated synthetic demonstration sessions.

### Public Demonstration

The hosted application provides isolated demonstration sessions using synthetic patient information and a dedicated demo database.

The public demo uses simulated AI responses. Certain capabilities, including live transcription and file handling, are restricted in the demonstration environment.

**Do not enter real or sensitive medical information into the public demonstration.**

### Limitations

AI-generated reconstructions may omit context, introduce unsupported details or misrepresent uncertain information.

Our safeguards reduce certain risks but cannot eliminate them.

Fragments First is a documentation-support prototype. It is not a diagnostic or treatment system and has no established clinical validation.

---

## 10. Assumptions

Our design is based on the following assumptions:

1. Patients should be allowed to describe experiences in their own words.
2. Missing information should remain missing rather than being fabricated.
3. AI-generated reconstructions should remain distinguishable from original patient statements.
4. Patients should review and approve reconstructed information.
5. Approval to reconstruct information must not automatically grant permission to share it.
6. Healthcare professionals should only access information when assignment and consent requirements are satisfied.
7. AI assistance must not replace clinical judgment.

---

## 11. Who Benefits and Who Could Be Harmed?

### Potential Benefits

**Patients:** More flexible documentation, guided clarification and greater control over personal narratives.

**Healthcare professionals:** Structured, patient-approved information that can be reviewed alongside original accounts.

**Healthcare systems:** A potential approach to improving the completeness and organization of patient-provided documentation.

### Potential Harms

- AI-generated content may misrepresent a patient's experience.
- Important context may be omitted.
- Sensitive information may be exposed through unauthorized access.
- Language, disability or limited digital access may create accessibility barriers.
- Users may mistakenly interpret generated documentation as clinically verified information.

### Mitigation

We preserve original narratives, support patient review, separate reconstruction approval from sharing consent and enforce access restrictions at the backend.

Independent clinical validation, accessibility evaluation and further security assessment remain necessary.

---

## 12. Deployment and Setup

### Live Application

https://fragments-first.vercel.app

### Local Development Prerequisites

- Python 3.13
- Node.js 24
- npm
- Git
- Gemini API key for live AI functionality

### Clone the repository

```bash
git clone https://github.com/Reva-Shukla/FragmentsFirst.git
cd FragmentsFirst
```

### Install dependencies

```powershell
npm ci
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade "pip>=26.2"
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt -c backend/requirements.lock
Copy-Item backend/.env.example backend/.env
```

Configure the environment variables using the provided template.

Important configuration includes:

- `SECRET_KEY`
- `GEMINI_API_KEY`
- `DEMO_MODE`
- `TRANSCRIPTION_PROVIDER`

Never commit API keys, database credentials or environment files.

### Start the backend

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --app-dir backend --host 127.0.0.1 --port 8000
```

### Start the frontend

In a separate terminal:

```bash
npm run dev -- --host 127.0.0.1
```

| Service | Local address |
|---|---|
| Frontend | http://127.0.0.1:5173 |
| Backend | http://127.0.0.1:8000 |
| API documentation | http://127.0.0.1:8000/docs |
| Health endpoint | http://127.0.0.1:8000/health |

For cloud deployment, database migrations and additional configuration, refer to:

- [Deployment Guide](DEPLOYMENT.md)
- [Backend Documentation](backend/README.md)

---

## 13. Future Scope

- Quantitative evaluation using held-out synthetic narratives.
- Comparison against non-AI documentation baselines.
- Healthcare professional feedback.
- Improved multilingual accessibility.
- Further security and privacy evaluation.
- Clinical usability and safety assessment.

---

## 14. Team and Contributions

Fragments First was developed collaboratively by:

- Reva Shukla
- Jiya Anand
- Manan Khandelwal
- Kalash Watts

This repository represents the team's collaborative project. Individual contributions should be credited according to the work performed.

---

## 15. AI Disclosure

Google Gemini is integrated into the AI-assisted documentation workflow.

AI-assisted development tools were used during implementation, debugging and documentation. The demonstration video uses AI-generated narration, and the project thumbnail uses AI-generated artwork.

---

## 16. Disclaimer

Fragments First is a research and educational prototype. It is not clinically validated and must not be used as an independent basis for medical diagnosis or treatment.

---

*Because even when memories are fragmented, every patient's story deserves to be heard.*
