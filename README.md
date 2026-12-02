

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

# Effect of Prompt Clarity on ChatGPT Responses: Engineering Problem Study

## 1. Project Title and Problem Statement

**Project title:** AI-based Crop Disease Detection Using Computer Vision

**Problem statement:** Farmers often identify leaf diseases late, which reduces yield. The aim is to design a computer vision system that detects crop leaf diseases from smartphone images with high accuracy under field conditions.

## 2. Selected Engineering Scenario

| Item | Details |
|---|---|
| Crop | Tomato leaves |
| Input | Smartphone photos taken in the field |
| Classes | Healthy, Early blight, Late blight, Leaf mold |
| Constraints | Low-cost device, variable lighting, limited labelled data |
| Output needed | A deployable method with model, dataset, metrics and steps |

## 3. Base (Naive) Prompt

```text
Suggest a method to detect crop diseases using computer vision.
```

Technique used: none (a simple, unstructured request).

## 4. Improved Prompts (4 Techniques)

### Technique 1: Straightforward (clear and specific)
```text
Suggest a computer vision method to detect early blight, late blight and leaf mold in tomato leaves from smartphone images taken in the field. Include the dataset, preprocessing, model, evaluation metrics and deployment on a low-cost device.
```

### Technique 2: Persona Pattern
```text
Act as a senior computer vision engineer with experience in agricultural AI. Recommend a method to detect early blight, late blight and leaf mold in tomato leaves from field smartphone images. Explain it so a final-year engineering student can implement it.
```

### Technique 3: Tabular Format
```text
Compare 4 computer vision approaches (classical ML with SVM, a custom CNN, transfer learning with MobileNetV2, and YOLO) for tomato leaf disease detection from field smartphone images. Use a table with columns: Approach, Accuracy expected, Data needed, Compute cost, Suitability for a low-cost device. Then recommend one.
```

### Technique 4: Chain of Thought
```text
I need to detect early blight, late blight and leaf mold in tomato leaves from smartphone images in the field, with limited labelled data and a low-cost device. Think step by step: (1) identify the constraints, (2) list candidate methods, (3) eliminate unsuitable ones with reasons, (4) choose the best method, (5) give an implementation plan with metrics.
```

### Optional Technique 5: Preceding Question
```text
First answer: (a) What visual features distinguish these three diseases? (b) What problems does field lighting cause? (c) How can we train with limited data? Then use your answers to propose a complete detection pipeline.
```
## 5. AI-Generated Outputs (condensed, generated by Perplexity)

| Prompt | Response summary |
|---|---|
| Base prompt | Lists general options: capture leaf images, preprocess (resize, noise removal), segment the diseased region, extract colour/texture/shape features, classify with SVM or CNN, and report accuracy. It names no crop, dataset or device and gives no metrics. |
| Technique 1: Straightforward | Proposes a pipeline for tomato leaves. Dataset: PlantVillage plus self-collected field images. Preprocessing: resize to 224x224, normalise, and augment (rotation, flip, brightness). Model: MobileNetV2 with transfer learning. Metrics: accuracy, precision, recall, F1 and a confusion matrix. Deployment: convert to TensorFlow Lite for a smartphone. |
| Technique 2: Persona | Gives the same core pipeline in a mentor's voice. Adds practical advice: collect images in varied lighting, avoid training only on lab-style images, start with a small baseline, and use Grad-CAM to check that the model looks at lesions rather than the background. |
| Technique 3: Tabular | Compares four approaches. SVM with hand-crafted features: low data need and low compute, but weak under field variation. Custom CNN: needs a lot of data. MobileNetV2 transfer learning: good accuracy, small data need, suited to mobile. YOLO: detects multiple lesions, but needs bounding-box labels. Recommends MobileNetV2. |
| Technique 4: Chain of Thought | Lists the constraints (small dataset, field lighting, low-cost device). Eliminates a custom CNN (too much data) and YOLO (costly annotation). Picks MobileNetV2 transfer learning. Plan: freeze the base layers, train the head, fine-tune, use augmentation and class weights, evaluate on a held-out field test set, and quantise for deployment. |

