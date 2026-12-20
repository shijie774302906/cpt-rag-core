# Engineering framework and released interfaces

In the engineering framework, the agent retrieves candidate methods in response
to an engineer's request and assesses their applicability using source evidence
and site data. It maps the available measurements to the required inputs and calls
numerical tools for
calibration and fusion. Tool feedback informs method recommendations and further
analysis, and the agent delivers strength estimates with prediction intervals and
supporting evidence. Standards and guidance provide requirements and reference
information where applicable.

The framework can seek additional evidence, ask the engineer about missing site
information, or adjust a calculation configuration in response to tool feedback.
Task paths may vary, but applicable evidence checks must pass before numerical execution.

`cpt_core.interfaces` defines requests, evidence references and retrieval interfaces.
The synthetic example demonstrates the fusion API using synthetic method
predictions. Users can implement the retrieval interfaces and call the
numerical API from their own orchestration code.
The package contains no autonomous planning policy, model prompts, persistent
memory, production service or live retrieval implementation.

Study evaluation examines evidence retrieval coverage, completion of engineering
commissions, and prediction accuracy and uncertainty for clay and sand. Two additional tests illustrate controlled expansion to OCR and shear-wave velocity.
