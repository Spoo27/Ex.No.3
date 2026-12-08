## Ex.No.3-Scenario-Based Report Development Utilizing Diverse Prompting Techniques for the the following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.

### DATE:  08.12.2026                                                                          
### REGISTER NUMBER : 212224230271
### Aim: To write the prompts for these following prompt types and evaluate that using any one method 1. Straightforward Prompts, 2. Tabular Format Prompting 3.Preceding Question Prompting and 4. Missing Word Prompting

### Explanation

Prompt engineering is the practice of designing inputs to a generative AI/LLM system so that it produces the most accurate, relevant, and useful output. Different prompting styles suit different goals — a direct instruction works well for simple factual recall, a tabular prompt is ideal when structured comparison is needed, a preceding-question prompt frames context before asking for an explanation, and a missing-word (cloze-style) prompt tests or elicits precise, targeted recall. This report takes one use case — explaining core science and technology concepts to a learner — and demonstrates it across all four prompt types, evaluating the output quality of each.


## **Algorithm / Procedure**

**Step 1: Straightforward Prompting**

Provide a simple instruction to the AI model to obtain a direct answer. Observe whether the response is relevant, accurate, and easy to understand.

**Step 2: Tabular Format Prompting**

Prepare a prompt that requests information in a table containing specific headings. Check whether the generated table presents information clearly and supports easy comparison.

**Step 3: Preceding Question Prompting**

Begin with a related question to establish the topic and then request a detailed explanation. Analyze the relevance and completeness of the generated response.

**Step 4: Missing Word Prompting**

Create incomplete statements containing blank spaces and ask the AI model to fill in the correct technical terms. Verify the correctness of the completed statements.

**Step 5: Evaluation**

Examine all generated responses based on clarity, structure, accuracy, and usefulness. Compare the performance of the four prompting techniques and identify their advantages and limitations.

## **1. Straightforward Prompts**

**Prompt A:**

```
What is cloud computing? Explain it in two sentences.
```

**Generated Output:**

Cloud computing is a technology that provides computing resources such as storage, servers, and software through the internet. It allows users to access services whenever required without maintaining their own physical infrastructure.

**Prompt B:**

```
Mention three important applications of artificial intelligence.
```

**Generated Output:**

1. Healthcare – AI helps doctors analyze medical images and support disease diagnosis.
2. Education – AI provides personalized learning and intelligent tutoring systems.
3. Transportation – AI supports self-driving vehicles and traffic management.

**Evaluation:**

Straightforward prompting generates immediate and relevant responses with minimal instructions. It is useful for definitions, basic explanations, and listing important points. However, it may not provide detailed information or a well-organized comparison when the task becomes complex.

## **2. Tabular Format Prompting**

**Prompt A:**

```
Differentiate between RAM and ROM using a table.
Include their full forms, data storage, volatility,
speed, and common applications.
```

**Generated Output:**

| Feature      | RAM                  | ROM                 |
| ------------ | -------------------- | ------------------- |
| Full Form    | Random Access Memory | Read Only Memory    |
| Data Storage | Temporary            | Generally permanent |
| Volatility   | Volatile             | Non-volatile        |
| Speed        | Faster               | Generally slower    |
| Application  | Running programs     | Storing firmware    |

**Prompt B:**

```
Prepare a table comparing Artificial Intelligence,
Machine Learning, and Deep Learning based on their
meaning, working approach, and one real-world application.
```

**Generated Output:**

| Feature          | Artificial Intelligence               | Machine Learning             | Deep Learning                              |
| ---------------- | ------------------------------------- | ---------------------------- | ------------------------------------------ |
| Meaning          | Machines performing intelligent tasks | Systems learning from data   | Learning using multi-layer neural networks |
| Working Approach | Rules, logic, and learning methods    | Algorithms identify patterns | Neural networks learn complex patterns     |
| Application      | Virtual assistants                    | Email spam detection         | Image recognition                          |
| Main Purpose     | Simulating intelligent behavior       | Improving predictions        | Learning complex representations           |

**Evaluation:**

Tabular format prompting organizes multiple pieces of information into a structured presentation. It makes technical differences easier to understand and improves readability. It is especially useful for academic comparisons, although it may be less effective for topics requiring lengthy explanations.

## **3. Preceding Question Prompting**

**Prompt A:**

```
Why do computers require an operating system?
Explain how an operating system manages hardware,
software, memory, and running applications.
```

**Generated Output:**

Computers require an operating system because it acts as an interface between users, applications, and hardware components. It manages the processor, allocates memory, controls input and output devices, and organizes files. It also supports multitasking by allowing multiple applications to execute efficiently. Examples of operating systems include Windows, Linux, macOS, and Android. Without an operating system, users would need to interact directly with hardware, making computer usage more complicated.

**Prompt B:**

```
Why is cybersecurity important in today's digital world?
Explain how encryption and authentication help protect
information from unauthorized access.
```

**Generated Output:**

Cybersecurity is important because individuals and organizations depend on digital systems to store personal information, financial records, and business data. Cyberattacks can result in information theft, financial damage, and service interruptions. Encryption protects information by converting readable data into an encoded format that requires a valid key for decoding. Authentication verifies the identity of users through passwords, biometrics, or multi-factor verification. Together, these methods help prevent unauthorized access and improve the security of digital platforms.

**Evaluation:**

Preceding question prompting provides a clear direction before generating an explanation. It encourages the AI model to connect the importance of a concept with its working mechanism. This technique is suitable for educational explanations and conceptual learning, but responses can become longer than expected.

## **4. Missing Word Prompting**

**Prompt A:**

```
In a computer network, the device that forwards
data packets between different networks is called a ______.
```

**Generated Output:**

In a computer network, the device that forwards data packets between different networks is called a **Router**.

**Prompt B:**

```
The process of converting readable information into
an unreadable format to protect data is known as ______.
```

**Generated Output:**

The process of converting readable information into an unreadable format to protect data is known as **Encryption**.

**Prompt C:**

```
In a database, a field that uniquely identifies
each record in a table is called a ______ key.
```

**Generated Output:**

In a database, a field that uniquely identifies each record in a table is called a **Primary Key**.

**Evaluation:**

Missing word prompting helps identify specific technical terms through incomplete statements. It produces short and focused answers, making it useful for technical quizzes, classroom assessments, and revision activities. However, it does not provide sufficient explanation of complex concepts.

## **Comparative Summary**

| Prompt Type                  | Best Application                  | Output Characteristics   | Limitation                            |
| ---------------------------- | --------------------------------- | ------------------------ | ------------------------------------- |
| Straightforward Prompts      | Definitions and basic facts       | Direct and concise       | Limited explanation                   |
| Tabular Format Prompting     | Technical comparisons             | Organized and structured | Not suitable for lengthy descriptions |
| Preceding Question Prompting | Conceptual understanding          | Detailed and contextual  | May generate lengthy responses        |
| Missing Word Prompting       | Technical terminology and quizzes | Short and precise        | Limited conceptual understanding      |

## **Evaluation Results**

| Prompt Type        | Clarity   | Structure | Accuracy  | Usefulness |
| ------------------ | --------- | --------- | --------- | ---------- |
| Straightforward    | Excellent | Good      | Excellent | Very Good  |
| Tabular Format     | Excellent | Excellent | Excellent | Excellent  |
| Preceding Question | Excellent | Very Good | Excellent | Excellent  |
| Missing Word       | Very Good | Good      | Excellent | Very Good  |


### Result

 The various types of Prompts are executed successfully with generated the report.


