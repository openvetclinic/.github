# OpenVetClinic

OpenVetClinic is a free, open-source veterinary practice management system. It gives the front desk, clinicians, and support staff at a small-animal or mixed-practice clinic one self-hosted, browser-based workspace.

## Project goals

- **Coordinate the clinic day.** Manage client and patient records, book appointments, plan staff shifts, and track patients from check-in to checkout on a live status board.
- **Keep care documented and visible.** Use structured SOAP notes, track inpatient treatments, and manage boarding and kennel occupancy.
- **Reduce double entry.** Connect clinical work to billing and inventory, and support follow-up with appointment reminders and clinic reports.

The focus is a single clinic. Broader workflows for multi-location groups are deferred. See the [product requirements](https://github.com/openvetclinic/openvetclinic/blob/main/documentation/requirements.md) for scope and priorities and the [progress tracker](https://github.com/openvetclinic/openvetclinic/blob/main/documentation/progress.md) for what's implemented and what remains.

## Main repository

[openvetclinic/openvetclinic](https://github.com/openvetclinic/openvetclinic) contains the application and its documentation. The application uses TypeScript, React with Vite, NestJS, and PostgreSQL. It's licensed under the [MIT License](https://github.com/openvetclinic/openvetclinic/blob/main/LICENSE).

## Try it or contribute

- Try the workflows with fictional clinic data in the [live demo](https://demo.openvetclinic.com/) or follow the [local demo instructions](https://github.com/openvetclinic/openvetclinic#try-the-demo). The demo is not for production use.
- Browse the [getting-started guide](https://github.com/openvetclinic/openvetclinic/blob/main/docs/wiki/Getting-Started.md) to learn the workspace.
- Before proposing a change, check the requirements and progress tracker above, then follow the [test instructions](https://github.com/openvetclinic/openvetclinic#tests) to verify your changes.
