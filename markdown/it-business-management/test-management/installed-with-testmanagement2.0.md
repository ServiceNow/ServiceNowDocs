---
title: Installed with Test Management 2.0
description: Several types of components are installed with activation of the Test Management 2.0 plugin \(com.snc.sdlc.test\_management\), including tables, and user roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/test-management/installed-with-testmanagement2.0.html
release: brazil
product: Test Management
classification: test-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Activate Test Management 2.0, Test Management 2.0, Test Management applications, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Installed with Test Management 2.0

Several types of components are installed with activation of the Test Management 2.0 plugin \(com.snc.sdlc.test\_management\), including tables, and user roles.

## Roles installed

Depending on the installed plugins, the scrum\_user, project\_user, and safe\_scrum\_user roles also include sn\_test\_management.tester.

<table id="table_dqt_pnp_kc0"><thead><tr><th>

Role

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Tester\[sn\_test\_management.tester\]

</td><td>

Can create tests, and group similar tests to a test set.

</td><td>

None

</td></tr><tr><td>

Test Managersn\_test\_management.test\_manager

</td><td>

Can create tests, group similar tests into test sets, manage test plans, and view the run results.

</td><td>

sn\_test\_management.tester

</td></tr></tbody>
</table>## Tables installed

<table id="table_dqt_pnp_kc00"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Task Test\[sn\_test\_management\_m2m\_task\_test\]

</td><td>

Associates tests to multiple scrum tasks.

</td></tr><tr><td>

Test Set Test\[sn\_test\_management\_m2m\_test\_set\_test\]

</td><td>

Associates tests to multiple test sets.

</td></tr><tr><td>

Planned Test Task\[sn\_test\_management\_planned\_task\]

</td><td>

Extends the Planned Task table.

</td></tr><tr><td>

Steps\[sn\_test\_management\_step\]

</td><td>

Stores details of test steps.

</td></tr><tr><td>

Step Result\[sn\_test\_management\_step\_result\]

</td><td>

Stores details of step results.

</td></tr><tr><td>

Test\[sn\_test\_management\_test\]

</td><td>

Stores details of tests.

</td></tr><tr><td>

Test Execution Assignment\[sn\_test\_management\_test\_assignment\]

</td><td>

Stores the linking of tests to testers.

</td></tr><tr><td>

Test Cycle\[sn\_test\_management\_test\_cycle\]

</td><td>

Stores details of test cycles.

</td></tr><tr><td>

Test Environment\[sn\_test\_management\_test\_environment\]

</td><td>

Stores details of test environments.

</td></tr><tr><td>

Test Execution Suite\[sn\_test\_management\_test\_execution\_suite\]

</td><td>

Stores details of test execution suites.

</td></tr><tr><td>

Test Plan\[sn\_test\_management\_test\_plan\]

</td><td>

Stores details of test plans.

</td></tr><tr><td>

Test Result\[sn\_test\_management\_test\_result\]

</td><td>

Stores details of test results.

</td></tr><tr><td>

Test Run\[sn\_test\_management\_test\_run\]

</td><td>

Stores details of test runs.

</td></tr><tr><td>

Test Set\[sn\_test\_management\_test\_set\]

</td><td>

Stores details of test sets.

</td></tr><tr><td>

Test Version\[sn\_test\_management\_test\_version\]

</td><td>

Stores details of test versions.

</td></tr></tbody>
</table>