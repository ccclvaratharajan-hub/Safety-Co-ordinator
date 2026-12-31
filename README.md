# Safety Coordinator App

A reusable safety-coordination workspace for different projects. The initial design is an interactive dashboard prototype with sample records.

## Repository setup

Create a new repository called `safety-coordinator-app` in your GitHub account. Choose Private. Leave the automatic README option off because this pack includes one.

Extract the ZIP and upload **both files** (`index.html` and `README.md`) to the repository root, then commit. Keep this as its own project alongside your ELU and HIP repositories.

## Run the demo

Open `index.html` in Chrome, Edge or another modern browser. It has no external dependencies.

The main workspace is Safety Coordinator. Project names, project types, areas, contractors, templates and approval roles will be configurable as the project-management module is built. The current sample uses Zone A, Zone B, Zone C and Common Area; it is not tied to a school.

## Current features

Safety sidebar, work-area filtering, search, sample record details, draft entry, local photo preview, inspection checklist preview, CSV export and print.

## Current data behaviour

Sample records are labelled. Drafts and checklist changes remain in the current tab only. Refreshing restores the samples. Photos are previewed locally and are not uploaded.

Production authentication, shared storage, separate project datasets, real authorisation, notifications and approved form layouts are future work. Repository visibility alone does not create an authenticated live website; hosting and access control need a separate setup.

Submitted RA originals and existing ELU/HIP projects have not been changed.
