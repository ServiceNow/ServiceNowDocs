---
title: Start simulation and run scenario testing
description: Complete the simulation assessment questionnaire to provide the statistical model with the input values required to run the simulation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/complete-sca-scenario-testing.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 5
keywords: [Scenario Analysis, Operational Resilience, scenario testing, simulation assessment, Annual Loss Model, Start Simulation]
breadcrumb: [Building a scenario analysis using simulation, Conducting a scenario analysis, Scenario analysis, Manage, Operational Resilience, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Start simulation and run scenario testing

Complete the simulation assessment questionnaire to provide the statistical model with the input values required to run the simulation.

## Before you begin

Role required: **sn\_oper\_res.admin**, **sn\_oper\_res.manager**

## About this task

A Simulation Assessment record is generated automatically for the selected service. The assessment is owned by the analyst or subject-matter expert assigned to complete it. The assessment opens with the **Scenario Understanding** section, which collects the input values required by the statistical model.

The simulation runs on a Triton inference server. The annual loss model needs a Triton model named annual\_loss. The downtime model needs a Triton model named downtime. If the model isn't available, the simulation fails and the assessment shows the error that Triton returns.

**Note:** This task describes the **Statistical Modelling** method. If the scenario analysis uses the **Manual** method, the **Scenario testing** step presents an SME assessment template instead of a simulation. The playbook omits the **Reference data** and **Results** steps. For more information, see [Scenario analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/scenario-analysis-ov.md).

## Procedure

1.  Navigate to **All** &gt; **Operational Resilience** &gt; **Scenario Analysis** and open the Scenario Analysis record form.

2.  In the Playbook stage panel, select **Scenario testing**.

    The Smart Assessment template card opens up.

3.  Select the **Simulation Assessment** card for the service.

    The **Simulation Assessment** card is shown in the example.

    \[Omitted image "sca-input-assessment-card-progress.png"\] Alt text: Simulation Assessment card.\[Omitted image "sca-scenario-testing-downtime-card.png"\] Alt text: Scenario testing step with the Simulation assessment input for downtime model driven by incidents card in the Completed state.

    The Simulation Assessment opens.

4.  Log in as the assigned owner of the assessment, verify answers for the required questions in the assessment.

    The Input assessment is shown in the example.

    \[Omitted image "sca-input-questionnaire-questions.png"\] Alt text: Simulation assessment input form.

    **Note:** If required questions are unanswered, Submit is blocked and validation highlights the missing answers.

    -   **Q1** — How many simulation runs are required? \(Simulation count input; default 100,000; back-filled by System.\)
    -   **Q2** — How many loss incidents do you expect to occur over the chosen time horizon \(typically one year\)? \(Lambda — frequency input.\)
    -   **Q3** — What is the typical financial loss per incident over the chosen time horizon? \(Severity Mu — mean severity input.\)
    -   **Q4** — What are the variable losses \(sigma\)? \(Severity Sigma — standard deviation of severity.\)
    -   **Q5** — What is the minimum credible financial loss that could result from a single incident? \(Min loss.\)
    -   **Q6** — What is the maximum credible financial loss that could result from a single incident? \(Max loss.\)
    -   **Q7** — What level of financial impact can the service tolerate? \(Loss tolerance. The value comes from the linked service's impact tolerance and may display as 0 until you set the service tolerance.\)
    -   **Q8** — What is the selected percentile for tail risk metrics to be calculated in the output? \(Selected percentile, for example 90% or 99%.\)
    When the profile is **Downtime model driven by incidents**, the input assessment has the following eight questions. The questions ask for downtime in minutes instead of financial loss.

    -   **Q1**: How many simulation runs are required?
    -   **Q2**: How many incidents do you expect to occur over the chosen time horizon \(typically one year\)?
    -   **Q3**: What is the typical downtime per incident over the chosen time horizon?
    -   **Q4**: What is the variable downtime \(σ\) derived from downtime in minutes?
    -   **Q5**: What is the minimum downtime \(in minutes\) that could result from a single incident?
    -   **Q6**: What is the maximum downtime \(in minutes\) that could result from a single incident?
    -   **Q7**: What level of downtime \(in minutes\) can the service tolerate? The value comes from the impact tolerance of the linked service, rounded up to whole minutes. It shows 0 until the tolerance is set.
    -   **Q8**: What is the selected percentile for tail risk metrics to be calculated in the output?
    \[Omitted image "sca-input-questionnaire-downtime.png"\] Alt text: Downtime model input questionnaire, submitted, showing questions 1 to 3 and the Details panel.

5.  To reopen the assessment as the owner and update the answers, select **Reopen assessment** and answer the questions again.

6.  Select **Submit** on the Input questionnaire.

    A confirmation dialog opens.

7.  Select the confirmation check box, then select **Submit** to commit the answers.

    A **Successfully submitted** success dialog confirms that the questionnaire is saved.

    \[Omitted image "sca-input-questionnaire-submit-confirmation.png"\] Alt text: Submit confirmation dialog and Cancel and Submit buttons. \[Omitted image "sca-input-questionnaire-success.png"\] Alt text: Success dialog with a green check mark and the message 'Successfully submitted. The sample has been successfully processed.'

8.  Return to the **Scenario testing** step and select **Start simulation**.

    **Note:** The **Start simulation** button is enabled only when all Simulation Assessment cards on the **Scenario testing** step show Completed status. Before attempting to start the simulation, you must complete and submit the assessment.

    The simulation runs and results are returned before you can proceed. After the simulation run, a success banner **Simulation completed successfully** is displayed. The **Mark as complete** button on the Scenario testing card becomes enabled, and the result values are written to the output assessment shown on the Results step. The **Reopen assessment** button remains visible. You can change input answers and rerun the simulation as many times as needed until you select **Mark as complete** on the **Results** step.

    \[Omitted image "sca-scenario-testing-simulation-completed.png"\] Alt text: Scenario testing step with the Simulation completed successfully banner, the Simulation assessment card, and the Reopen assessment, Start simulation, and Mark as complete buttons.

9.  Select **Mark as complete** to mark the scenario testing step as complete.

    You can still return to this step and change the input answers until you mark the **Results** step as complete.


## Result

The simulation assessment is submitted and the simulation is running. Results are available in the **Results** step when the simulation completes. For information on reviewing results and making a treatment decision, see [Review results and decide the treatment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/review-sca-results-treatment-decision.md).

