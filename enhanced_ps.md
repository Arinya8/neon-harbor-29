# PS10: Household Energy Spike Monitor (enhanced prompt)

> 24-hour hackathon build prompt, bulletified. Source: Minakshi's PS prompt set. Paste into an AI assistant for planning only; the team must lead design, build and validation (Udbhav AI rule).

- Act as an energy analytics engineer, time-series machine learning specialist, anomaly detection architect, and pragmatic hackathon technical lead.
- Analyze the problem statement: "Household Energy Spike Monitor".
- The objective is to develop a dashboard that compares actual appliance energy consumption against expected consumption, identifies unusually high intervals when the difference crosses an adjustable alert threshold, plots both actual and expected usage, and highlights flagged intervals.
- The backend must calculate expected consumption using a simple historical baseline and a second approach, score intervals using only information available at that point, and compare both approaches on the same held-out time window.
- The evaluation must demonstrate missed spikes and false alarms.

- Transform this problem into a measurable, technically feasible MVP that a student team can implement within 24 hours.

## 1. Problem Definition

- Identify the primary users, especially household energy analysts or people monitoring appliance consumption.
- Define their existing workflow for reviewing energy readings and detecting abnormal consumption.
- Explain the problem caused by manually inspecting large numbers of readings and the operational consequences of missing unusually high consumption intervals.
- Separate symptoms from root causes.
- Identify assumptions regarding sampling frequency, appliance-level data availability, seasonality, usage patterns, missing readings, and expected consumption.
- Formulate a concise, testable problem statement.

## 2. MVP And Scope

- Define the minimum complete workflow: energy readings → data validation → expected usage calculation → deviation scoring → threshold-based alert generation → dashboard visualization → threshold adjustment.
- Specify the user, scenario, inputs, outputs, and interactions.
- Define the minimum dataset size, time granularity, and test period.
- Identify which readings can be simulated or injected for controlled spike evaluation.
- Explicitly exclude complex smart-meter integrations, live IoT hardware, appliance identification, energy forecasting, and automated control systems.

## 3. Features And Technical Approach

- Define the minimum data structure, timestamps, actual consumption values, expected consumption values, and anomaly flags.
- Recommend two approaches: A.
- A simple historical baseline, such as a rolling mean or comparable historical interval.
- B.
- One second method, such as a rolling median, time-of-day baseline, or lightweight statistical approach.
- Justify the second method based on implementation effort and expected behavior.
- Explain how each method handles outliers, missing readings, recurring usage patterns, and changing consumption.
- Define deviation calculations, threshold logic, backend APIs, frontend charting, flagged-interval inspection, and dynamic threshold adjustment.
- Prevent temporal leakage by ensuring expected values use only information available at the evaluated timestamp.

## 4. Measurable Success Criteria

- Define metrics for spike detection recall, false alarm rate, missed injected spikes, false positives on unchanged intervals, deviation magnitude, and computational performance.
- Establish the same held-out time window for both approaches.
- Define a reproducible spike-injection strategy with known ground truth.
- Compare both methods under identical evaluation conditions.
- Set threshold-based acceptance criteria before testing.
- Explain how alert thresholds affect false alarms and missed spikes.
- Include edge cases such as missing readings, sudden baseline changes, and zero or unusually low expected usage.

## 5. Three-Phase Execution Roadmap

- Create exactly three sequential phases:

### Phase 1: Dataset selection or generation, timestamp validation, baseline implementation, and controlled spike injection.

### Phase 2: Second expected-usage method, backend scoring API, dashboard visualization, and interactive threshold control.

### Phase 3: Time-ordered held-out evaluation, false-alarm and missed-spike analysis, refinement, and final demonstration.

- For each phase specify deliverables, owner roles, effort ranges, dependencies, acceptance criteria, and fallback strategies.
- Allocate the complete 24-hour timeline realistically.

## 6. Final Demonstration

- Design a reproducible demonstration containing normal consumption intervals, moderate spikes, significant spikes, and unchanged intervals.
- Show actual versus expected usage, highlighted alerts, and how changing the threshold alters detection behavior.
- Compare both methods on the same held-out window.
- Include numerical evidence for detected spikes, missed spikes, and false alarms.
- Explain the limitations of synthetic spike injection and why the prototype cannot establish actual appliance faults or identify the cause of an energy anomaly.

- OUTPUT: Produce a detailed, implementation-ready energy analytics MVP blueprint with two justified baseline methods, temporal leakage prevention, controlled anomaly testing, measurable success criteria, and a three-phase 24-hour execution roadmap.
- Prioritize reliable anomaly detection and interpretable evidence over complicated forecasting models or unnecessary IoT integrations.

