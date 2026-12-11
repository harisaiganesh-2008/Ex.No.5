# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Date: 11/12/2026

## Register Number: 212225060082

## Aim:

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work.

## AI Tools Required:

- ChatGPT (GPT-6)
- Google Gemini

# EXPERIMENT OVERVIEW

In this experiment, a genuine engineering problem is selected from an ongoing or completed engineering project. The same problem is given to an AI system using different prompting techniques.

The responses are compared based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique affects the quality and depth of the generated engineering solution.

# EXPERIMENT PROCEDURE

## Step 1 – Select the Engineering Problem

### Project Title:
**Smart Automated Plant Irrigation and Soil Monitoring System**

### Problem Statement:

In small-scale indoor and balcony gardening, manual watering often leads to overwatering or underwatering due to fluctuating ambient temperatures and evaporation rates.

Additionally, capacitive soil moisture sensors may produce noisy analog readings and calibration drift over time. These variations can cause false relay triggers and frequent switching of the water pump.

The proposed system uses an ESP32 microcontroller and a capacitive soil moisture sensor to monitor soil conditions and automatically control a water pump.

## Step 2 – Select the Engineering Scenario

**Selected Engineering Scenario:**

Designing a reliable, low-power microcontroller-based automated irrigation controller using an ESP32.

The system should filter noisy sensor data, prevent frequent pump relay switching using hysteresis control, and operate safely using a 5V DC power supply.

### Main Objectives:

1. Monitor soil moisture using a capacitive soil moisture sensor.
2. Filter noisy analog sensor readings.
3. Automatically control a 5V DC water pump.
4. Prevent frequent ON/OFF switching using hysteresis.
5. Protect the ESP32 and pump driver from electrical disturbances.
6. Reduce unnecessary water usage through automatic irrigation.

## Step 3 – Write the Base Prompt

A simple prompt is provided to the AI without any advanced prompting techniques.

### Base Prompt (Naïve Prompt):

"How do I make an automatic plant watering system using ESP32 and a soil moisture sensor without the pump turning on and off too fast?"

### Sample AI-Generated Output:

An automatic plant watering system can be developed using an ESP32, a soil moisture sensor, and a water pump.

1. Connect the soil moisture sensor to an analog input pin of the ESP32.
2. Connect a relay module to a digital output pin.
3. Read the soil moisture value continuously.
4. If the soil becomes dry, turn ON the pump.
5. If the soil becomes wet, turn OFF the pump.
6. Use a delay or threshold to prevent frequent switching.

A simple condition can be used:

```cpp
if (moisture < 40) {
    digitalWrite(RELAY_PIN, LOW);
}
else {
    digitalWrite(RELAY_PIN, HIGH);
}
```

**Observation:**

The base prompt provides a basic working idea. However, it does not explain sensor calibration, ADC noise filtering, electrical protection, or how to properly prevent relay chattering.

---

## Step 4 – Apply Different Prompting Techniques

The same engineering problem is rewritten using four different prompting techniques.

### Technique 1 – Straightforward / Context-Enriched Prompt

**Explanation:**

Straightforward prompting provides clear instructions and additional technical context to obtain a more relevant response.

**Improved Prompt:**

"Suggest an embedded system hardware and software method to build an automated plant watering system using an ESP32, a capacitive soil moisture sensor, and a 5V relay module. Include solutions for filtering noisy analog ADC readings and preventing rapid relay switching. Explain the basic hardware connections and control logic."

**Sample AI-Generated Output:**

The system can be improved using sensor filtering and hysteresis-based pump control.

**1. Sensor Connection:**

- Connect the capacitive soil moisture sensor output to a suitable ESP32 ADC input, such as GPIO 34 on a compatible ESP32 board.
- Ensure that the sensor output voltage does not exceed the ESP32 input voltage limit.
- Supply the sensor according to its operating voltage specifications.

**2. Noise Filtering:**

Use a moving average filter to reduce sudden variations in sensor readings.

For example, take 10 readings and calculate their average.

Average = (Sum of 10 readings) / 10

**3. Hysteresis Control:**

Use two different moisture thresholds:

- If moisture falls below 30%, turn ON the pump.
- If moisture rises above 60%, turn OFF the pump.

This prevents the relay from switching repeatedly around a single threshold.

**4. Pump Control:**

Use a suitable relay driver module to control the 5V pump. The pump should receive power from an appropriate supply instead of directly from the ESP32 GPIO pin.

**Observation:**

The improved prompt produces a more specific response because it clearly mentions the components and the two main engineering problems: sensor noise and frequent relay switching.

---

