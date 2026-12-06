<div align="center">
  <img src="frontend/src/style/images/logo-icon.svg" width="96" alt="Nexaflow logo" />
  <h1>Nexaflow ERP CRM System</h1>
  <p>Open-source enterprise resource planning and customer relationship management</p>
</div>Nexaflow is a full-stack ERP and CRM application adapted for small businesses to manage customers, products, inventory, invoices, quotations and payments in a single interface. It uses the MERN stack with TypeScript, Ant Design and Redux.
Features
- Invoice and payment management
- Quotation management
- Customer and lead management
- Products, product categories and inventory stock
- Tax and payment mode configuration
- Single-owner administration
Technology stack
Layer	Technology
Frontend	React, TypeScript, Vite, Ant Design, Redux Toolkit
Backend	Node.js, Express, TypeScript
Database	MongoDB, Mongoose
Authentication	JWT, bcryptjs


Local development
Clone this repository and open the directory containing backend and frontend. Configure backend/.env with your own MongoDB connection string and a strong JWT secret. Never commit credentials or real environment files. Use the setup wizard if the database has not been initialized.

Run npm ci in each of the backend and frontend directories on first installation. Then start each server in a separate terminal using npm run dev and open http://localhost:3000. MongoDB Atlas requires internet connectivity and an allowed client IP address.
Getting started
1.Clone the repository

2.Create Your MongoDB Account and Database Cluster

3.Edit the Environment File

4.Update MongoDB URI

5.Install Backend Dependencies

6.Run Setup Script

7.Run the Backend Server

8.Install Frontend Dependencies

9.Run the Frontend Server
Documentation
Advanced, implementation-level documentation for developers who need to extend, customize, and operate this repository. It covers both backend (Express/Mongoose) and frontend (React/Vite/Redux), and it is written for the deployment shape this code actually implements: one admin (the business owner), one company, one database — no tenants, no staff roles, no branch hierarchy in the access-control layer.
Scope note: statements describing the code describe this repository snapshot (based on upstream version 4.1.0). Statements labelled Recommendation are hardening or enhancement advice, not current behaviour. Check [12-troubleshooting-and-known-gaps.md](./doc/12-troubleshooting-and-known-gaps.md) before assuming a feature is wired up.

Start here
If you want to…	Read
First-time setup (DATABASE env, wizard, CLI, reset)	[00-first-time-setup.md](./doc/00-first-time-setup.md)
Understand the whole system in 20 minutes	[01-architecture.md](./doc/01-architecture.md)
Change or add backend behaviour	[02-backend-development.md](./doc/02-backend-development.md)
Know the exact HTTP API	[03-backend-api-reference.md](./doc/03-backend-api-reference.md)
Change or add frontend behaviour	[04-frontend-development.md](./doc/04-frontend-development.md)
Build a CRUD screen or form quickly	[05-frontend-component-playbook.md](./doc/05-frontend-component-playbook.md)
Understand schemas, settings, numbering, money/date	[06-data-model-and-settings.md](./doc/06-data-model-and-settings.md)
Reason about login, tokens, and hardening	[07-authentication-and-security.md](./doc/07-authentication-and-security.md)
Add a new entity end-to-end	[08-extend-entity-playbook.md](./doc/08-extend-entity-playbook.md)
Rebrand / change PDF / change language / change workflow	[09-customization-playbook.md](./doc/09-customization-playbook.md)
Run the business as the solo owner	[10-solo-owner-operations.md](./doc/10-solo-owner-operations.md)
Deploy, configure environments, back up, upgrade	[11-deployment-operations.md](./doc/11-deployment-operations.md)
Debug a broken build or suspicious behaviour	[12-troubleshooting-and-known-gaps.md](./doc/12-troubleshooting-and-known-gaps.md)


