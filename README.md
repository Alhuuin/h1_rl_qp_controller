<p align="center">
  <a>
    <img src="ext/image/logo.png" alt="logo" width="300">
  </a>
</p>

---

# mc_rtc RL-QP Controller for H1

This repository provides an adaptation of the **mc_rtc RL-QP Controller Template** for the **Unitree H1** humanoid robot.

The goal of this repository is to help users deploy reinforcement learning (RL) policies within a Quadratic Programming (QP) framework augmented with Control Barrier Functions (CBFs). This combination is enforcing physical and safety constraints, including:

* Joint position limits
* Joint velocity limits
* Torque limits
* Self-collision avoidance

Further details are available in:

> *Safe Execution of RL Policies via Acceleration-based CBF-QP Constraint Enforcement for Real-World Robotic Deployments*  
> https://hal.science/hal-05362571

It comes with:
- a CMake project that can build a controller in [mc_rtc], the project can be put within [mc_rtc] source-tree for easier updates
- clang-format files
- automated GitHub Actions builds on three major platforms

Currently only ONNX format policies are supported.

## Documentation

The complete documentation, including the controller architecture, observation system, policy configuration, adaptation guide and API reference, is available at:

**https://alhuuin.github.io/rl-qp-controller.github.io/**

The documentation also includes practical guides for adapting the controller to new robots and examples.

The H1 repository follows the architecture described there and only implements the robot-specific adaptations.

## Repository-specific features

Compared to the generic template, this repository provides:

- Unitree H1 robot integration;
- H1 joint groups and conventions;
- standing and walking example policies;
- H1-specific observation configuration;
- adapted observers
- limit monitoring.

## H1-specific implementation

The H1 controller intentionally keeps a minimal execution flow.

### Single-state architecture

Unlike robots requiring a dedicated startup phase, the H1 implementation starts directly in the RL execution state. No dedicated non-RL initialization state is used.

### Observer pipeline

The H1 implementation extends the template with several robot-specific observers.

In particular, it provides:

- encoder velocity observations;
- floating-base estimation;
- the Tilt observer;
- momentum-based external force estimation.

The Tilt observer requires the controller to register the `anchorFrameFunction` callback in the datastore. This repository provides a complete implementation of that callback.

The external force observer is configured for robots **without dedicated force/torque sensors** using a momentum-based estimator and commanded joint torques.

### Policies

The template example policies have been replaced by H1 policies.

The repository currently provides:

- `standing_h1`
- `walking_h1`
- `walking_better_h1`

The default policy is `standing_h1`.

Policy configuration follows exactly the format described in the documentation.

### Limit monitoring

Joint-limit monitoring is performed from the measured robot state (`realRobot`) rather than the control robot.

## Building

```bash
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build . -j
sudo cmake --install .
```

After installation, enable `H1RLQPController` in **mc_rtc**.

---

[mc_rtc]: https://jrl-umi3218.github.io/mc_rtc/
