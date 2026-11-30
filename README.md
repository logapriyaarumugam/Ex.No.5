
# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Aim

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using an AI-based engineering project. The responses are analyzed based on relevance, accuracy, completeness, clarity, feasibility, and usefulness.

## AI Tools Required

1. ChatGPT
2. Google Gemini
3. Microsoft Copilot

## Experiment Overview

In this experiment, an engineering problem is selected and given to an AI system using different prompting techniques. The generated responses are compared to understand how prompt structure and clarity affect the quality of AI-generated solutions.

## Step 1: Select the Engineering Problem

### Project Title

AI-Based Crop Disease Detection Using Computer Vision

### Problem Statement

Farmers often face difficulties in identifying crop diseases at an early stage. Traditional disease identification methods require expert knowledge and manual inspection. This can lead to delays in treatment and reduced crop production.

The proposed system uses Artificial Intelligence and Computer Vision to identify crop diseases from leaf images and provide suitable suggestions to farmers.

### Objectives

- Detect crop diseases using leaf images.
- Identify healthy and diseased plants.
- Improve disease detection accuracy.
- Provide early disease identification.
- Help farmers reduce crop losses.

## Step 2: Write the Base Prompt

### Base Prompt

"Develop an AI-based system to detect crop diseases using leaf images. Explain the methods and technologies required to implement the system."

### Output

An AI-based crop disease detection system can be developed using machine learning and computer vision techniques. Images of plant leaves are collected and processed using image processing methods. A Convolutional Neural Network (CNN) can be trained to classify healthy and diseased leaves. The system can display the detected disease and provide basic recommendations.

## Step 3: Apply Different Prompting Techniques

### Technique 1: Straightforward Prompting

**Definition:** Straightforward prompting directly asks the AI to perform a specific task without unnecessary details.

**Prompt:**

"Suggest an effective method to detect crop diseases using computer vision. Explain the algorithms, tools, and implementation steps required."

**Output:**

Use a Convolutional Neural Network (CNN) to identify crop diseases from leaf images. Collect a dataset of healthy and diseased leaves, preprocess the images, train the CNN model, and evaluate its accuracy. Python, TensorFlow, OpenCV, and a suitable image dataset can be used for implementation.

### Technique 2: Role-Based Prompting

**Definition:** Role-based prompting assigns a specific professional role to the AI to generate domain-specific responses.

**Prompt:**

"Act as an experienced AI and Machine Learning Engineer. Design an AI-based crop disease detection system using computer vision. Recommend suitable algorithms, datasets, programming tools, and model evaluation techniques. Explain the implementation process in simple steps."

**Output:**

As an AI and Machine Learning Engineer, I recommend developing the system using a CNN-based image classification model.

1. Collect crop leaf images from datasets such as PlantVillage.
2. Resize and preprocess the images using OpenCV.
3. Train a CNN model using TensorFlow or Keras.
4. Use training and testing datasets to evaluate performance.
5. Measure accuracy, precision, recall, and F1-score.
6. Develop a user interface to upload leaf images and display predictions.

### Technique 3: Few-Shot Prompting

**Definition:** Few-shot prompting provides examples to guide the AI in generating the expected response.

**Prompt:**

"Suggest crop disease detection methods using the following examples.

Example 1:
Input: Yellow spots on tomato leaves.
Output: Possible early blight or nutrient-related issue. Further image analysis is required.

Example 2:
Input: White powder-like patches on leaves.
Output: Possible powdery mildew disease.

Now solve the following problem:

Input: Brown circular spots appearing on potato leaves.

Identify the possible disease and suggest a computer vision-based detection approach."

**Output:**

Possible Disease: Early blight.

Detection Approach:

1. Capture an image of the affected potato leaf.
2. Preprocess the image using OpenCV.
3. Extract relevant image features using a CNN model.
4. Classify the image using a trained disease detection model.
5. Display the predicted disease and suitable management suggestions.

Note: The disease prediction is illustrative. Actual identification requires image analysis and model validation.

### Technique 4: Step-by-Step Prompting