Documentation conventions
- Paths are relative to the repository root unless stated otherwise. Backend code lives in backend/src; frontend code lives in frontend/src.
- Environment variables are written in UPPER_SNAKE_CASE; setting keys stored in MongoDB are written in lower_snake_case.
- Entity means the lowercase URL token derived from a model filename (Client.ts → /client). Model is the capitalized Mongoose model name (Client).
- owner means the single admin account created by npm run setup. The Admin schema's role enum contains only owner.
- Code samples are trimmed to the relevant lines; read the linked file for full context.
- Mermaid diagrams render in most Markdown viewers. If yours does not, the adjacent tables carry the same information.
The shape of the application
```mermaid
flowchart LR
  owner[Single Owner / Browser] --> ui[React SPA :3000]
  ui -->|Bearer token + JSON| api[Express API :8888]
  api --> mongo[(MongoDB)]
  api --> files[(Local uploads / PDFs)]
  api --> smtp[Resend / email - optional]
  api --> ai[OpenAI - optional]
```
- Frontend: React 19 + ReactDOM 19, Vite 8, Ant Design 6, Redux Toolkit + combineReducers, React Router 6, TypeScript 5 (strict typecheck via npm run typecheck, npm test for characterization tests).
- Backend: TypeScript on Node 20 (strict typecheck, CommonJS build to dist/), Express 5, Mongoose 8, Joi validation, JWT + bcryptjs, multer/express-fileupload, Pug + html-pdf. Run npm run dev for src/ via tsx watch, or npm run build && npm start for the compiled app.
- Persistence: MongoDB is the source of truth for business documents and settings. The frontend mirrors settings and auth state in localStorage.
Reading the code: the three "engines"
Most customization work is a change to one of three convention-driven engines rather than to dozens of files:
1. Entity convention engine — backend/src/models/utils/index.ts scans src/models/appModels/*.ts and derives entity names, model names, controller names, and the full REST route set. Adding a model file automatically creates CRUD routes unless a custom controller overrides them.
2. CRUD controller factory — backend/src/controllers/middlewaresControllers/createCRUDController/index.ts binds a Mongoose model to nine generic handlers (create, read, update, delete, list, listAll, search, filter, summary).
3. Frontend config-driven CRUD UI — frontend/src/modules/CrudModule/CrudModule.tsx + DynamicForm render list/create/read/update/delete screens from a small config object and a fields map.
Learn these three files first; they are the highest-leverage files in the repository.
Single-admin design: what it means in practice
Concern	Current behaviour	Consequence for customization
Identity	Admin with role: 'owner' only (backend/src/models/coreModels/Admin.ts)	No role checks to configure; if you need staff, add a role field and authorization middleware deliberately.
Tenancy	No companyId/`tenantId` on business documents	Do not advertise multi-tenancy; one database == one business.
Ownership	createdBy on Client, Invoice, Payment points at the owner	Used for audit/attribution, not for row-level access control.
Branches	A legacy multi-branch setting exists in defaults	It is a setting only; navigation/ACL does not implement branch isolation.
Sharing	Bearer token per login, tracked in AdminPassword.loggedSessions	Logout invalidates the token; sharing the account means sharing full access.


See [07-authentication-and-security.md](./doc/07-authentication-and-security.md) and [10-solo-owner-operations.md](./doc/10-solo-owner-operations.md).
Maintenance rule for these docs
When you change a convention, update the matching doc in the same commit:
Code you change	Doc to update
models/utils/index.ts, model filenames, route patterns	01, 02, 03, 08
createCRUDController/*, response envelope, status codes	02, 03
router/routes.tsx, CrudModule, DynamicForm, Redux slices	04, 05, 08
Mongoose schemas, default settings JSON	06
Auth/session/token handling	07
Setup/reset/env/deploy scripts	10, 11, 12


Quick verification checklist after any change
# from repository root
cd backend && npm run dev        # Terminal 1: API on :8888
# In a separate terminal opened at the project root:
cd frontend && npm run dev       # Terminal 2: SPA on :3000
# Browser: http://localhost:3000; use your configured administrator credentials
Then confirm: login works, list pages load, create/edit/delete works, PDF download works (/download/invoice/<file>), settings persist after reload, and no console/network errors. See [12-troubleshooting-and-known-gaps.md](./doc/12-troubleshooting-and-known-gaps.md) for the known broken spots in this snapshot.
Contributing
1.How to contribute

2.Reporting issues

3.Working on issues 

4.Submitting pull requests

5.Commit Guidelines

6.Coding Guidelines

7.Questions
License and attribution
Nexaflow is an adapted and rebranded open-source project distributed under the GNU Affero General Public License v3.0 (AGPL-3.0). See LICENSE for the license terms.

This project is based on an existing open-source ERP/CRM application by Salah Lalami and upstream contributors. Original attribution and upstream project information are retained in [UPSTREAM-README.md](UPSTREAM-README.md) and [MAINTAINERS.md](MAINTAINERS.md). Nexaflow is a modified university project, not an official upstream release or hosted service.