### Technique 2 – Role-Based Prompting

**Explanation:**

Role-based prompting assigns a specific professional role to the AI. This encourages the AI to provide an answer from the perspective of an expert in the selected engineering field.

**Improved Prompt:**

"Act as a Senior Embedded Systems Engineer. Design a reliable control logic and circuit interface for an ESP32-based automated irrigation system using a capacitive soil moisture sensor and a 5V mini submersible pump. Focus on signal conditioning, flyback protection, relay driver interfacing, and hysteresis thresholds to maximize hardware lifespan. Explain the important design precautions."

**Sample AI-Generated Output:**

As a Senior Embedded Systems Engineer, I recommend the following design for reliable irrigation control.

**1. Sensor Signal Conditioning:**

- Use a capacitive soil moisture sensor.
- Connect its analog output to a suitable ESP32 ADC input.
- Add suitable decoupling near the sensor power connections.
- Take multiple readings to reduce sudden measurement variations.
- Calibrate the sensor using dry and moist soil samples.

**2. Relay Driver Protection:**

- Use a relay module compatible with the ESP32 control signal.
- Do not drive the pump directly from an ESP32 GPIO pin.
- Ensure that the relay contacts are rated for the pump's operating and startup current.
- For a bare relay coil, use a suitable flyback protection diode across the coil.
- For a DC pump motor, use appropriate suppression protection across the motor terminals when suitable for the switching arrangement.

**3. Hysteresis Control:**

Use separate ON and OFF thresholds.

- Turn ON the pump when moisture is below 30%.
- Turn OFF the pump when moisture is above 60%.

The difference between these two thresholds is called the hysteresis band.

**4. Power Supply:**

Use a regulated supply for the ESP32, sensor, and pump. Check the pump's startup current and total power requirement before selecting the adapter.

**Observation:**

The role-based prompt produces a more engineering-focused response. It highlights electrical protection, sensor calibration, relay interfacing, and power supply considerations that are not covered in the base prompt.

---

### Technique 3 – Chain-of-Thought (CoT) Prompting

**Explanation:**

Chain-of-Thought prompting encourages the AI to organize a complex engineering problem into smaller reasoning steps. It helps generate a logical explanation of the problem and its solution.

**Improved Prompt:**

"I am building an ESP32 automatic plant watering system with a capacitive soil moisture sensor and a 5V relay. Explain the engineering solution step by step:

1. Identify the causes of noisy soil moisture readings.
2. Explain how to filter ESP32 ADC readings using a 10-sample moving average.
3. Explain how to calibrate the sensor and select suitable wet/dry hysteresis thresholds.
4. Explain how to prevent frequent relay switching.
5. Describe the relay driver protection circuit.
6. Provide structured pseudocode for the control loop.

Keep the explanation technically accurate and suitable for a student engineering prototype."

**Sample AI-Generated Output:**

**Step 1 – Identify Sensor Noise:**

Capacitive soil moisture sensors may produce changing readings due to electrical noise, unstable supply voltage, and variations in soil conditions.

**Step 2 – Apply Moving Average Filtering:**

Take 10 consecutive ADC readings and calculate their average.

Filtered Reading = (Reading 1 + Reading 2 + ... + Reading 10) / 10

This reduces sudden changes in the measured moisture value.

**Step 3 – Calibrate the Sensor:**

Take readings from dry soil and suitably moist soil.

For example:

- Dry soil reading = 3000 ADC units.
- Moist soil reading = 1500 ADC units.

A simple percentage conversion can be used:

Moisture Percentage = ((Dry Reading - Current Reading) / (Dry Reading - Moist Reading)) × 100

The values are illustrative. Actual calibration values must be measured using the selected sensor and soil.

**Step 4 – Apply Hysteresis:**

Use two different thresholds:

- If moisture is below 30%, turn ON the pump.
- If moisture is above 60%, turn OFF the pump.

This prevents frequent switching when the moisture value fluctuates around a single threshold.

**Step 5 – Add a Soak Period:**

After watering, allow time for water to spread through the soil before making another watering decision. This prevents the controller from reacting immediately to temporary sensor readings.

**Step 6 – Protect the Circuit:**

Use a suitable relay driver, ensure proper power supply ratings, and provide appropriate suppression for inductive components. Keep pump current away from the ESP32 GPIO pins.

**Sample Pseudocode:**

```cpp
Read soil moisture sensor
Take 10 readings
Calculate average reading
Convert average into moisture percentage

If pump is OFF and moisture < 30%:
    Turn pump ON

If pump is ON and moisture > 60%:
    Turn pump OFF

Wait for the next scheduled sensor reading
```

