

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: Chat GPT

## 1. Project Aim

To compare different prompting techniques and evaluate their effectiveness in solving an engineering problem by using an AI-based Temperature and Gas Monitoring System using STM32. The experiment focuses on analysing how different prompting techniques influence the quality, accuracy, completeness, clarity and usefulness of AI-generated solutions.

## 2. Project Title

**Temperature and Gas Monitoring System Using STM32**

## 3. Introduction

Prompt engineering is the process of designing effective instructions to obtain accurate and useful responses from Artificial Intelligence (AI) tools.

In this experiment, ChatGPT is used to solve an engineering problem using different prompting techniques. The same project problem is provided through various prompts, and the generated responses are compared.

The selected project uses an STM32 microcontroller, LM35 temperature sensor, MQ-135 gas sensor and 16x2 LCD display to monitor temperature and gas levels.

## 4. Problem Statement

In industries and enclosed environments, monitoring temperature and harmful gases is important for maintaining safety. Manual monitoring may not provide continuous information about environmental conditions.

To address this problem, a Temperature and Gas Monitoring System using STM32 is proposed. The system uses an LM35 sensor to measure temperature and an MQ-135 sensor to detect changes in gas concentration. The measured values are processed by the STM32 microcontroller and displayed on a 16x2 LCD.

The main objective is to develop a simple and cost-effective monitoring system that provides continuous environmental information.

## 5. Selected Engineering Scenario

**Scenario:** Embedded Systems and Environmental Monitoring

### Project Components

| Component | Function |
|---|---|
| STM32 Microcontroller | Processes sensor data |
| LM35 Sensor | Measures temperature |
| MQ-135 Sensor | Detects changes in air quality and gas levels |
| 16x2 LCD | Displays sensor readings |
| Potentiometer | Adjusts LCD contrast |
| Breadboard | Provides circuit connections |
| Jumper Wires | Connect electronic components |

## 6. AI Tool Used

- **AI Tool:** ChatGPT
- **Application:** Engineering Problem Solving
- **Domain:** Electrical and Electronics Engineering
- **Project Type:** Embedded Systems and Sensor Monitoring

## 7. Base Prompt (Naive Prompt)

A naive prompt is a simple instruction that does not contain detailed requirements or specific formatting instructions.

**Prompt:**

```text
Design a temperature and gas monitoring system using STM32.
```

**Sample AI-Generated Output:**

A temperature and gas monitoring system can be developed using an STM32 microcontroller, LM35 temperature sensor and MQ-135 gas sensor. The LM35 measures temperature, while the MQ-135 detects changes in air quality. The STM32 processes the sensor readings and displays the values on a 16x2 LCD.

**Observation:**

The naive prompt provides a basic overview of the project but does not explain the detailed architecture, algorithm, sensor interfacing or testing procedure.

## 8. Improved Prompts Using Different Prompting Techniques

### Technique 1: Straightforward Prompting

**Explanation:**

Straightforward prompting provides a direct and clear instruction to the AI system.

**Prompt:**

```text
Explain how to design a Temperature and Gas Monitoring System
using STM32, LM35 and MQ-135 sensors.

Describe the components required, working principle,
sensor interfacing and LCD display operation.
```

**Sample AI-Generated Output:**

The system consists of an STM32 microcontroller, LM35 temperature sensor, MQ-135 gas sensor and 16x2 LCD.

The LM35 converts temperature into an analog voltage, while the MQ-135 produces an output related to the surrounding air quality. The STM32 reads the sensor outputs using its ADC, processes the readings and displays the information on the LCD.

**Observation:**

The straightforward prompt provides a clearer explanation than the naive prompt and identifies the major components and their functions.

### Technique 2: Role-Based Prompting

**Explanation:**

Role-based prompting assigns a specific professional role to the AI system to obtain domain-oriented responses.

**Prompt:**

```text
Act as an experienced Embedded Systems Engineer.

Design a Temperature and Gas Monitoring System using STM32,
LM35 and MQ-135 sensors.

Explain the hardware components, interfacing methods,
working principle and expected output.

Provide the explanation in simple engineering language.
```

**Sample AI-Generated Output:**

As an embedded systems engineer, I recommend using the STM32 microcontroller as the main processing unit.

The LM35 sensor is connected to an analog input pin of STM32 to measure temperature. The MQ-135 sensor is interfaced to another analog input to monitor changes in air quality. The microcontroller processes the sensor signals and displays the readings on a 16x2 LCD.

The system can be programmed to continuously update the sensor readings.

**Observation:**

The role-based prompt produces an engineering-oriented explanation and organizes the response around practical system implementation.

### Technique 3: Context-Based Prompting

**Explanation:**

Context-based prompting provides background information about the project so that the AI system can generate a solution according to the actual requirements.

**Prompt:**

```text
I am an Electrical and Electronics Engineering student.

I am developing a Temperature and Gas Monitoring System
using an STM32 microcontroller.

The project includes:
- STM32 microcontroller
- LM35 temperature sensor
- MQ-135 gas sensor
- 16x2 LCD display

The objective is to continuously monitor temperature
and gas-related sensor readings.

Suggest a suitable system design and explain its
working principle, interfacing and applications.
```

