# Pre-commit Platform Conference Talk

## Talk Overview

* Title: Shift Left with pre-commit: Accelerating IaC Quality and Velocity
This 35‑minute session will be delivered both as a recorded screencast (broken into digestible segments) and as a live, interactive presentation with polls and Q&A.
* Audience: Individual contributors in platform engineering, weighted toward beginners but inclusive of experienced pre‑commit users.
Engineers will come from mixed backgrounds — Terraform, CloudFormation, Ansible, Kubernetes manifests and proprietary YAMLs for internal platforms — and will appreciate examples that show how to codify enterprise conventions (e.g. security group descriptions).

### Objectives

* Inspire IaC engineers to adopt pre‑commit for faster feedback and better quality.
* Demonstrate how software craftsmanship practices (linting, testing, conventions) apply to IaC and other “‑as‑Code” repositories.
* Emphasize Lean/DevOps concepts: small batches, fast feedback, waste reduction, continuous learning.

## Audience Context

Infrastructure‑as‑Code pipelines can run for ten to thirty minutes before surfacing errors.
This delays learning and creates waste in the form of waiting and rework.  Many attendees manage not only open‑source configurations (Terraform, CloudFormation, Ansible, Kubernetes) but also proprietary YAML definitions for internal platforms.  Pre‑commit provides a framework to enforce both coding standards and enterprise‑specific policies locally, giving engineers rapid feedback before ever pushing code.

## Narrative & “Why”

The talk begins by starting with why: slow feedback loops hinder learning and are a form of waste.  By shifting checks left — running them on your workstation before committing — we can eliminate wait time and rework.  Pre‑commit enables cheap, local tests that align with Lean principles: small batches, rapid feedback, continuous improvement and waste reduction.  This “why” grounds the narrative and connects to Simon Sinek’s approach of beginning with purpose.

## Draft Outline

| #  | Section                                            | Timing (min) |
|----|----------------------------------------------------|--------------|
| 1  | Introduction & Why Shift Left                      | 3            |
|    | **Getting Hands-On with pre-commit**               |              |
| 2  | Getting Started with pre-commit                    | 2            |
| 3  | Essential pre-commit Workflows (Demo)              | 6            |
| 4  | Customizing pre-commit for Your Environment (Demo) | 6            |
| 5  | Building and Sharing Custom Hooks (Demo)           | 6            |
| 6  | Integrating with CI/CD                             | 4            |
| 7  | Advanced Tips                                      | 3            |
| 8  | Adoption Patterns                                  | 3            |
| 9  | Conclusion                                         | 2            |
| 10 | Interactive Q&A                                    | 10           |

## Content & Delivery Notes

* Screencasts – Record polished screencasts for each demo segment.  These clips can be reused for internal enablement and onboarding.
* Lean/DevOps Narrative – Weave Lean principles throughout: emphasize small batches, rapid feedback, and continuous improvement.  Reference “DevOps bibles” and quotes when appropriate.
* Storytelling – Begin with a relatable pain point (long pipeline feedback times) and follow with a solution (pre‑commit) that embodies Lean values.  End with a clear call to action.