## 6. Comparison and Evaluation Table (my scoring)

| Prompt | Quality | Accuracy | Depth | Total (/15) | Observation |
|---|:---:|:---:|:---:|:---:|---|
| Base (naive) | 3 | 3 | 2 | 8 | Generic and correct, but no crop, dataset, metrics or deployment detail |
| Straightforward | 4 | 4 | 4 | 12 | Complete, specific pipeline |
| Persona | 4 | 4 | 4 | 12 | Practical tips such as Grad-CAM and lighting, same core content |
| Tabular | 5 | 4 | 3 | 12 | Easiest to compare, but each approach is explained briefly |
| Chain of Thought | 4 | 5 | 5 | 14 | Shows why a method was chosen and what was rejected |

Scores are judgments on a 1-5 scale and are subjective. Having a second person score the responses would make them more reliable.

### Naive vs improved prompts across scenarios

| Scenario | Naive score (/15) | Best improved score (/15) | Difference | Did the naive prompt work equally well? |
|---|:---:|:---:|:---:|---|
| Crop disease detection | 8 | 14 (Chain of Thought) | +6 | No. The naive answer was too generic |
| Robot path planning ("Suggest a path planning method for a robot") | 8 | 13 (Tabular comparing A*, Dijkstra, RRT with map size and obstacle type) | +5 | No. Without the map type, the answer lists algorithms without a recommendation |
| Simple fact ("State Ohm's law") | 13 | 13 | 0 | Yes. The question is already specific and short |

## 7. Analysis and Observations

- **Quality:** Prompts that named the crop, input source and output format produced more organised, usable answers. The naive answer was a general overview.
- **Accuracy:** The naive answer was not wrong, but it was not tied to the actual constraints. Adding the constraints (limited data, field lighting, low-cost device) led to a suitable model choice, MobileNetV2.
- **Depth:** Chain of Thought gave the most depth because it forced elimination and justification. Tabular gave breadth at the cost of depth.
- **Consistency:** Improved prompts did better in both of the engineering scenarios. They did not help on the simple factual question.
- **Cost:** Longer prompts and step-by-step reasoning produce longer responses, which take more time to read and use more tokens.

**Insight:** Prompt clarity matters most when the problem has constraints and several valid solutions. It matters little when the question has one standard answer.

## 8. Final Selected Prompting Technique

**Selected technique:** Chain of Thought combined with Persona and a table for the comparison step.

**Reason:** Chain of Thought scored highest (14/15) on accuracy and depth. Persona makes the explanation implementation-focused, and the table makes the options easy to compare.

## 10. Engineering Validation

| Check | Method | Result |
|---|---|---|
| Dataset exists | PlantVillage is a widely used public plant-disease dataset; confirm the version and licence before use | To confirm |
| Method is valid | Transfer learning with MobileNetV2 is a standard approach for small datasets on mobile devices | Plausible, cite a paper in your report |
| Metrics are correct | Accuracy, precision, recall, F1 and a confusion matrix are standard for classification | Appropriate |
| Known limitation | Models trained on lab-style images often perform worse on field images, so a field test set is needed | Noted in the plan |
| Feasibility | Train a small prototype on a subset and test on field photos | Not done. Needs your experiment |
| Hallucination check | No specific paper or accuracy figures were cited, so none need verifying | Passed |
| Final result | Report your measured accuracy vs any accuracy the AI claims | Pending |

## 11. Summary of Findings

- Structure prompts with: **role, problem, constraints, output format, reasoning instruction**.
- Add specific context (crop, device, data limits) to improve accuracy.
- Use a table for comparisons and step-by-step reasoning for decisions.
- Always validate AI output against engineering sources.

## Repository Structure

```text
.
├── README.md
├── prompts/
│   ├── base_prompt.txt
│   └── improved_prompts.md
├── outputs/
│   ├── base_response.md
│   └── technique_responses.md
└── evaluation/
    └── scores.csv
```
# RESULT: The prompt for the above said problem executed successfully