**Observation:**

The prompt produces a structured explanation of the engineering problem. It helps identify the causes of sensor noise, understand calibration, and develop a logical pump control method.

---

### Technique 4 – Constraint-Based / Structured Output Prompting

**Explanation:**

Constraint-based prompting provides specific hardware and software limitations that the AI must follow. Structured output prompting also organizes the answer into predefined sections.

**Improved Prompt:**

"Design an ESP32 automated plant irrigation controller under the following constraints:

- Power Supply: Single 5V 2A DC adapter.
- Sensors: One capacitive soil moisture sensor with 3.3V-compatible output.
- Actuator: 5V DC submersible pump driven through an optocoupler relay module.
- Software constraints: Non-blocking code using millis(), without delay().
- Filtering: Moving average filter using 10 samples.
- Pump Control: Use separate ON and OFF moisture thresholds.
- Timing: Include a minimum 15-minute cooldown timer between watering cycles.
- Safety: Include suitable electrical protection and avoid directly driving the pump from ESP32 GPIO pins.

Format the output into:

1. Wiring and Protection Notes.
2. Filtering and Hysteresis Logic.
3. Arduino C++ Code Snippet.
4. Testing Procedure.

Keep the solution simple and suitable for a student engineering prototype. Mention any limitations of the specified power supply."

**Sample AI-Generated Output:**

#### 1. Wiring and Protection Notes

- Connect the soil moisture sensor output to a suitable ESP32 ADC input.
- Ensure the sensor output voltage is within the ESP32 input limits.
- Connect the relay module input to a suitable ESP32 digital output.
- Connect the pump through the relay contacts.
- Use a regulated 5V supply with sufficient current capacity.
- Check the pump's startup current before using a 5V 2A adapter.
- Use appropriate flyback or suppression protection for inductive components.
- Follow the relay module's grounding and wiring requirements.

#### 2. Filtering and Hysteresis Logic

**Moving Average Filter:**

Use 10 sensor readings to calculate a stable average value.

**Hysteresis Logic:**

- Pump ON when moisture is below 30%.
- Pump OFF when moisture is above 60%.

**Cooldown Timer:**

After one watering cycle, prevent another cycle from starting for at least 15 minutes.

This allows water to spread through the soil and reduces unnecessary pump operation.

#### 3. Arduino C++ Code Snippet

The following is an illustrative starting-point code structure. Sensor calibration, relay polarity, and pump timing must be adjusted according to the actual hardware.

```cpp
#define SOIL_PIN 34
#define RELAY_PIN 26

const int dryValue = 3000;
const int wetValue = 1500;

const int ON_THRESHOLD = 30;
const int OFF_THRESHOLD = 60;

const unsigned long SAMPLE_INTERVAL = 1000;
const unsigned long COOLDOWN =
    15UL * 60UL * 1000UL;
const unsigned long WATERING_TIME = 5000;

int readings[10];
int indexValue = 0;
long total = 0;

bool pumpOn = false;
bool hasWatered = false;

unsigned long lastSample = 0;
unsigned long lastWatering = 0;
unsigned long pumpStart = 0;

void setup() {
  Serial.begin(115200);

  pinMode(RELAY_PIN, OUTPUT);

  // Assumes an active-LOW relay module.
  digitalWrite(RELAY_PIN, HIGH);

  for (int i = 0; i < 10; i++) {
    readings[i] = analogRead(SOIL_PIN);
    total += readings[i];
  }
}

void loop() {
  unsigned long now = millis();

  if (now - lastSample >= SAMPLE_INTERVAL) {
    lastSample = now;

    total -= readings[indexValue];
    readings[indexValue] = analogRead(SOIL_PIN);
    total += readings[indexValue];

    indexValue = (indexValue + 1) % 10;

    int average = total / 10;

    int moisture = map(
      average,
      dryValue,
      wetValue,
      0,
      100
    );

    moisture = constrain(moisture, 0, 100);

    Serial.print("Moisture: ");
    Serial.println(moisture);

    if (!pumpOn && moisture < ON_THRESHOLD) {
      bool cooldownOver =
          !hasWatered ||
          (now - lastWatering >= COOLDOWN);

      if (cooldownOver) {
        pumpOn = true;
        pumpStart = now;
        digitalWrite(RELAY_PIN, LOW);
      }
    }

    if (pumpOn &&
        (moisture > OFF_THRESHOLD ||
         now - pumpStart >= WATERING_TIME)) {

      pumpOn = false;
      hasWatered = true;
      lastWatering = now;

      digitalWrite(RELAY_PIN, HIGH);
    }
  }
}
```