**Sample AI-Generated Output:**

The proposed system uses STM32 as the central controller.

The LM35 measures the surrounding temperature and provides an analog output. The MQ-135 provides an output based on the surrounding air quality. These signals are processed by the STM32 ADC.

The processed readings are displayed on the 16x2 LCD. This system can be used for basic environmental monitoring in laboratories, industries and enclosed spaces.

**Observation:**

The context-based prompt generates a response that is more closely related to the selected project and its actual components.

### Technique 4: Constraint-Based Prompting

**Explanation:**

Constraint-based prompting provides specific conditions and limitations that the AI system must follow while generating a solution.

**Prompt:**

```text
Design a Temperature and Gas Monitoring System using STM32.

Follow these constraints:

1. Use STM32 as the main controller.
2. Use LM35 for temperature measurement.
3. Use MQ-135 for gas and air-quality sensing.
4. Use a 16x2 LCD for displaying readings.
5. Keep the design simple and low-cost.
6. Explain sensor interfacing and working principles.
7. Avoid unnecessary components.
8. Provide a simple algorithm for the system.

Present the solution in an easy-to-understand format.
```

**Sample AI-Generated Output:**

The system can be developed using the specified components without requiring unnecessary additional controllers.

The STM32 reads the analog outputs from the LM35 and MQ-135 sensors. It processes the values and displays the readings on the LCD.

The system follows these basic operations:

1. Initialize the STM32 and LCD.
2. Read temperature sensor data.
3. Read gas sensor data.
4. Process the sensor values.
5. Display the readings on the LCD.
6. Repeat the monitoring process continuously.

**Observation:**

The constraint-based prompt helps the AI follow the specified hardware requirements and avoids suggesting unnecessary components.

### Technique 5: Output Format Prompting

**Explanation:**

Output format prompting instructs the AI system to generate information in a specific structure such as headings, tables, lists or numbered steps.

**Prompt:**

```text
Design a Temperature and Gas Monitoring System using STM32,
LM35 and MQ-135 sensors.

Present the solution using the following structure:

1. Project Overview
2. Required Components
3. System Architecture
4. Working Principle
5. Algorithm
6. Applications
7. Advantages
8. Expected Output

Use simple language and clear headings.
```

**Sample AI-Generated Output:**

#### 1. Project Overview

An embedded system for monitoring temperature and air quality.

#### 2. Required Components

STM32, LM35, MQ-135, 16x2 LCD, potentiometer and connecting wires.

#### 3. System Architecture

The sensors provide signals to the STM32 microcontroller. The STM32 processes the readings and sends the information to the LCD.

#### 4. Working Principle

The sensors measure environmental conditions, and the STM32 processes their outputs to display the readings.

#### 5. Algorithm

Initialize the system, read sensor values, process the data, display the results and repeat.

#### 6. Applications

Environmental monitoring, laboratories and industrial monitoring.

#### 7. Advantages

- Continuous monitoring
- Simple design
- Low-cost implementation
- Easy-to-understand output

#### 8. Expected Output

The LCD displays temperature and gas-related sensor readings.

**Observation:**

The output format prompt generates an organized response that is easy to understand, document and present.

## 9. Comparison of Prompting Techniques

The following table compares the sample outputs based on their usefulness for the selected engineering problem.

| Prompting Technique | Quality | Accuracy | Depth | Clarity |
|---|---|---|---|---|
| Naive Prompt | Medium | Medium | Low | Medium |
| Straightforward Prompt | Good | Good | Medium | Good |
| Role-Based Prompt | Good | Good | High | Good |
| Context-Based Prompt | Very Good | Good | High | Very Good |
| Constraint-Based Prompt | Very Good | Good | High | Very Good |
| Output Format Prompt | Good | Good | High | Very Good |

**Note:** These are preliminary qualitative ratings based on the example responses. Actual ratings should be finalized after evaluating the responses generated during the experiment.

## 10. Analysis and Observations

After comparing the different prompting techniques, the following observations were identified:

1. The naive prompt generated a general overview with limited technical details.
2. The straightforward prompt provided a more direct and understandable explanation.
3. The role-based prompt generated an engineering-oriented response.
4. The context-based prompt produced information related to the actual project requirements.
5. The constraint-based prompt helped the AI follow the selected hardware requirements.
6. The output format prompt generated a structured and organized response.

### Overall Analysis

The comparison indicates that providing clear instructions, relevant project context and specific constraints improves the usefulness of AI-generated engineering solutions.

The naive prompt is useful for obtaining a quick overview, whereas improved prompts are more useful for detailed engineering problem-solving.

## 11. Final Selected Prompting Technique

**Selected Technique: Context-Based + Constraint-Based Prompting**

These techniques were selected because they provide project-specific information and clearly define the system requirements.

### Refined / Final Prompt