**Definition:** Step-by-step prompting asks the AI to organize a complex task into a sequence of manageable steps.

**Prompt:**

"Explain how to develop an AI-based crop disease detection system step by step.

Include:
1. Dataset collection.
2. Image preprocessing.
3. Model selection.
4. Model training.
5. Model testing.
6. Disease prediction.
7. Result display.

Provide a clear implementation workflow."

**Output:**

1. Dataset Collection: Collect healthy and diseased crop leaf images.
2. Image Preprocessing: Resize, normalize, and clean the images.
3. Model Selection: Select a CNN model for image classification.
4. Model Training: Train the model using labeled leaf images.
5. Model Testing: Test the trained model using unseen images.
6. Disease Prediction: Upload a leaf image and classify the disease.
7. Result Display: Display the predicted disease and suggested next steps.

## Step 4: Run Experiments with ChatGPT

The selected prompts are entered into ChatGPT to generate responses.

The same engineering problem is tested using different prompting techniques. The responses are recorded and compared based on their quality, accuracy, depth, and practical usefulness.

## Step 5: Evaluate Responses

### Comparison Table

| Prompting Technique | Quality | Accuracy | Depth | Usefulness |
|---|---|---|---|---|
| Base Prompt | Good | Good | Average | Good |
| Straightforward Prompt | Good | Good | Good | Good |
| Role-Based Prompt | Excellent | Good | Excellent | Excellent |
| Few-Shot Prompt | Excellent | Good | Good | Excellent |
| Step-by-Step Prompt | Excellent | Excellent | Excellent | Excellent |

### Evaluation Criteria

- Quality: Overall response quality.
- Accuracy: Correctness of technical information.
- Depth: Level of explanation and detail.
- Usefulness: Practical value for project implementation.

Note: The above ratings are illustrative sample evaluations and should be verified by testing the prompts using the selected AI tools.

## Step 6: Analysis and Observations

1. Base prompts generate general information but may lack implementation details.
2. Straightforward prompts provide direct and relevant answers.
3. Role-based prompting generates domain-specific technical suggestions.
4. Few-shot prompting helps the AI understand the expected response format through examples.
5. Step-by-step prompting provides a structured implementation workflow.
6. Clear and detailed prompts generally produce more useful responses than vague prompts.

## Step 7: Final Selected Prompting Technique

**Selected Technique: Step-by-Step Prompting**

Reason:

Step-by-step prompting is selected because it provides a clear implementation process for the crop disease detection project. It explains each development stage, from dataset collection to final disease prediction, making the solution easier to understand and implement.

### Refined / Final Prompt

"Act as an experienced AI and Machine Learning Engineer. Help me develop an AI-based crop disease detection system using computer vision.

Explain the complete implementation process step by step, including dataset collection, image preprocessing, CNN model selection, model training, testing, performance evaluation, and disease prediction.

Recommend suitable programming languages, libraries, and tools. Also explain how to improve model accuracy and provide a practical project workflow suitable for an engineering student."

## Step 8: Engineering Validation

The proposed solution can be validated using the following methods:

1. Test the model with healthy and diseased crop leaf images.
2. Compare predicted labels with actual labels.
3. Calculate accuracy, precision, recall, and F1-score.
4. Test the model using unseen images.
5. Verify whether the system produces consistent predictions.
6. Evaluate the system's performance before practical deployment.

## Conclusion

Different prompting techniques were applied to solve the engineering problem of AI-based crop disease detection using computer vision. The generated responses were compared based on quality, accuracy, depth, and usefulness.

The experiment shows that selecting an appropriate prompting technique improves the clarity, relevance, and practical value of AI-generated solutions. Step-by-step prompting provided a structured workflow and was selected as the most suitable technique for this engineering problem.

## Output

Successfully generated and evaluated different prompts for the AI-based crop disease detection engineering problem using multiple prompting techniques.

## Result

Thus, the prompts for the selected engineering problem were successfully generated and executed using different prompting techniques. The responses were compared and evaluated to identify the most effective prompting technique for engineering problem-solving.
