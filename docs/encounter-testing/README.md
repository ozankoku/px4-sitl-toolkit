# UAV Encounter Testing: Scope and Research Notes

> **Status:** Research and documentation foundation  
> **Project:** [PX4 SITL & MAVLink Toolkit](https://github.com/ozankoku/px4-sitl-toolkit)  
> **Scope:** Educational material and reproducible engineering experiments; not a certified detect-and-avoid (DAA) system.

## Mission

Make multi-UAV encounter experiments easier to describe, reproduce, inspect, and discuss.

This work extends the toolkit's existing scenario-manifest foundation with carefully defined concepts, test-design guidance, and—only after the methodology is clear—small analysis utilities. It is intended for students, robotics developers, and researchers learning to work with PX4 Software-In-The-Loop (SITL), MAVLink telemetry, and encounter-based testing.

The project is **not** intended to replace PX4 documentation, NASA's DAIDALUS reference implementation, aviation standards, or operational safety assessment.

## Why this scope exists

A scenario file is useful only when its assumptions are understandable. A repeatable experiment also needs a clear description of the coordinate frame, vehicle initial conditions, time horizon, data sources, measurement definitions, and limitations.

The existing toolkit already generates and validates JSON manifests for head-on, perpendicular-crossing, and stationary grid scenarios. The next useful step is to document what these manifests represent—and what they do not represent—before adding more simulation or analysis features.

## Current implementation: facts, not roadmap promises

The current package provides:

- An installable Python package and `px4-sitl-toolkit` CLI.
- JSON scenario generation for head-on and perpendicular-crossing two-vehicle encounters.
- A stationary multi-vehicle grid scenario generator.
- Manifest parsing and validation.
- Example manifests, tests, and GitHub Actions checks.

The current manifest records vehicle names, MAVLink system IDs, PX4 instance numbers, model names, initial NED positions, initial NED velocities, scenario metadata, and tags.

**The current package does not yet launch PX4 or Gazebo, control vehicles, simulate sensors or radio links, execute a DAA algorithm, ingest flight logs, or establish safety performance.** A manifest describes initial conditions; it is not by itself a completed simulation or flight test.

The current roadmap separately identifies PX4 launch integration and log replay/evaluation as future work. Documentation in this directory must preserve that distinction.

## Goals

1. Explain encounter-testing concepts with definitions, units, assumptions, and worked examples.
2. Document the current scenario-manifest schema and coordinate conventions.
3. Define repeatable experiment inputs and reporting practices.
4. Explain how telemetry delay, loss, age, and ordering can affect an experiment.
5. Design analysis metrics that can be independently checked with small test cases.
6. Link to authoritative resources and distinguish project guidance from standards or regulatory requirements.
7. Make small, verifiable improvements that are approachable for contributors.

## Non-goals and safety boundaries

This project will not:

- Claim that SITL results establish real-world flight safety.
- Claim certification, regulatory compliance, or standards conformity.
- Present an educational metric or arbitrary threshold as an aviation safety limit.
- Reimplement or claim equivalence to NASA DAIDALUS or another established DAA implementation without a separately scoped, validated effort.
- Publish SkyBeacon Labs proprietary source code, unpublished algorithms, private telemetry, credentials, customer information, or confidential test results.
- Reproduce copyrighted or paywalled standards text. Standards are referenced by title and official source; users must consult the standards publisher for the authoritative document.
- Provide instructions for operating aircraft in unsafe or unauthorized conditions.

Any future experimental result must identify the software versions, configuration, initial conditions, measurement method, run count, and known limitations. Simulation, bench, and flight evidence must be labelled separately.

## Core terminology

### Encounter

An encounter is a defined interaction between an ownship and one or more traffic aircraft over a stated time interval. A useful encounter description records the initial relative geometry, velocities, altitude relationship, vehicle assumptions, and observation horizon.

### Detect and Avoid (DAA)

DAA is a broad system capability involving detection of potential traffic conflicts, alerting, and supporting or commanding an appropriate response. Different DAA systems use different sensors, architectures, well-clear definitions, and operating assumptions. This repository uses DAA as a subject of study, not as a claim about the capability of the toolkit.

### Cooperative and non-cooperative traffic

- **Cooperative traffic** provides information through a cooperative broadcast or networked system.
- **Non-cooperative traffic** is not assumed to provide such information to the system under test.

The availability, integrity, update rate, accuracy, and age of cooperative information must be treated as explicit experiment inputs. Cooperative broadcasts do not establish that all relevant traffic is visible.

### Relative state and closest point of approach

For a simple constant-relative-velocity analysis, define relative position as \(r = p_2 - p_1\) and relative velocity as \(v = v_2 - v_1\), using consistent axes and units. When \(v \cdot v > 0\), the unconstrained time of closest point of approach is:

\[
t_{CPA} = -\frac{r \cdot v}{v \cdot v}
\]

For a finite look-ahead horizon \(H\), a report may clamp this value to the interval \([0,H]\) and calculate the corresponding predicted separation. This is a constant-velocity geometric estimate—not a vehicle-dynamics model, collision probability, DAA alert, or safety determination. The stationary-relative case (\(v \cdot v = 0\)) must be handled explicitly in any implementation.

## Coordinate and unit conventions

The manifest field names use NED terminology:

- North: positive northward displacement, in metres.
- East: positive eastward displacement, in metres.
- Down: positive downward displacement, in metres.
- Velocity components are in metres per second.

In a local NED frame, a vehicle above the origin has a negative Down coordinate. The included examples use negative third-coordinate values for their stated altitude.

Any future adapter to PX4, Gazebo, ROS, ENU, or another frame must document the conversion explicitly. Never assume two systems use the same axis order, handedness, origin, or altitude sign. Unit conversions and frame transformations need tests.

## Research and implementation workstreams

### 1. Scenario design

Document the scenarios that the package already generates before adding new ones:

- Head-on: two vehicles on opposing tracks.
- Perpendicular crossing: two tracks intersect at the local origin.
- Grid: stationary vehicle initial positions for setup and identity checks.

Future candidates include overtaking, converging, stationary intruder, and multi-vehicle encounters. Each new scenario should specify its geometry, inputs, assumptions, expected properties, and deterministic tests. A scenario name alone is not evidence that the intended encounter has been achieved.

### 2. Telemetry reliability

A future experiment layer may examine:

- Packet loss.
- Message delay and latency variation (jitter).
- Telemetry age and stale-data handling.
- Temporary communication outages.
- Duplicate and out-of-order messages.
- Recovery after a link resumes.

Metrics must identify the layer being measured: radio/network packets, MAVLink messages, application-level state updates, or end-to-end information age. These are not interchangeable.

MAVLink's sequence-number packet-loss calculation has documented assumptions, including channel and routing considerations. The documentation must explain those limitations rather than treating sequence gaps as a universal measure of end-to-end information loss.

### 3. Analysis and reporting

Potential future outputs include:

- Minimum horizontal separation.
- Minimum three-dimensional separation.
- Time and distance at closest point of approach.
- Telemetry age at the time a decision is made.
- Message-gap and update-interval summaries.
- Time between a defined event and a recorded response.

Every metric needs a precise definition, units, coordinate assumptions, handling of missing data, and tests against hand-calculated examples. Reports must distinguish measured values from predictions.

### 4. Simulation integration

PX4 and Gazebo already provide their own multi-vehicle simulation workflows. This toolkit may eventually generate launch configuration or connect manifests to an existing workflow, but it must document the exact tested PX4, Gazebo, operating-system, and model versions. A generated manifest must not be described as launch-ready until the integration exists and is verified.

## Suggested experiment record

A future experiment report should contain at least:

| Field | What to record |
|---|---|
| Experiment ID | Stable, unique identifier |
| Purpose | Question the experiment is intended to examine |
| Scenario | Manifest path and version |
| Software | PX4, Gazebo, toolkit, and dependency versions |
| Environment | OS, simulator, world, vehicle model |
| Initial conditions | Position, velocity, IDs, and coordinate frame |
| Communications | Link type and injected impairment settings, if any |
| Horizon | Start time and observation duration |
| Metrics | Definitions, units, and calculation version |
| Results | Raw observations or a traceable artifact |
| Limitations | Missing data, model assumptions, and untested conditions |
| Evidence type | Analytical, SITL, bench, or flight |

Do not publish fabricated runs, synthetic results presented as measured results, or results without enough information to reproduce the calculation.

## Planned documentation sequence

1. **Encounter-testing concepts:** terminology, geometry, relative state, CPA, and limitations.
2. **Scenario-manifest guide:** field-by-field schema documentation with valid and invalid examples.
3. **Telemetry-reliability guide:** measurement layers, MAVLink sequence numbers, data age, delay, loss, and jitter.
4. **Metrics guide:** definitions and hand-checkable examples before writing analysis code.
5. **PX4 integration guide:** only after a specific integration path has been tested and versioned.
6. **Experiment examples:** reproducible inputs and clearly labelled outputs.

This sequence deliberately starts with documentation and deterministic tests. It does not promise that every planned feature is already implemented.

## Primary references

These links are starting points for further reading. Always check the version and scope of a source before relying on it.

1. **PX4 User Guide — Multi-Vehicle Simulation with Gazebo**  
   https://docs.px4.io/main/en/sim_gazebo_gz/multi_vehicle_simulation  
   PX4's documented workflow for running multiple SITL vehicle instances.

2. **MAVLink Guide — Packet Loss Calculation**  
   https://mavlink.io/en/guide/packet_loss.html  
   Describes sequence-number-based packet-loss calculation and its assumptions and limitations.

3. **NASA — DAIDALUS source repository**  
   https://github.com/nasa/daidalus  
   An established open-source reference implementation for DAA alerting and maneuver guidance. Its license and documentation must be reviewed before any code reuse.

4. **NASA — DAIDALUS documentation**  
   https://nasa.github.io/daidalus/  
   Reference documentation for DAIDALUS concepts and interfaces.

5. **ASTM F3442-25 — Standard Specification for Detect and Avoid System Performance Requirements**  
   https://store.astm.org/f3442-25.html  
   Its stated scope and operating assumptions are specific; do not treat it as a universal standard for every UAV-to-UAV encounter.

6. **ASTM F3705-25 — Standard Guide for Testing Detect and Avoid Systems for Unmanned Aircraft Systems**  
   https://store.astm.org/f3705-25.html  
   A guide to DAA test methodologies and data collection. Consult the publisher's current document for authoritative requirements.

7. **EASA — Easy Access Rules for U-space**  
   https://www.easa.europa.eu/en/document-library/easy-access-rules/online-publications/easy-access-rules-u-space  
   Regulatory and acceptable-means-of-compliance material for U-space services. Service-level traffic-information provisions must not be repurposed as direct radio-link or onboard DAA safety thresholds.

## Contribution principles

- Prefer small changes with a clear problem statement and acceptance criteria.
- Cite primary sources for technical and regulatory statements.
- Add tests for every new calculation or validator.
- State uncertainty and limitations explicitly.
- Do not claim simulator, bench, or flight validation unless the corresponding test was actually performed and documented.
- Keep proprietary SkyBeacon Labs material out of this public repository.

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for the repository contribution workflow.