```text
Act as an experienced Embedded Systems Engineer.

I am an Electrical and Electronics Engineering student
developing a Temperature and Gas Monitoring System using STM32.

The system includes:
- STM32 microcontroller
- LM35 temperature sensor
- MQ-135 gas sensor
- 16x2 LCD display

The main objective is to continuously monitor temperature
and gas-related sensor readings.

Design the system by following these requirements:

1. Explain the project overview.
2. Describe the system architecture.
3. Explain the sensor interfacing.
4. Describe the working principle.
5. Develop a step-by-step algorithm.
6. Provide a flowchart.
7. Generate suitable STM32 C code.
8. Explain the testing procedure.
9. List the expected results and applications.

Keep the design simple, cost-effective and technically accurate.
Use easy engineering language and organize the response
using clear headings and numbered steps.
```

## 12. Prompt Chaining for Engineering Problem Solving

Prompt chaining is a technique in which a complex engineering problem is divided into smaller tasks. The output of one prompt is used as input or context for the next prompt.

For this project, the following prompt chain can be used:

### Stage 1: Problem Identification

```text
Identify the problem addressed by a Temperature and Gas
Monitoring System using STM32.
```

### Stage 2: Requirement Analysis

```text
Based on the identified problem, list the hardware,
software and functional requirements of the system.
```

### Stage 3: System Architecture

```text
Develop a system architecture showing how STM32,
LM35, MQ-135 and 16x2 LCD are connected.
```

### Stage 4: Algorithm Development

```text
Develop a step-by-step algorithm for reading sensor
values and displaying the results using STM32.
```

### Stage 5: Flowchart Development

```text
Create a flowchart representing the complete operation
of the Temperature and Gas Monitoring System.
```

### Stage 6: Code Generation

```text
Generate STM32 C code for reading analog sensor values
from LM35 and MQ-135 and displaying the readings
on a 16x2 LCD.

Mention the assumptions about the STM32 board,
ADC configuration and LCD interface.
```

### Stage 7: Testing and Validation

```text
Suggest a testing procedure to verify the LM35,
MQ-135 and LCD operation.

Explain how to check the sensor readings and identify
possible hardware or software errors.
```

### Stage 8: Documentation

```text
Prepare a mini-project report containing the aim,
problem statement, components, architecture, working
principle, algorithm, implementation, testing,
results and conclusion.
```

### Prompt Chaining Flow

```text
Problem Identification
        |
        v
Requirement Analysis
        |
        v
System Architecture
        |
        v
Algorithm Development
        |
        v
Flowchart
        |
        v
Code Generation
        |
        v
Testing and Validation
        |
        v
Documentation
```

## 13. Engineering Validation

The AI-generated responses must be checked against actual engineering principles and component specifications.

The following validation points are considered:

| S.No | Validation Parameter | Expected Verification |
|---|---|---|
| 1 | LM35 Sensor | Verify temperature measurement and analog output |
| 2 | MQ-135 Sensor | Verify gas-sensing response and calibration requirements |
| 3 | STM32 ADC | Check analog input compatibility and ADC configuration |
| 4 | LCD Display | Verify correct display of sensor readings |
| 5 | Hardware Connections | Check supply voltage, grounding and pin connections |
| 6 | Software | Verify the sensor-reading and display program |
| 7 | System Operation | Check continuous monitoring and stable readings |

### Validation Considerations

- Verify all connections using the STM32 board documentation and sensor datasheets.
- Ensure that analog input voltages remain within the STM32 ADC limits.
- Consider MQ-135 warm-up and calibration requirements.
- Compare temperature readings with a suitable reference thermometer.
- Do not treat raw MQ-135 readings as calibrated gas concentration values without proper calibration.
- Check whether the LCD displays the readings correctly.
- Verify the generated code through compilation and practical testing.

## 14. Results and Discussion

Different prompting techniques were applied to the same engineering problem using ChatGPT.

The responses were compared based on quality, accuracy, depth and clarity.

The naive prompt provided a basic project explanation, while the improved prompts generated more detailed and organized information.

Context-based and constraint-based prompting were particularly useful for obtaining responses that followed the selected project's requirements.

Prompt chaining further demonstrated how a complex engineering problem could be divided into smaller tasks and solved systematically using AI.

## 15. Conclusion

The experiment successfully demonstrated the application of different prompting techniques in solving an engineering problem using ChatGPT.

A Temperature and Gas Monitoring System using STM32 was selected as the engineering scenario. Different prompts were designed and evaluated based on the quality, accuracy, depth and clarity of their generated responses.

The experiment showed that providing proper context, assigning roles, defining constraints and specifying output formats can improve the usefulness of AI-generated solutions.

Furthermore, prompt chaining demonstrated how a complex engineering project can be divided into smaller stages, including problem identification, requirement analysis, architecture design, algorithm development, code generation, testing and documentation.

Thus, this experiment helped understand the importance of prompt engineering in AI-assisted engineering problem-solving.

## 16. Learning Outcomes

After completing this experiment, we are able to:

- Understand different AI prompting techniques.
- Design effective prompts for engineering problems.
- Compare AI-generated responses.
- Evaluate the quality and accuracy of AI outputs.
- Apply prompt chaining to engineering projects.
- Understand the importance of engineering validation.
- Use AI tools effectively for engineering problem-solving.

---

# RESULT: The prompt for the above said problem executed successfully
