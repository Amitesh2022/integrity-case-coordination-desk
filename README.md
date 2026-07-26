# Integrity Case Coordination Desk

## One-sentence benefit

Helps authorised teams record, assign, and follow integrity concerns with a clear decision trail.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Integrity Case Coordination Desk](docs/screenshot.png)

## Main features

- View integrity cases and authorised owners.
- Search by concern, department, owner, or progress.
- Add a new case.
- Move cases through review and resolution.
- See urgent work and resolved cases.

## Technology used

Angular runs the browser experience. Java and Spring Boot run the shared service.

## Installation instructions

1. In `backend`, run `mvn spring-boot:run`.
2. In another terminal, run `npm install` and `npm start`.
3. Open the local address shown in the terminal.

## Commercial licensing/contact

For commercial use, adaptation, or support, contact the repository owner through GitHub.

## Business problem and users

Organisations need a controlled way to handle suspected conflicts, bribery, improper influence, or misuse of resources. This product helps authorised ethics, compliance, legal, and investigation teams coordinate their response.

## Key workflows

- Find an integrity case.
- Review its owner, priority, and status.
- Add a new concern.
- Move a case toward resolution.
- Review the prevention and response plan.

## Angular highlights

Angular provides a structured multi-section product, live information, fast status calculations, and predictable updates. Automated checks protect the main experience.

## Java backend highlights

The Java service can list, search, add, and update integrity cases. It checks incoming information, gives clear errors, reports its health, and includes Java tests.

## Architecture and state flow

The browser calls the Java service. The service checks requests and keeps the shared case information. The browser refreshes immediately after a saved change.

## Accessibility and responsive behaviour

The product uses clear headings, labelled search, keyboard-friendly buttons, text status labels, strong contrast, and layouts that adapt to smaller screens.

## Verification commands

Run `npm test`, `npm run build`, `mvn test`, and `mvn package`.

## Project structure

- `src/app` contains the Angular product.
- `backend` contains the Java service and tests.
- `docs` contains the screenshot and demo.

## Tradeoffs

The example uses fictional cases and in-memory records. A production service would require strict access controls, confidentiality rules, audit records, and a permanent database.

## Roadmap

Add confidential intake, access roles, evidence handling, deadlines, prevention actions, anonymised reporting, and multilingual support.
