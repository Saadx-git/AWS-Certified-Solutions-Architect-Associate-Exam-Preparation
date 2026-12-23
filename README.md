# AWS Certified Solutions Architect – Associate (SAA-C03) Exam Preparation

[![Practice online](https://img.shields.io/badge/Practice_online-174C3C?style=for-the-badge&logo=githubpages&logoColor=white)](https://saadx-git.github.io/AWS-Certified-Solutions-Architect-Associate-Exam-Preparation/) [![Buy me a coffee](https://img.shields.io/badge/Buy_me_a_coffee-FFDC77?style=for-the-badge&logo=buymeacoffee&logoColor=171717)](https://whop.com/checkout/plan_7cu4DekkgxJLN)

Practice with **942 AWS Solutions Architect Associate questions** across all four exam domains. Get immediate feedback during a study session or take a **65-question, 130-minute mock exam** and review your answers at the end.

**[Download the offline practice app](https://github.com/Saadx-git/AWS-Certified-Solutions-Architect-Associate-Exam-Preparation/raw/refs/heads/main/AWS-Practice.html)** · [Download the full question bank and app](https://github.com/Saadx-git/AWS-Certified-Solutions-Architect-Associate-Exam-Preparation/archive/refs/heads/main.zip) · [Official AWS exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html)

## Start practicing

[Start practicing in your browser](https://saadx-git.github.io/AWS-Certified-Solutions-Architect-Associate-Exam-Preparation/) or follow these steps to study offline.

1. Save `AWS-Practice.html` to your computer. If you downloaded the ZIP, extract it first.
2. Open the HTML file in your browser. All 942 questions are built in, so you can practice offline without an account, server, or installation.
3. In **Domain practice**, choose your difficulty, domain, and question count. For a timed test, select **Full mock exam**.

![SAA-C03 practice app showing the four AWS exam domains and three difficulty levels](practice.png)

## Choose a study mode

| Feature | Domain practice | Full mock exam |
| --- | --- | --- |
| Questions | Choose a level, domain and session length | 65 Exam realistic questions across all four domains |
| Timer | Tracks elapsed time | Counts down from 130 minutes and submits automatically |
| Feedback | Correct answers turn green and incorrect selections turn red | Answers stay hidden until submission |
| Review | Read any available explanation after answering | Flag questions, revisit answers, and review your results |

**Pause** hides the questions and freezes the timer until you select **Resume**. **Back** asks before discarding your session. Use **Prev** to revisit the previous question.

The app draws unseen questions first, then brings back the ones you saw longest ago. It tracks each practice level and mock exams separately in your browser. Clearing browser storage resets that history.

## Difficulty levels

- **Fundamentals** covers service recognition, core features and short questions.
- **Intermediate** asks you to apply AWS concepts to a workload or configuration.
- **Exam realistic** is the default. Compare longer solutions that combine AWS services and make trade-offs under specific constraints.

The labels are automatic estimates. For Exam realistic, the app looks for a prompt of at least 50 words, at least three options of 12 or more words, and at least two options that each mention two or more distinct AWS service terms. This rule can miss difficult short questions or include easier long ones. AWS has not rated these questions.

## SAA-C03 question bank by domain

| Domain | Fundamentals | Intermediate | Exam realistic | Total |
| --- | ---: | ---: | ---: | ---: |
| [Secure Architectures](domain1.json) | 82 | 140 | 71 | 293 |
| [Resilient Architectures](domain2.json) | 45 | 66 | 68 | 179 |
| [High-Performing Architectures](domain3.json) | 85 | 132 | 69 | 286 |
| [Cost-Optimized Architectures](domain4.json) | 39 | 103 | 42 | 184 |
| **Total** | **251** | **441** | **250** | **942** |

## Full mock exam

All 65 questions come from the **250 Exam realistic questions**, including the 15 unscored items. The app mixes them together and reveals feedback only after submission or when the 130-minute timer expires.

| Domain | Scored weight | Scored | Unscored | Total |
| --- | ---: | ---: | ---: | ---: |
| Secure | 30% | 15 | 5 | 20 |
| Resilient | 26% | 13 | 4 | 17 |
| High-Performing | 24% | 12 | 3 | 15 |
| Cost-Optimized | 20% | 10 | 3 | 13 |
| **Total** | **100%** | **50** | **15** | **65** |

The score is the percentage correct out of 50. AWS uses scaled scoring, so this percentage cannot predict an official score. If a custom bank lacks enough Exam realistic questions in any domain, the app shows the shortfall and disables the mock until the bank meets the counts above.

## Update the GitHub Pages question bank

Edit `domain1.json` through `domain4.json` as needed and push the changed files to `main`. Once Pages deploys, the site checks the four files on page load, when the tab regains focus, and before starting a session. No HTML edit is needed. Active exams keep their original questions.

The app applies an update only when all four files load and validate. If a file is unavailable or invalid, a message appears and the app keeps the last loaded bank or uses its built-in snapshot.

The standalone HTML download and the counts in this README reflect a snapshot. Use the online version for the latest published questions. No folder access or manual import is needed.

## Add your own practice questions

Download the ZIP and edit the relevant `domain1.json` through `domain4.json` file. Follow the existing format, give each question a unique ID, and use a single letter for one correct answer or an array of letters for multiple correct answers.

To override automatic classification, add a `difficulty` field with the value `"fundamentals"`, `"intermediate"`, or `"exam-realistic"`. Leave the field out for automatic classification.

## Support the project

If this app helped you study, you can [buy me a coffee on Whop](https://whop.com/checkout/plan_7cu4DekkgxJLN). Your support is optional. All practice modes are free.

## Report an error or contribute

[Open an issue](https://github.com/Saadx-git/AWS-Certified-Solutions-Architect-Associate-Exam-Preparation/issues/new) with the domain, question ID, proposed correction, and a link to the relevant AWS documentation. For new questions, please submit original scenarios with clear explanations and avoid sharing confidential exam material.

## Sources and study guidance

The 942 questions come from three sources.

- **20 questions** from the project's initial practice bank.
- **294 questions** adapted from [ChathurangaVKD’s SAA-C03 study guide](https://github.com/ChathurangaVKD/AWS-Certified-Solutions-Architect-Associate-SAA-C03). The [source notice and MIT license](SOURCE-LICENSE.txt) apply to these entries, identified by the `cvkd-` prefix.
- **628 questions** from [Iamrushabhshahh’s AWS SAA-C03 practice questions](https://github.com/Iamrushabhshahh/aws-saa-c03-practice-questions). We matched the [solution notes](https://github.com/Iamrushabhshahh/aws-saa-c03-practice-questions/blob/main/AWS%20SAA-03%20Solution.txt) with the [companion PDF](https://github.com/Iamrushabhshahh/aws-saa-c03-practice-questions/blob/main/AWS%20Certified%20Solutions%20Architect%20Associate%20SAA-C03.pdf). The number after `rush-` identifies the source question. The upstream repository lists no license. The MIT license above does not cover these entries.

Domain assignments are local classifications. Some items include an answer key without a detailed explanation. The answer keys have not been independently verified against AWS documentation.

This independent community project is unaffiliated with AWS. Service features change and answer keys can contain errors. Check unfamiliar answers against the [AWS documentation](https://docs.aws.amazon.com/) and use hands-on practice alongside the [official certification resources](https://aws.amazon.com/certification/certified-solutions-architect-associate/).
