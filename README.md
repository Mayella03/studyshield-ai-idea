# StudyShield

Building AI course project

## Summary

StudyShield is an AI-supported student wellbeing tool that helps detect early signs of academic burnout. It combines simple self-check-ins, study workload signals, and schedule patterns to give students practical, private suggestions before stress becomes a serious problem.

## Background

Many students struggle with overload, stress, poor sleep, and loss of motivation, but the warning signs are often noticed too late.

This project tries to help with problems such as:
* rising study stress that goes unnoticed
* burnout risk during exam periods
* difficulty balancing deadlines, sleep, and recovery
* limited access to timely support

My personal motivation is that student burnout is common and often normalized. People are told to “just manage time better,” which is tidy advice but not always useful in the real world. A tool that notices patterns early could help students reflect and seek support sooner.

## How is it used?

A student uses StudyShield through a mobile app or web app. Once or twice a week, the student answers a short wellbeing check-in with questions about stress, sleep, focus, and motivation. The system can also use optional study-related signals such as calendar workload, assignment deadlines, and study session patterns.

The tool then gives:
* a simple burnout risk estimate
* an explanation of the main factors behind the estimate
* practical suggestions, such as taking breaks earlier, spreading work over several days, or contacting student support services

The main users are students, but the wider context may include schools, universities, counselors, and student wellbeing services. Privacy must be taken seriously, and the student should stay in control of what data is shared.

## Data sources and AI methods

Possible data sources:
* anonymous student self-check surveys
* calendar and deadline data shared voluntarily by the user
* study session history from a learning platform
* optional sleep or activity data from wearable devices

Possible AI methods:
* logistic regression for simple burnout-risk classification
* decision trees or random forests for pattern detection
* time-series analysis for changes over time
* basic recommendation systems for personalized suggestions

At the beginning, a simple and interpretable model would be better than a complex black-box model. In a wellbeing tool, clarity matters more than fancy hype.

| Component | Purpose |
| ----------- | ----------- |
| Self-check data | Capture stress, sleep, and motivation |
| Calendar data | Detect workload peaks |
| Study activity | Track workload patterns |
| Classification model | Estimate burnout risk |
| Recommendation logic | Suggest useful actions |

## Challenges

This project does not diagnose mental health conditions, and it should never replace professional care.

Important limitations and ethical concerns include:
* self-reported data may be incomplete or inaccurate
* burnout is complex and difficult to reduce to a single score
* false positives may worry users unnecessarily
* false negatives may fail to warn someone who needs help
* sensitive personal data must be protected carefully
* schools must not use the tool to punish, profile, or pressure students

The system should support the user, not spy on them. That line matters.

## What next?

The next steps could include:
* designing a simple prototype interface
* testing the idea with students
* collecting anonymous pilot data with consent
* comparing simple machine learning models
* working with psychologists, teachers, and student support staff
* building strong privacy and transparency features

In the future, the tool could expand into a broader student support platform that helps with workload planning, healthy study habits, and earlier access to support services.

## Acknowledgments

* Inspired by the Building AI course by Reaktor and the University of Helsinki
* Thanks to the open learning materials that introduced machine learning concepts such as classification, overfitting, and logistic regression
* Any future use of external code, images, or datasets should include proper permission and license information