**Important Code Notes:**

- The code assumes an active-LOW relay module. The output levels must be changed if the module uses different logic.
- The 5-second watering duration is an example and must be calibrated for the pump and plant.
- The cooldown timer prevents another watering cycle from starting too soon.
- Sensor calibration values must be measured using the actual sensor and soil.
- Additional fault handling should be added for disconnected sensors and invalid readings.
- The power supply must be checked against the pump's startup current and total load.

#### 4. Testing Procedure

1. Connect the soil moisture sensor and verify its ADC readings.
2. Test the moving average filter with changing sensor values.
3. Simulate dry soil and check whether the pump turns ON.
4. Increase the moisture reading and check whether the pump turns OFF.
5. Verify that the cooldown timer prevents immediate repeated watering.
6. Check whether the ESP32 operates without resetting when the pump is switched.

**Observation:**

The constraint-based prompt produces a well-organized response that follows the given hardware and software requirements. It also provides a code structure and testing procedure instead of only explaining the system concept.

---

## Step 5 – Comparison / Evaluation Table

The base prompt and four improved prompts are compared based on their generated responses.

| Evaluation Criteria | Base Prompt | Technique 1: Straightforward | Technique 2: Role-Based | Technique 3: CoT | Technique 4: Constraint-Based |
|---|---|---|---|---|---|
| Relevance | Moderate (Generic solution) | High (Addresses noise and switching) | Very High (Engineering-focused) | Very High (Explains root causes) | Very High (Follows hardware limits) |
| Accuracy | Low-Moderate (Limited technical details) | High (Introduces filtering and hysteresis) | High (Includes protection considerations) | High (Explains calibration and control) | High (Includes implementation constraints) |
| Completeness | Low (Missing safety and calibration) | Moderate (Covers basic control logic) | High (Covers hardware and control) | High (Covers calibration and logic) | Very High (Includes hardware, logic and code) |
| Clarity | High (Simple but brief) | High (Clear explanation) | High (Technical explanation) | Very High (Step-by-step structure) | Very High (Organized sections) |
| Feasibility | Limited (Insufficient design details) | Moderate (Requires further design checks) | High (Practical design guidance) | High (Useful for debugging and design) | High (Detailed implementation guidance) |
| Usefulness | Basic brainstorming | Good for initial prototyping | Useful for hardware design | Useful for understanding system behaviour | Useful for implementation planning |

*Note: These ratings are qualitative evaluations of the sample outputs and are not actual measured benchmark scores.*

---

## Step 6 – Evaluate Responses

The responses are evaluated based on quality, accuracy, and depth.

| Prompt Type | Quality | Accuracy | Depth |
|---|---|---|---|
| Base Prompt | Basic | Limited technical details | Low |
| Straightforward | Good | Covers filtering and hysteresis | Moderate |
| Role-Based | Very Good | Includes hardware protection considerations | High |
| Chain-of-Thought | Very Good | Explains calibration and control logic | High |
| Constraint-Based | Excellent | Addresses specified requirements with implementation precautions | Very High |

### Analysis of Results

**1. Quality:**

The base prompt generates a simple solution. Improved prompts produce more organized and useful responses by clearly describing the engineering requirements.

**2. Accuracy:**

The improved prompts encourage the AI to consider technical details such as ADC input limits, sensor calibration, relay protection, and power supply requirements.

**3. Depth:**

The base prompt gives only a general explanation. Chain-of-Thought and Constraint-Based prompting provide deeper explanations of the system operation and implementation.

**4. Effect of Prompt Clarity:**

Adding clear requirements helps the AI understand the actual engineering problem. It reduces vague answers and encourages more specific solutions.

**5. Can Naïve Prompts Work Equally Well?**

Yes. Naïve prompts can work well when the task is simple, such as asking for the definition of a soil moisture sensor or the basic working principle of an ESP32. However, complex engineering problems generally require more detailed prompts.

---

## Step 7 – Outputs (Summary of Responses)

- **Base Prompt Output:** Provided a basic overview connecting a soil moisture sensor to an ESP32 analog input and a relay to a digital output. Suggested using a single threshold and a delay in the control loop. It did not sufficiently address ADC noise filtering, calibration, or electrical protection.

- **Technique 1 Output (Straightforward):** Recommended a 10-sample moving average filter for the ESP32 ADC input. Introduced upper and lower moisture thresholds, such as turning the pump ON below 30% and OFF above 60%, to reduce frequent switching. Also mentioned using an appropriate external power supply for the pump.

