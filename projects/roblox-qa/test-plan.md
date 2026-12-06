# Blox Fruits — Game QA Test Plan

## 1. Document Information

| Field            | Details                          |
| ---------------- | -------------------------------- |
| Project          | Blox Fruits Game QA Testing      |
| Document ID      | TP-001                           |
| Document Version | 1.0                              |
| Prepared By      | Wai Phyo Ko                      |
| Date             | 2026-12-06                       |
| Platform         | Roblox — Windows PC              |
| Project Type     | Independent QA Portfolio Project |
| Status           | Planned                          |

## 2. Test Objective

The objective of this project is to evaluate the functionality, usability, stability, and overall gameplay experience of Blox Fruits during early-game progression.

The project aims to demonstrate practical game QA skills, including test planning, test case design, test execution, defect reproduction, bug reporting, evidence collection, and gameplay feedback.

## 3. Test Scope

### 3.1 In Scope

Testing will focus on First Sea early-game features.

| Module                           | Planned Test Cases |
| -------------------------------- | -----------------: |
| Game Launch and Loading          |                  3 |
| Team Selection and Spawn         |                  3 |
| Character Movement and Camera    |                  5 |
| NPC Interaction and Quests       |                  5 |
| Combat System                    |                  5 |
| User Interface and Stats         |                  4 |
| Progression and Data Persistence |                  3 |
| Performance and Stability        |                  2 |
| **Total**                        |             **30** |

### 3.2 Out of Scope

- Second Sea and Third Sea gameplay.
- Advanced combat mechanics and end-game content.
- Robux purchases and real-money transactions.
- Server-side source code testing.
- Security and penetration testing.
- Large-scale multiplayer load testing.
- Mobile and console compatibility testing.
- Automated gameplay testing.

## 4. Test Environment

### 4.1 Hardware and Operating System

| Component              | Specification                  |
| ---------------------- | ------------------------------ |
| Operating System       | Microsoft Windows 11 Pro       |
| OS Version             | 10.0.26200                     |
| OS Build               | 26200                          |
| Processor              | Intel Core i7-6500U @ 2.50 GHz |
| Available Physical RAM | 7.89 GB                        |
| Integrated Graphics    | Intel HD Graphics 520          |
| Dedicated Graphics     | AMD Radeon R5 M335             |
| Display Resolution     | 1366 × 768                     |
| Input Devices          | Keyboard and Mouse             |

### 4.2 Game Environment

| Component               | Details             |
| ----------------------- | ------------------- |
| Game                    | Blox Fruits         |
| Platform                | Roblox PC Client    |
| Game Area               | First Sea           |
| Selected Team           | Pirates             |
| Initial Character Level | 5                   |
| Graphics Mode           | Automatic           |
| Active Rendering GPU    | Not verified        |
| Game Build Version      | Not recorded        |
| Network                 | Internet connection |

## 5. Test Strategy

### 5.1 Functional Testing

Verify that core gameplay features operate as expected, including movement, combat, NPC interaction, quests, menus, and character progression.

### 5.2 Exploratory Testing

Explore gameplay features beyond predefined test cases to identify unexpected behavior and usability concerns.

### 5.3 Usability Testing

Evaluate the accessibility and clarity of menus, controls, player onboarding, and quest navigation from a new player's perspective.

### 5.4 Performance and Stability Testing

Observe gameplay for noticeable stuttering, freezing, crashes, and responsiveness issues.

Investigate the brief stutter previously observed during a character level-up event.

### 5.5 Data Persistence Testing

Verify that relevant character progression and player data remain consistent after leaving and rejoining the game.

### 5.6 Defect Retesting

Repeat relevant test steps to determine whether observed issues are reproducible.

## 6. Test Execution Process

1. Review the test case and its preconditions.
2. Prepare the required game state.
3. Execute the documented test steps.
4. Compare the actual result with the expected result.
5. Record the test result.
6. Capture screenshots or recordings when appropriate.
7. Document reproducible defects.
8. Retest suspected defects where possible.
9. Prepare the final test summary.

## 7. Test Result Classification

| Status         | Definition                                                             |
| -------------- | ---------------------------------------------------------------------- |
| Not Run        | The test case has not been executed.                                   |
| Pass           | The actual result matches the expected result.                         |
| Fail           | The actual result does not match the expected result.                  |
| Blocked        | The test case cannot be executed due to a dependency or limitation.    |
| Not Applicable | The test case does not apply to the current environment or game state. |

## 8. Defect Severity Classification

| Severity | Definition                                                            |
| -------- | --------------------------------------------------------------------- |
| Critical | Prevents gameplay or causes severe data loss.                         |
| High     | A major gameplay feature is unusable without a reasonable workaround. |
| Medium   | A feature behaves incorrectly, but gameplay can continue.             |
| Low      | A minor visual, interface, or functional issue with limited impact.   |

Usability recommendations and feature requests will be documented separately from confirmed defects.

## 9. Entry Criteria

- Roblox is installed and accessible.
- Blox Fruits can be launched successfully.
- The test environment is documented.
- The initial gameplay familiarization session is completed.
- Test cases are prepared before formal execution.
- Evidence collection tools are available.

## 10. Exit Criteria

- All 30 planned test cases have a documented execution status.
- Any unexecuted or blocked cases have documented reasons.
- Identified defects are documented with reproduction steps and available evidence.
- Gameplay feedback is recorded.
- Performance observations and limitations are documented.
- A final test summary report is completed.

Finding defects is not a mandatory condition for completing the project.

## 11. Risks and Limitations

| Risk                            | Impact                                                                              |
| ------------------------------- | ----------------------------------------------------------------------------------- |
| Limited hardware performance    | May influence observed gameplay performance.                                        |
| Network variability             | May affect loading times and responsiveness.                                        |
| Live game updates               | May change behavior during testing.                                                 |
| Public multiplayer environment  | May introduce interference from other players.                                      |
| Limited character progression   | Some features may not be accessible.                                                |
| No internal game specifications | Expected behavior must be based on observable gameplay and available documentation. |

## 12. Test Deliverables

- Game Familiarization Report
- Test Plan
- Test Case Document
- Test Execution Report
- Bug Reports, if applicable
- Screenshots and Screen Recordings
- Gameplay Feedback Report
- Final Test Summary Report

## 13. Testing Ethics and Disclaimer

This project is an independent educational QA portfolio exercise conducted using the publicly available version of Blox Fruits.

The tester is not affiliated with Roblox or the developers of Blox Fruits.

Testing will be limited to normal gameplay and permitted interactions. No unauthorized access, exploit tools, cheating software, or disruptive testing will be performed.

All reported findings will be based on actual observations and documented test results.