- **Technique 2 Output (Role-Based):** Highlighted ESP32 ADC configuration, sensor calibration, and decoupling. Recommended a compatible relay driver, suitable flyback protection, and separate hysteresis thresholds to improve hardware reliability.

- **Technique 3 Output (Chain-of-Thought):** Explained the possible causes of relay chattering, including fluctuating readings and delayed water movement through the soil. Described dry and moist soil calibration, moving average filtering, hysteresis, and a soak period after watering. Also provided structured pseudocode for the control loop.

- **Technique 4 Output (Constraint-Based):** Generated an organized solution based on the specified 5V supply, sensor, pump, and software requirements. Used non-blocking millis()-based timing, a 10-sample moving average filter, separate hysteresis thresholds, and a 15-minute cooldown timer. Also provided an Arduino C++ code structure and testing procedure.

---

## Step 8 – Final Selected Prompting Technique

**Selected Technique: Constraint-Based / Structured Output Prompting**

Constraint-Based Prompting is selected because the automated irrigation system has specific hardware and software requirements.

It helps the AI generate a solution that follows the given power supply, sensor, pump, filtering, and timing limitations.

### Refined / Final Prompt

"Act as an experienced Embedded Systems Engineer. Design a reliable ESP32-based automated plant irrigation system using a capacitive soil moisture sensor and a 5V DC water pump.

The system must use a 10-sample moving average filter to reduce sensor noise, separate ON and OFF thresholds to prevent relay chattering, and a minimum 15-minute cooldown between watering cycles.

Use non-blocking millis()-based timing instead of delay(). Explain the sensor calibration method, ADC interfacing, relay driver protection, pump power requirements, and control logic.

Provide the answer under the following headings:

1. Hardware Requirements.
2. Circuit Connections and Electrical Protection.
3. Sensor Calibration and Noise Filtering.
4. Hysteresis-Based Pump Control.
5. Arduino C++ Code.
6. Testing and Validation.

Keep the design suitable for a student engineering prototype. Clearly identify assumptions and explain any limitations in the selected hardware."

---

## Step 9 – Engineering Validation

The AI-generated solution must be checked against actual engineering requirements before implementation.

### Proposed Validation Procedure

1. Connect the capacitive soil moisture sensor to the ESP32 and observe its ADC readings.
2. Record sensor readings in dry and moist soil to determine calibration values.
3. Verify that the moving average filter reduces sudden variations in sensor readings.
4. Check whether the pump turns ON when soil moisture falls below the selected lower threshold.
5. Check whether the pump turns OFF when moisture rises above the upper threshold or the watering duration expires.
6. Verify that the 15-minute cooldown prevents another watering cycle from starting too early.
7. Check the relay operation and confirm that switching the pump does not reset the ESP32.

### Expected Test Results

| Test Condition | Expected System Behaviour |
|---|---|
| Dry soil | Pump turns ON if cooldown permits |
| Moist soil | Pump remains OFF |
| Sensor reading fluctuates | Filter reduces sudden changes |
| Moisture crosses ON threshold | Pump starts |
| Moisture crosses OFF threshold | Pump stops |
| Watering cycle completed | Cooldown begins |
| Cooldown not completed | New watering cycle is prevented |

*Note: These are proposed test cases and expected behaviours, not actual hardware test results.*

### Engineering Precautions

- Ensure that the sensor output voltage is compatible with the ESP32 ADC input.
- Verify the relay module's input voltage and trigger logic.
- Do not connect the pump directly to an ESP32 GPIO pin.
- Check the pump's startup current before selecting the 5V power supply.
- Use suitable protection for the relay coil and pump motor.
- Verify the wiring and code using actual hardware before deployment.

---

## CONCLUSION

In this experiment, four different prompting techniques were applied to the Smart Automated Plant Irrigation and Soil Monitoring System using ESP32. The generated responses were compared with the response obtained from the base prompt.

The experiment demonstrated that improved prompting techniques can increase the relevance, accuracy, completeness, clarity, and depth of AI-generated engineering solutions.

Straightforward prompting provided a more specific solution, Role-Based prompting generated engineering-focused recommendations, and Chain-of-Thought prompting explained the problem in logical steps. Constraint-Based prompting provided the most structured response by considering the hardware and software requirements.

Overall, the experiment showed that selecting a suitable prompting technique can improve the usefulness of AI in engineering problem-solving. However, AI-generated designs and code must always be verified before actual hardware implementation.

# RESULT

The prompts for the above engineering problem were successfully designed and executed using different prompting techniques. The generated responses were compared and evaluated based on quality, accuracy, depth, and feasibility. The most suitable prompting technique was identified, and a refined prompt with an engineering validation procedure was prepared.
